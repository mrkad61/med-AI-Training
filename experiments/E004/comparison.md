# E004 — Weighted Focal Loss (gamma=2)

**Change:** Evaluate Weighted Focal Loss, gamma=2, seed42, max_length256, against the inverse-frequency Weighted CE baseline.

## Results: E004 vs immediately previous E003 (confounded)

| Metric | E003 | E004 | Δ |
|---|---:|---:|---:|
| Accuracy | 0.824469 | 0.822195 | -0.227 pp |
| Macro F1 | 0.779428 | 0.776217 | -0.321 pp |
| Weighted F1 | 0.826271 | 0.822171 | -0.410 pp |
| FTR F1 | 0.311037 | 0.328358 | +1.732 pp |

E003→E004 also changes max_length 128→256. Do not attribute all differences solely to focal loss.

## Matched loss comparison: E001 vs E004 (max_length=256, seed42)

- Validation Macro F1 **0.782816 → 0.776217** (-0.660 pp).
- Validation Accuracy **0.830651 → 0.822195** (-0.846 pp).
- FTR F1 **0.304850 → 0.328358** (+2.351 pp).
- General Surgery F1 decreased to **0.723890**, showing a trade-off between class performance.
- Best checkpoint: `checkpoint-17148`; training stopped at epoch 6.

**Decision:** do not select focal gamma2 as current overall Macro F1 leader. Frozen test was not evaluated. Labels are not clinician-verified triage outcomes.
