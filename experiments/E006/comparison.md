# E006 — Effective Number CE, seed robustness check

**Only planned change from E005:** seed 42 → **13**. Same dataset-v1/split-v1, BERTurk, max_length 256, Effective Number Cross Entropy beta=0.9999, LR 3e-5 and effective batch 32.

## Validation comparison with E005

| Metric | E005 seed=42 | E006 seed=13 | Δ |
|---|---:|---:|---:|
| Accuracy | 0.832517 | 0.830243 | -0.227 pp |
| Macro F1 | 0.784512 | 0.784825 | +0.031 pp |
| Weighted F1 | 0.831700 | 0.830773 | -0.093 pp |
| FTR F1 | 0.303855 | 0.342222 | +3.837 pp |

## Interpretive summary

- Mean validation Macro F1 across the two *effective-number* seeds: **0.784669** (n=2).
- Both seed results are close, but **two seeds alone do not establish statistical significance or generalization**.
- The FTR F1 gain in E006 is material for this low-support class, but the validation sample has only 219 FTR observations.
- Best checkpoint: `checkpoint-12861`; training stopped at epoch 5.
- A seed13 classic Weighted CE follow-up (E007) is needed to compare the class weighting strategies at matched seed.

**Security and validity:** frozen test has not been evaluated for model selection; do not publish the raw complaint data or individual predictions. The data do not constitute a clinician-adjudicated referral benchmark.
