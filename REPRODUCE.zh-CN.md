# 复现步骤

[English](REPRODUCE.md) · [返回 README](README.zh-CN.md)

所有命令都基于 **LeRobot v0.7.1**。把 `<...>` 换成你自己的值。

## 0. 下文用到的变量

```bash
export HF_USER=<你的 HF 用户名>
export FOLLOWER=/dev/serial/by-id/<从臂串口>      # ls -l /dev/serial/by-id/
export LEADER=/dev/serial/by-id/<主臂串口>
export FRONT=/dev/v4l/by-id/<front 相机>-video-index0   # ls -l /dev/v4l/by-id/
export WRIST=/dev/v4l/by-id/<wrist 相机>-video-index0
export TASK="Open the top drawer, put the blue earplug case in it, and close the drawer."
export CAMERAS="{ front: {type: opencv, index_or_path: $FRONT, width: 640, height: 480, fps: 30, fourcc: MJPG}, wrist: {type: opencv, index_or_path: $WRIST, width: 640, height: 480, fps: 30} }"
```

我的 wrist 相机只支持 YUYV，所以不写 `fourcc`。分辨两个相机可以用 `lerobot-find-cameras opencv`。

## 1. 环境

```bash
git clone https://github.com/huggingface/lerobot.git && cd lerobot
git checkout v0.7.1
conda create -y -n pi05 python=3.12 && conda activate pi05
conda install -y ffmpeg -c conda-forge
pip install -e ".[core_scripts,training,feetech,pi]"
hf auth login   # 上传数据集需要 Write 权限的 token
```

- `pi05_base` 用的是 PaliGemma 的 tokenizer（`google/paligemma-3b-pt-224`），这个模型需要先在 Hugging Face 页面上同意许可。
- v0.7 从 `calibration/{robots/so_follower, teleoperators/so_leader}/` 读取校准文件。用旧版 LeRobot 校准过的，把 JSON 复制过去，或者用 `lerobot-calibrate` 重新校准。

## 2. 检查遥操作

```bash
lerobot-teleoperate \
    --robot.type=so101_follower --robot.port=$FOLLOWER --robot.id=follower_arm \
    --robot.cameras="$CAMERAS" \
    --teleop.type=so101_leader --teleop.port=$LEADER --teleop.id=leader_arm \
    --display_data=true
```

## 3. 录示范数据

场景：柜子用胶带固定在桌上，front 相机固定不动，标出物品摆放的区域。每条开始时抽屉关着，机械臂在同一个起始姿态。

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

| 参数 | 作用 |
|---|---|
| `--dataset.no_stamp=true` | v0.7 默认会在 `repo_id` 后面加时间戳，设成 true 保持原名 |
| `--dataset.root` | `--resume=true` 时必须写；用 `$HOME`，因为 zsh 不会展开 `=` 后面的 `~` |
| `--dataset.private=true` | 不写的话，个人账号下的数据集默认公开 |
| 按键 | `→` 结束当前这条，`←` 重录，`Esc` 停止并上传（Ctrl-C 不会上传） |

要接着录，同一条命令加 `--resume=true` 再跑一次，这时 `num_episodes` 表示**再录**多少条。我分几次一共录了 50 条。

**清理**：连按两次 `→` 会产生只有几帧的废条目。在 `meta/episodes/` 里找出来后删掉：

```bash
lerobot-edit-dataset \
    --repo_id=$HF_USER/so101_drawer_earplug \
    --root=$HOME/.cache/huggingface/lerobot/$HF_USER/so101_drawer_earplug \
    --operation.type=delete_episodes \
    --operation.episode_indices="[8, 36]"
```

查看数据：`lerobot-dataset-viz --repo-id $HF_USER/so101_drawer_earplug --episode-index 0`。

## 4. 训练

我在 Google Colab 上用 1 张 A100 80GB 训练。batch 32 全量微调需要约 45GB 显存，40GB 的 A100 会显存不足。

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

| 参数 | 作用 |
|---|---|
| `--policy.pretrained_path=lerobot/pi05_base` | 从 π0.5 基础权重开始（下载约 14.5GB） |
| `--policy.gradient_checkpointing=true` / `--policy.dtype=bfloat16` | 省显存 |
| `--trackio.enable=false` | v0.7 默认把训练日志推到 Hugging Face Space，这里关掉 |
| `--steps=6000` | `steps` 小于 30000 时，LeRobot 会把 warmup 和衰减按 `steps` 缩放（这里是 warmup 200、衰减 6000）。总步数要一开始定好：训完再续训，学习率会一直停在最低值 |
| `--save_freq=2000` | 在 2000/4000/6000 步各存一个 checkpoint，每个约 23GB（8GB 权重 + 优化器状态） |

在 Colab 上：`--output_dir` 放到 Google Drive；从 Colab Secret 读 token 时，环境变量名必须是全大写的 `HF_TOKEN`；训练期间标签页不能关。断线后续训：`--config_path=<output_dir>/checkpoints/last/pretrained_model/train_config.json --resume=true`。

把 checkpoint 的推理权重传到 Hub：

```bash
hf upload $HF_USER/pi05_drawer_v1_6k outputs/drawer_v1/checkpoints/006000/pretrained_model . --private
```

## 5. 真机评测

LeRobot v0.7 里跑模型用 `lerobot-rollout`（不是 `lerobot-record`），评测数据集的名字必须以 `rollout_` 开头。

快速试跑，不录数据：

```bash
lerobot-rollout \
    --strategy.type=base \
    --policy.path=$HF_USER/pi05_drawer_v1_6k \
    --robot.type=so101_follower --robot.port=$FOLLOWER --robot.id=follower_arm \
    --robot.cameras="$CAMERAS" \
    --task="$TASK" \
    --duration=60
```

正式评测（录 10 条）：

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

- 模型加载完就会马上开始动，启动前先摆好场景。
- 30 秒复位期间机械臂回到起始姿态，你把物品放回、关上抽屉。
- 每条要人工打分（格式见 `results/eval_6k.csv`）。
- bfloat16 推理需要约 8GB 显存。
- 报数据集目录 `FileExistsError`，说明上一次运行留下了空目录；确认里面没有 `data/`、`videos/` 后删掉即可。
