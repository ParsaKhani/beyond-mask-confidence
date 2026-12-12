# Beyond Mask Confidence: Independent Multimodal Verification for Language-Grounded Segmentation

**Parsa Esmaeilkhani, Longin Jan Latecki** · Temple University

> **Paper:** [arXiv:2612.13964](https://arxiv.org/abs/2612.13964). Code, trained checkpoints, and data will be released in this repository.
## Overview

Language-grounded segmentation models (and the tool-calling agents that use them) can return confidently wrong masks: the wrong object, a partial object, or a region that does not match the expression at all. Their own confidence scores often fail to flag these errors.

We propose an **independent multimodal auditor** that verifies a candidate mask without ground truth and without access to the segmentation model's internals. Given the image, the referring expression, and the candidate mask, the auditor (a multimodal LLM fine-tuned for this task) estimates the mask's IoU with the intended object, so a mask can be accepted or rejected.

## Highlights

- **Generator-independent:** trained on the masks of a single segmentation model, the auditor transfers to unseen segmentation models and datasets without retraining.
- **Better than built-in confidence:** it outperforms native mask confidence scores, learned quality-prediction baselines, and zero-shot multimodal LLM judges.
- **Attention-based grounding signal:** an attention-mass signal from the backbone further improves verification.
- **Referent-aware:** it can pick the referred instance among several objects of the same category.
- **Useful in agents:** used as a mask gate inside a tool-calling agent (SpatialClaw), it improves task success on egocentric hand-object contact queries (VISOR).

## Coming soon

- [ ] Auditor training and inference code
- [ ] Trained auditor checkpoints
- [ ] Training data construction (diverse mask errors)
- [ ] Evaluation scripts and agent integration

## Citation

If you use this work, please cite the paper: https://arxiv.org/abs/2612.13964. A BibTeX entry will be added here.
