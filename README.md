# HanToken

**HanToken: Compact Visuomotor Policies for Bimanual Dexterous Manipulation**

This repository releases two resources:

1. **HanToken Dataset**: real-robot teleoperated demonstrations of eight bimanual dexterous tasks.
2. **Simulation checkpoints**: HanToken policies on DexJoCo, Bench2Dex and DexJoCo-X.

## HanToken Dataset

🤗 [huggingface.co/datasets/B111ue/HanToken-Dataset](https://huggingface.co/datasets/B111ue/HanToken-Dataset)

Two 7-DoF arms, each with a five-fingered hand with 20 actuated joints, observed by one top camera and two wrist cameras.

| # | Task | Episodes | Frames | Duration |
|---|---|---|---|---|
| 1 | Pick up two cups and hang them on the rack | 20 | 9,320 | 5.2 min |
| 2 | Pull a plate from the rack and put the radish on it | 12 | 8,036 | 4.5 min |
| 3 | Brace the box, flick both latches, and lift the lid | 10 | 13,576 | 7.5 min |
| 4 | Unlatch the file case, insert a pen, and close it | 25 | 50,309 | 27.9 min |
| 5 | Scan a can with a handheld scanner, then place it | 15 | 16,603 | 9.2 min |
| 6 | Uncap a pen with both hands and draw a star | 16 | ROS 2 recordings | 10.8 min |
| 7 | Spray the whiteboard, wipe it, and put the towel back | 15 | 19,300 | 10.7 min |
| 8 | Iron a T-shirt while the other hand holds it flat | 16 | 32,614 | 18.1 min |

- Tasks 1–5, 7 and 8 are LeRobot v3.0 datasets at 30 Hz.
  - State and action are 54-D absolute joint positions in rad: left arm 0:7, left hand 7:27, right arm 27:34, right hand 34:54.
  - Each dataset has three H.264 RGB streams.
- Task 6 contains the original ROS 2 (MCAP) recordings with per-episode quality reports.
- `SHA256SUMS` in the dataset root lists a checksum for every file.

## Simulation checkpoints

| Benchmark | Setting | Success (%) | Checkpoints |
|---|---|---|---|
| DexJoCo | 5 bimanual tasks, rand-obj, 3 × 50 episodes per task | 54.0 | 🤗 [B111ue/handex-dexjoco-creg](https://huggingface.co/B111ue/handex-dexjoco-creg) `seed0/`, `seed1/` |
| Bench2Dex | 10 tasks × 4 settings × 50 episodes | 39.0 | 🤗 [B111ue/hantoken-bench2dex](https://huggingface.co/B111ue/hantoken-bench2dex) |
| DexJoCo-X | one policy for 7 hand designs × 6 tasks | 59.6 | 🤗 [B111ue/handex-dexjoco-creg](https://huggingface.co/B111ue/handex-dexjoco-creg) `djx/Creg7x6_full/` |

- DexJoCo checkpoints use a frozen DINOv3 ViT-B/16 encoder, and the Bench2Dex checkpoints add DeFM depth features.
- The action decoder is trained from scratch.
- Each checkpoint repository lists file checksums and its training configuration.
