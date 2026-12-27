# Reproduce

[中文](REPRODUCE.zh-CN.md) · [Back to README](README.md)

All commands were run with **LeRobot v0.7.1**. Replace the `<...>` placeholders with your own values.

## 0. Variables used below

```bash
export HF_USER=<your-hf-username>
export FOLLOWER=/dev/serial/by-id/<follower-port>      # ls -l /dev/serial/by-id/
export LEADER=/dev/serial/by-id/<leader-port>
export FRONT=/dev/v4l/by-id/<front-camera>-video-index0 # ls -l /dev/v4l/by-id/
export WRIST=/dev/v4l/by-id/<wrist-camera>-video-index0
export TASK="Open the top drawer, put the blue earplug case in it, and close the drawer."
export CAMERAS="{ front: {type: opencv, index_or_path: $FRONT, width: 640, height: 480, fps: 30, fourcc: MJPG}, wrist: {type: opencv, index_or_path: $WRIST, width: 640, height: 480, fps: 30} }"
```

My wrist camera only supports YUYV, so it has no `fourcc`. Use `lerobot-find-cameras opencv` to tell the cameras apart.

## 1. Environment

```bash
git clone https://github.com/huggingface/lerobot.git && cd lerobot
git checkout v0.7.1
conda create -y -n pi05 python=3.12 && conda activate pi05
conda install -y ffmpeg -c conda-forge
pip install -e ".[core_scripts,training,feetech,pi]"
hf auth login   # a Write token is needed to upload datasets
```

- `pi05_base` uses the PaliGemma tokenizer (`google/paligemma-3b-pt-224`), which is gated: accept its license on the Hugging Face page first.
- v0.7 reads calibration files from `calibration/{robots/so_follower, teleoperators/so_leader}/`. If you calibrated with an older LeRobot, copy the JSON files there or recalibrate with `lerobot-calibrate`.

## 2. Teleoperation check

```bash
lerobot-teleoperate \
    --robot.type=so101_follower --robot.port=$FOLLOWER --robot.id=follower_arm \
    --robot.cameras="$CAMERAS" \
    --teleop.type=so101_leader --teleop.port=$LEADER --teleop.id=leader_arm \
    --display_data=true
```

## 3. Record demonstrations

Scene: tape the cabinet to the table, fix the front camera, mark the region for the object. Every episode starts with the drawer closed and the arm in the same pose.

```bash
lerobot-record \
    --robot.type=so101_follower --robot.port=$FOLLOWER --robot.id=follower_arm \
    --robot.cameras="$CAMERAS" \
    --teleop.type=so101_leader --teleop.port=$LEADER --teleop.id=leader_arm \
    --display_data=true \
    --dataset.repo_id=$HF_USER/so101_drawer_earplug \
    --dataset.root=$HOME/.cache/huggingface/lerobot/$HF_USER/so101_drawer_earplug \
    --dataset.no_stamp=true \
    --dataset.single_task="$TASK" \
    --dataset.num_episodes=10 \
    --dataset.episode_time_s=60 \
    --dataset.reset_time_s=20 \
    --dataset.streaming_encoding=true \
    --dataset.encoder_threads=2 \
    --dataset.push_to_hub=true \
    --dataset.private=true
```

| Flag | Meaning |
|---|---|
| `--dataset.no_stamp=true` | v0.7 appends a timestamp to `repo_id` by default; this keeps the name as given |
| `--dataset.root` | Required by `--resume=true`; use `$HOME`, since zsh does not expand `~` after `=` |
| `--dataset.private=true` | Without it, datasets on a personal account are public |
| Keys | `→` end episode, `←` re-record, `Esc` stop and upload (Ctrl-C does not upload) |

To add more episodes, rerun the same command with `--resume=true`; `num_episodes` then means *additional* episodes. I recorded 50 in several sessions.

**Clean-up.** Pressing `→` twice creates junk episodes of a few frames. Find them in `meta/episodes/` and delete them:

```bash
lerobot-edit-dataset \
    --repo_id=$HF_USER/so101_drawer_earplug \
    --root=$HOME/.cache/huggingface/lerobot/$HF_USER/so101_drawer_earplug \
    --operation.type=delete_episodes \
    --operation.episode_indices="[8, 36]"
```

Inspect with `lerobot-dataset-viz --repo-id $HF_USER/so101_drawer_earplug --episode-index 0`.

## 4. Train

I trained on Google Colab with one A100 80GB. Full fine-tuning needs ~45 GB of GPU memory at batch 32 (a 40 GB A100 runs out of memory).

```bash
lerobot-train \
    --dataset.repo_id=$HF_USER/so101_drawer_earplug \
    --policy.type=pi05 \
    --policy.pretrained_path=lerobot/pi05_base \
    --policy.gradient_checkpointing=true \
    --policy.dtype=bfloat16 \
    --policy.device=cuda \
    --policy.push_to_hub=false \
    --trackio.enable=false \
    --output_dir=outputs/drawer_v1 \
    --job_name=drawer_v1 \
    --batch_size=32 \
    --steps=6000 \
    --log_freq=50 \
    --save_freq=2000
```

| Flag | Meaning |
|---|---|
| `--policy.pretrained_path=lerobot/pi05_base` | Start from the π0.5 base weights (~14.5 GB download) |
| `--policy.gradient_checkpointing=true` / `--policy.dtype=bfloat16` | Reduce memory |
| `--trackio.enable=false` | v0.7 logs to a Hugging Face Space by default; disabled here |
| `--steps=6000` | When `steps` < 30000, LeRobot scales warmup/decay to `steps` (here warmup 200, decay 6000). Decide the total up front: resuming past the end keeps the LR at its minimum |
| `--save_freq=2000` | Checkpoints at 2000/4000/6000. Each is ~23 GB (8 GB weights + optimizer state) |

On Colab: put `--output_dir` on Google Drive, set the `HF_TOKEN` environment variable (uppercase) from a Colab secret, and keep the tab open. Resume after a disconnect with `--config_path=<output_dir>/checkpoints/last/pretrained_model/train_config.json --resume=true`.

Upload a checkpoint's inference weights to the Hub:

```bash
hf upload $HF_USER/pi05_drawer_v1_6k outputs/drawer_v1/checkpoints/006000/pretrained_model . --private
```

## 5. Evaluate on the robot

In LeRobot v0.7, policies run through `lerobot-rollout` (not `lerobot-record`), and rollout dataset names must start with `rollout_`.

Quick check without recording:

```bash
lerobot-rollout \
    --strategy.type=base \
    --policy.path=$HF_USER/pi05_drawer_v1_6k \
    --robot.type=so101_follower --robot.port=$FOLLOWER --robot.id=follower_arm \
    --robot.cameras="$CAMERAS" \
    --task="$TASK" \
    --duration=60
```

Scored evaluation (10 recorded episodes):

```bash
lerobot-rollout \
    --strategy.type=episodic \
    --policy.path=$HF_USER/pi05_drawer_v1_6k \
    --robot.type=so101_follower --robot.port=$FOLLOWER --robot.id=follower_arm \
    --robot.cameras="$CAMERAS" \
    --dataset.repo_id=$HF_USER/rollout_drawer_v1_6k \
    --dataset.no_stamp=true \
    --dataset.single_task="$TASK" \
    --dataset.num_episodes=10 \
    --dataset.episode_time_s=60 \
    --dataset.reset_time_s=30 \
    --dataset.streaming_encoding=true \
    --dataset.encoder_threads=2 \
    --dataset.push_to_hub=true \
    --dataset.private=true \
    --display_data=true \
    --display_compressed_images=true
```

- The policy starts moving as soon as it is loaded: set up the scene before launching.
- During the 30 s reset the arm returns to its start pose; put the object back and close the drawer.
- Score each episode by hand (see `results/eval_6k.csv`).
- Inference in bfloat16 needs ~8 GB of GPU memory.
- `FileExistsError` on the dataset folder means an earlier run left an empty folder: delete it if it has no `data/` or `videos/`.
