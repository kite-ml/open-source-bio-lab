# Dataset — `so101-v3-tray-pick-place`

Human teleoperation demonstrations of a tray pick-and-place task, collected on an [SO-101](https://github.com/TheRobotStudio/SO-ARM100) follower arm and stored in [LeRobot](https://github.com/huggingface/lerobot) v3.0 format.

**🤗 Hugging Face:** https://huggingface.co/datasets/kiteml/so101-v3-tray-pick-place

## At a glance

| Property | Value |
| --- | --- |
| Robot | SO-101 follower arm |
| Task | Pick an object and place it into a tray slot |
| Episodes | 66 |
| Frames | 40,220 |
| Frame rate | 30 FPS |
| Format | LeRobot v3.0 (Parquet + video) |
| License | Apache 2.0 |

## Observation & action space

- **Action** — 6-DoF joint commands: `shoulder_pan`, `shoulder_lift`, `elbow_flex`, `wrist_flex`, `wrist_roll`, `gripper`.
- **State** — the same 6 joint positions as feedback.
- **Cameras** — two RGB streams at 480×640:
  - `top` — top-down view of the workspace and tray.
  - `wrist` / gripper-mounted — close-up view from the gripper for fine alignment.
- **Per-frame metadata** — timestamp, frame index, episode index, task index.

> Exact feature keys follow LeRobot v3.0 conventions; inspect the dataset's `meta/info.json` on Hugging Face for the authoritative schema.

## How it was collected

Demonstrations were recorded by a human **teleoperating the SO-101 follower arm** (leader–follower teleoperation). Each episode is a complete pick-and-place attempt with synchronized joint and camera data. See [`../docs/workflow.md`](../docs/workflow.md) for the full capture pipeline.

## Loading the dataset

```python
from lerobot.common.datasets.lerobot_dataset import LeRobotDataset

dataset = LeRobotDataset("kiteml/so101-v3-tray-pick-place")
print(dataset)
print(dataset[0].keys())
```

Or import it directly into [Kite](https://github.com/kite-ml) to train — see [`../models/README.md`](../models/README.md).
