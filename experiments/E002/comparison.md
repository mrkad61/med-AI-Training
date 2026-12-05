# E002 — Replace inverse-frequency Weighted CE with plain Cross Entropy; all other controlled settings matched E001.

## Controlled configuration
- Backbone: `dbmdz/bert-base-turkish-cased`
- Dataset: dataset-v1/split-v1; best checkpoint selected by validation Macro F1.
- Seed: 42; max_length: 256.
- Loss: Cross Entropy; effective batch: 32.
- No frozen test evaluation or selection.

## Validation result
| Metric | E001 | E002 | Δ |
|---|---:|---:|---:|
| Accuracy | 0.830651 | 0.837124 | +0.647 percentage points |
| Macro F1 | 0.782816 | 0.781257 | -0.156 percentage points |
| Weighted F1 | 0.830268 | 0.832690 | +0.242 percentage points |
| FTR F1 | 0.304850 | 0.227758 | -7.709 percentage points |

**Best checkpoint:** `checkpoint-12861`. Training concluded at epoch 5. Full-precision aggregate and per-class metrics are in adjacent files.

## Interpretation
Accuracy improves but rare-class FTR performance drops sharply; higher overall accuracy does not imply better equal-class performance.

Clinical evaluation has not been performed; website specialty labels are not independently validated medical triage labels. Individual complaint text/prediction rows and model weights remain outside public GitHub.
