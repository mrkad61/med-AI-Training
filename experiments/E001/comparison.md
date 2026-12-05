# E001 — Reproducible weighted CE baseline

**Change:** Baseline experiment with inverse-frequency class-weighted cross entropy using BERTurk.

**Design:** Fixed dataset-v1/split-v1, seed 42, max_length 256, learning rate 3e-5 and effective batch 32. Best checkpoint chosen by validation Macro F1.

## Validation outcome
- Accuracy: **0.830651**
- Macro F1: **0.782816**
- Weighted F1: **0.830268**
- Balanced accuracy: 0.786488
- Best checkpoint: `checkpoint-12861`; training stopped after epoch 5.
- Relative improvement: **N/A; first controlled baseline**.

## Findings
- FTR F1: 0.304850; neurologic and overlapping clinical specialties remain challenging.
- No frozen test score was generated or used to choose checkpoints.
- Labels originate from specialty-grouped website data rather than clinician-adjudicated triage decisions.

The corresponding JSON and CSV files contain unrounded validation scores and all 15 class metrics. Model weights, individual complaint texts and row-level predictions are deliberately not committed.
