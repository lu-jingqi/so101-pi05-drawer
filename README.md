# π0.5 on SO-101: Open a Drawer, Put an Object In, Close It

[中文](README.zh-CN.md) · [Reproduce](REPRODUCE.md)

![rollouts](assets/rollout_drawer_v1_6k.gif)

*Five autonomous rollouts of the 6000-step checkpoint (top: front camera, bottom: wrist camera, 4× speed). [MP4](assets/rollout_drawer_v1_6k.mp4)*

Full fine-tuning of the π0.5 base model on 50 teleoperated demonstrations of a three-stage, long-horizon task on a low-cost SO-101 arm. The 6000-step checkpoint succeeds in **9/10** real-robot trials.

## Task

> `Open the top drawer, put the blue earplug case in it, and close the drawer.`

A small two-drawer cabinet sits next to the arm, with a blue earplug case on the table. The policy must (1) pull open the top drawer, (2) grasp the case, (3) place it inside the drawer, and (4) push the drawer closed. The same instruction string is used for every demonstration and at test time.

![task stages](assets/task_stages.jpg)

*One successful rollout of the 6000-step checkpoint.*

## Results

| Stage | Success |
|---|---|
| Open drawer | 10/10 |
| Grasp case | 10/10 (2 trials needed re-grasps) |
| Place in drawer | 9/10 |
| Close drawer | 9/10 |
| **Full task** | **9/10 (90%)** |

Per-trial log: [`results/eval_6k.csv`](results/eval_6k.csv).

### Failure analysis

![failure](assets/failure_ep0.jpg)

*The drawer jams while being pushed closed.*

1. **Drawer jamming is the dominant failure mode.** If the drawer is pulled out too far it sags and tilts. Pushing it closed by the handle (straight on) tends to jam; pushing on the left side does not. The demonstrations contain both closing strategies, and the policy has no notion of recovering from a jam.
2. **Closing strategy correlates with the object's start position.** With the earplug case slightly to the left, the policy tends to push the left side of the drawer and succeeds; with the earplug case slightly right and closer to the arm, it tends to push the handle and jams more often. My guess is that position and closing strategy were accidentally correlated in the demonstrations, and the policy picked up that correlation.
3. **Grasping is position-sensitive.** Away from the demonstrated positions, first-try grasps fail more often (trials 2 and 3 needed re-grasps); well outside the demonstrated range the policy rarely grasps the case.

## Data

| | |
|---|---|
| Robot | SO-101 follower (6-DoF incl. gripper), teleoperated with an SO-101 leader arm |
| Cameras | `front` (fixed, third-person) and `wrist`, both 640×480 @ 30 fps |
| Demonstrations | 50 episodes, 38,969 frames (21–34 s each), 30 Hz |
| State / action | 6-D joint positions / 6-D target joint positions |
| Object positions | Varied by hand within a small region in front of the arm (no fixed grid); see the start frames below |
| Format | LeRobot dataset v3.0 |

![start frames](assets/train_start_positions.jpg)

*First front-camera frame of each of the 50 demonstrations.*

## Method

| | |
|---|---|
| Base model | [`lerobot/pi05_base`](https://huggingface.co/lerobot/pi05_base): π0.5 (PaliGemma 3B VLM + flow-matching action expert), PyTorch port of openpi in LeRobot |
| Framework | LeRobot v0.7.1 |
| Fine-tuning | Full fine-tuning, all 4.14B parameters trainable |
| Inputs | Two camera images, joint state, language instruction |
| Output | Action chunk of 50 steps (all 50 executed before re-planning) |
| Normalization | Quantile normalization of state and action (q01/q99, LeRobot π0.5 default) |
| Optimizer | AdamW, β = (0.9, 0.95), weight decay 0.01, grad-clip 1.0 |
| LR schedule | Cosine with warmup: peak 2.5e-5, warmup 200 steps, decay to 2.5e-6 over 6000 steps (LeRobot auto-scales the 1k/30k default schedule to `--steps`) |
| Batch / steps | 32 / 6000 (≈ 4.9 epochs, 192k samples) |
| Precision | bfloat16 weights, gradient checkpointing |
| Hardware | 1× A100 80GB (Google Colab), 3.8 s/step, ~45 GB GPU memory, 6 h 23 min |
| Loss | 0.111 → 0.007 (step 4700) → 0.005 (step 6000) |
| Checkpoints | Saved at 2000 / 4000 / 6000 steps |
| Inference | RTX 5070 Ti 16GB, synchronous inference, `lerobot-rollout` |

## Experiment design

- **Checkpoint evaluated:** 6000 steps (final). 2000- and 4000-step checkpoints are saved for a training-length comparison (not yet evaluated).
- **Trials:** 10 consecutive autonomous episodes, max 60 s each, 30 s manual reset between episodes. All trials were recorded as a LeRobot dataset.
- **Initial state:** drawer fully closed; arm in its start pose; earplug case placed by hand near the demonstrated region; similar lighting to data collection.
- **Scoring:** each trial is scored on four stages (opened / grasped / placed / closed). Final success requires the case inside a fully closed drawer within 60 s. Re-grasps are allowed.
- **Limitations:** small evaluation (n = 10).

## Next steps

- Evaluate the 2000/4000-step checkpoints with the same protocol.
- Out-of-distribution positions as a separate test set.
- Try real2sim2real.

## Assets on the Hugging Face Hub

| Asset | ID |
|---|---|
| Base model | `lerobot/pi05_base` |
| Training data | `jingqi-lu/so101_drawer_earplug` |
| Fine-tuned checkpoints | `jingqi-lu/pi05_drawer_v1_2k`, `_4k`, `_6k` |
| Evaluation rollouts (6k) | `jingqi-lu/rollout_drawer_v2_6k` |

## Acknowledgements

[LeRobot](https://github.com/huggingface/lerobot), [openpi / π0.5](https://github.com/Physical-Intelligence/openpi), SO-101 by TheRobotStudio.
