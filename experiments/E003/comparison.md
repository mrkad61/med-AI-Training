# E003 — Weighted CE with shorter sequence length (128)

**Single-variable comparison:** E001 vs E003 changes only `max_length` 256 → 128 with the same Weighted CE loss, seed=42, dataset/split, backbone, LR and batch.

## Results: E003 vs immediately preceding E002 (confounded)

| Metric | E002 | E003 | Δ |
|---|---:|---:|---:|
| Accuracy | 0.837124 | 0.824469 | -1.265 pp |
| Macro F1 | 0.781257 | 0.779428 | -0.183 pp |
| Weighted F1 | 0.832690 | 0.826271 | -0.642 pp |
| FTR F1 | 0.227758 | 0.311037 | +8.328 pp |

**Do not infer length effects from E002→E003:** that transition also changes loss (plain CE → Weighted CE).

## Matched length-only comparison: E001 vs E003

- Macro F1: 0.782816 → **0.779428** (-0.339 pp)
- Accuracy: 0.830651 → **0.824469** (-0.618 pp)
- FTR F1: 0.304850 → **0.311037** (+0.619 pp)
- Best checkpoint: `checkpoint-12861`, training stopped at epoch 5.
- The original dataset audit found 19.19% of examples truncated at length 128 compared with 3.44% at length 256.

**Conclusion:** length 256 remains the better validation Macro F1 setting despite modest FTR variation. No frozen test evaluation was performed. This research benchmark is not clinically validated.
