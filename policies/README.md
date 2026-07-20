# Policy reference

Plain-language notes on the six policy architectures we trained. All are supported out of the box by [LeRobot](https://github.com/huggingface/lerobot) and [Kite](https://github.com/kite-ml).

## Baselines

### ACT — Action Chunking Transformer
A transformer that predicts short *chunks* of future actions at once instead of one step at a time, which smooths execution and reduces compounding error. Trains quickly, runs fast, and is a strong baseline for short-horizon manipulation like pick-and-place.

### Diffusion Policy
Treats action prediction as a denoising problem: starting from noise, it iteratively refines a trajectory conditioned on observations. Because it models a full distribution rather than a single output, it copes well with demonstrations that solve the task in multiple valid ways.

## Vision-Language-Action (VLA) models

VLAs are built on top of vision-language model backbones, so they can (in principle) ground behavior in language and transfer knowledge from large pretraining.

### SmolVLA (0.5B)
A compact VLA designed to run on modest hardware while keeping the language-grounding benefits of larger models. A good fit when you want a VLA but are compute- or latency-constrained.

### π0 (pi0)
A flow-matching VLA: a vision-language backbone paired with a flow-matching "action expert" that generates continuous action trajectories. Aims for high-quality, general manipulation.

### π0-FAST (pi0_fast)
A π0 variant that uses **FAST** action tokenization to decode actions autoregressively. The tokenizer compresses continuous actions into discrete tokens, trading a different speed/quality profile against the flow-matching version.

### π0.5 (pi05)
The successor to π0, with improvements aimed at better generalization to new scenes and objects.

## Why train all of them?

Different architectures make different trade-offs — training cost, inference latency, data efficiency, and robustness. Training every one on the *same* dataset and testing on the *same* hardware turns those trade-offs from folklore into a measurable comparison for this specific lab-automation task.

## References

- ACT — *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (ALOHA)
- Diffusion Policy — *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*
- SmolVLA — Hugging Face LeRobot
- π0 / π0-FAST / π0.5 — Physical Intelligence
- LeRobot — https://github.com/huggingface/lerobot
