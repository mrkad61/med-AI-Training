# E005 — Effective Number class-balanced cross entropy

**Controlled change:** Compare inverse-frequency class weighting (E001) to effective-number weighting `beta=0.9999` under cross entropy. Same BERTurk, seed 42, fixed split, length 256, LR 3e-5 and batch 32. Effective-number weights are calculated using **training frequencies only**; no validation/test labels used for loss weighting.

## Results: E005 vs immediately previous E004

| Metric | E004 | E005 | Δ |
|---|---:|---:|---:|
| Accuracy | 0.822195 | 0.832517 | +1.032 pp |
| Macro F1 | 0.776217 | 0.784512 | +0.830 pp |
| Weighted F1 | 0.822171 | 0.831700 | +0.953 pp |
| FTR F1 | 0.328358 | 0.303855 | -2.450 pp |

E004→E005 changes the entire loss family (focal → CE) and class-weight formula. Attribute neither effect in isolation.

## Matched class-weight comparison: E001 vs E005

- Validation Macro F1: 0.782816 → **0.784512** (+0.170 pp)
- Accuracy: 0.830651 → **0.832517** (+0.187 pp)
- FTR F1: 0.304850 → **0.303855** (-0.100 pp)
- Effective-number class weight for FTR: approximately 2.977 versus inverse-frequency 5.211.
- Best checkpoint: `checkpoint-12861`; training stopped at epoch 5.

**Decision:** E005 is a candidate, not a statistically established winner. The validation advantage is small; seed robustness (E006) and matched Weighted CE seed13 follow-up are necessary. Frozen test was not evaluated. This prototype is not a clinically validated specialty referral model.
