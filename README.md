# Plivo LLM Speedrun Submission

## Overview

This repository contains my submission for the Plivo LLM Speedrun assignment.

The objective was to improve the provided GPT-style language model while satisfying the following constraints:

- Maximum 2,000 optimizer steps
- Maximum 2,000,000 parameters
- CPU-only training
- No pretrained models
- Training only on the provided corpus

---

## Final Model

Configuration:

| Parameter | Value |
|-----------|-------|
| Block Size | 256 |
| Layers | 4 |
| Attention Heads | 4 |
| Embedding Dimension | 192 |
| Dropout | 0.0 |
| Weight Tying | Enabled |
| Initialization Std | 0.02 |
| Optimizer | Adam |
| Learning Rate | 3e-4 |
| Gradient Clipping | 1.0 |

Final Evaluation:

- **BPB:** 2.2939
- **Parameters:** 1,878,144
- **Training Steps:** 2000

---

## Repository Structure

```
starter/
├── model.py
├── train.py
├── tokenizer.py
├── evaluate.py
├── ckpt.pt

RUNLOG.md
NOTES.md
SUMMARY.html
README.md
```

---

## Files

- **model.py** – Modified GPT architecture
- **train.py** – Training pipeline
- **tokenizer.py** – Tokenizer implementation
- **evaluate.py** – Evaluation script
- **ckpt.pt** – Final trained checkpoint
- **RUNLOG.md** – Experiment log
- **NOTES.md** – Summary of the best configuration
- **SUMMARY.html** – Final project summary

---

## Experiments

| Run | BPB | Remarks |
|-----|------|---------|
| Baseline | 2.3718 | Starter model |
| Run 1 | 2.3993 | AdamW + Scheduler (worse) |
| **Run 2** | **2.2939** | Final submission |
| Run 4 | 2.5152 | Larger model performed worse |

---

## Key Improvements

- Increased context length from 128 to 256.
- Increased embedding dimension from 160 to 192.
- Reduced initialization standard deviation from 0.05 to 0.02.
- Enabled gradient clipping.
- Maintained weight tying to stay within the parameter limit.

---

## Author

**Sargam Jain**
