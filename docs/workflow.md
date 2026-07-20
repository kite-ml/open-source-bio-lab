# Workflow — capture → train → deploy → test

The full pipeline behind this project, so any lab can reproduce it end to end.

## 0. Hardware setup

- **Arm:** [SO-101](https://github.com/TheRobotStudio/SO-ARM100) leader + follower pair (leader for teleoperation, follower does the task).
- **End effector:** the custom parallel-jaw gripper in [`../hardware/gripper/`](../hardware/gripper), with a gripper-mounted camera.
- **Cameras:** one top-down camera over the workspace, one on the gripper.
- **Scene:** the object(s) to pick and a tray with target slots.

## 1. Capture — teleoperation

We recorded human demonstrations by **teleoperating the SO-101**: an operator moves the leader arm, the follower mirrors it, and joint states, actions, and both camera streams are recorded in sync.

- 66 episodes, 40,220 frames at 30 FPS.
- Saved in [LeRobot](https://github.com/huggingface/lerobot) v3.0 format.
- Published as [`kiteml/so101-v3-tray-pick-place`](https://huggingface.co/datasets/kiteml/so101-v3-tray-pick-place).

See [`../dataset/README.md`](../dataset/README.md) for the schema.

## 2. Train — six policies on Kite

Using [**Kite**](https://github.com/kite-ml), we imported the dataset once and trained six policy architectures on it: ACT, Diffusion Policy, SmolVLA, π0, π0-FAST, and π0.5.

```bash
# Conceptual commands — adapt to your Kite / LeRobot setup
kite dataset import kiteml/so101-v3-tray-pick-place

for policy in act diffusion smolvla pi0 pi0_fast pi05; do
  kite train start --policy "$policy" --dataset so101-v3-tray-pick-place
done
```

Trained checkpoints are published under the [kiteml](https://huggingface.co/kiteml) org on Hugging Face — see [`../models/README.md`](../models/README.md).

## 3. Deploy

Each trained checkpoint was pushed back to the physical SO-101 through Kite for real-robot inference. The same arm and camera rig used for capture is used for deployment, so observations at inference match the training distribution.

## 4. Test

We evaluated each policy on the physical arm, running repeated pick-and-place trials and recording success/failure. This gives a like-for-like comparison across the six architectures on identical hardware and task conditions.

*(Test protocol details and per-policy results to be finalized here.)*

## Reproducing this

1. Build an SO-101 and print the [gripper](../hardware/gripper).
2. Either **use our data** ([download the dataset](https://huggingface.co/datasets/kiteml/so101-v3-tray-pick-place)) or **collect your own** by teleoperating your arm.
3. Train with [Kite](https://github.com/kite-ml) or directly with [LeRobot](https://github.com/huggingface/lerobot).
4. Deploy a checkpoint (ours or yours) and evaluate.

Everything you need — hardware, data, and models — is linked from the [top-level README](../README.md).
