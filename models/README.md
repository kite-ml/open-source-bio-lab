# Models — six policies, one dataset

We trained **six imitation-learning policies** on the [`so101-v3-tray-pick-place`](../dataset) dataset using [**Kite**](https://github.com/kite-ml), then deployed and tested each on the physical SO-101 arm. Same data, same task, six architectures — an honest side-by-side of what today's methods can do on a real low-cost lab task.

## The policies

| Policy | Type | 🤗 Model | Notes |
| --- | --- | --- | --- |
| **ACT** | Action Chunking Transformer | [V3-tray-pick-place-act](https://huggingface.co/kiteml/V3-tray-pick-place-act) | Lightweight transformer baseline; fast to train, strong on short-horizon manipulation. |
| **Diffusion Policy** | Diffusion / denoising | [V3-tray-pick-place-diffusion](https://huggingface.co/kiteml/V3-tray-pick-place-diffusion) | Models the action distribution with a denoising process; handles multimodal demos well. |
| **SmolVLA** | Vision-Language-Action (0.5B) | [V3-tray-pick-place-smolvla](https://huggingface.co/kiteml/V3-tray-pick-place-smolvla) | Compact VLA; brings language grounding at a small parameter count. |
| **π0 (pi0)** | Flow-matching VLA | [V3-tray-pick-place-pi0](https://huggingface.co/kiteml/V3-tray-pick-place-pi0) | Flow-matching action expert on a VLM backbone. |
| **π0-FAST (pi0_fast)** | Autoregressive VLA (FAST tokens) | [V3-tray-pick-place-pi0_fast](https://huggingface.co/kiteml/V3-tray-pick-place-pi0_fast) | π0 variant using FAST action tokenization for autoregressive decoding. |
| **π0.5 (pi05)** | Improved π0 VLA | [V3-tray-pick-place-pi05](https://huggingface.co/kiteml/V3-tray-pick-place-pi05) | Successor to π0 with improved generalization. |

See [`../policies/README.md`](../policies/README.md) for a plain-language explanation of each architecture and when to reach for it.

## How they were trained

All six were trained on [Kite](https://github.com/kite-ml), which imports the LeRobot dataset once and trains each policy type from a common configuration. The high-level flow:

```bash
# Conceptual — see docs/workflow.md for the concrete steps
kite dataset import kiteml/so101-v3-tray-pick-place
kite train start --policy act        --dataset so101-v3-tray-pick-place
kite train start --policy diffusion  --dataset so101-v3-tray-pick-place
kite train start --policy smolvla    --dataset so101-v3-tray-pick-place
kite train start --policy pi0         --dataset so101-v3-tray-pick-place
kite train start --policy pi0_fast   --dataset so101-v3-tray-pick-place
kite train start --policy pi05        --dataset so101-v3-tray-pick-place
```

## Using a trained policy

Each model is a standard LeRobot-compatible checkpoint on Hugging Face. Pull one and run inference on your own SO-101, or redeploy through Kite:

```python
from lerobot.common.policies.factory import make_policy
# Example: load the ACT checkpoint
policy = make_policy("kiteml/V3-tray-pick-place-act")
```

> Consult each model card and the LeRobot docs for the exact loader for that policy type.

## Results

Evaluation was performed on the physical SO-101 arm. See [`../docs/workflow.md`](../docs/workflow.md) for the test protocol. *(Per-policy success rates to be added as the write-up is finalized.)*
