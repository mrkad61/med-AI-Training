# Model Experiment Archive (E001–E006)

This directory documents reproducible BERTurk experiments for Turkish-language patient complaint → medical specialty **classification**, using 15 original website specialty labels. It does **not** validate clinical diagnosis or medical suitability.

## Dataset and frozen evaluation policy

- Backbone: `dbmdz/bert-base-turkish-cased`
- Dataset: `dataset-v1`, 171,476 examples; train 137,180 / validation 17,148 / **frozen test 17,148**
- Split: `split-v1` (fixed), seed=42 except where explicitly stated
- SHA-256 of canonical dataset: `9b4be31480de313bb43cc6e5ac502fa197479211f66d41a0af7b53e38e943dc9`
- All best checkpoints selected by **validation Macro F1**. Frozen test remains untouched throughout model/loss/seed selection.
- Default: `max_length=256`, learning rate `3e-5`, effective batch size 32 (8 × gradient accumulation 4), early stopping patience 2, max 10 epochs.
- Reported scores are **validation**, not held-out test or clinical validation.

## Experiments and validation scores

| Experiment | Loss / change | Seed | Length | Accuracy | Macro F1 | Weighted F1 | FTR F1 |
|---|---|---:|---:|---:|---:|---:|---:|
| E001 | Inverse-frequency Weighted CE baseline | 42 | 256 | 0.830651 | 0.782816 | 0.830268 | 0.304850 |
| E002 | Plain CE | 42 | 256 | 0.837124 | 0.781257 | 0.832690 | 0.227758 |
| E003 | Weighted CE, length 128 | 42 | 128 | 0.824469 | 0.779428 | 0.826271 | 0.311037 |
| E004 | Weighted Focal Loss, gamma=2 | 42 | 256 | 0.822195 | 0.776217 | 0.822171 | 0.328358 |
| E005 | Class-balanced CE, effective number beta=0.9999 | 42 | 256 | 0.832517 | 0.784512 | 0.831700 | 0.303855 |
| E006 | E005 re-run with seed 13 | 13 | 256 | 0.830243 | **0.784825** | 0.830773 | 0.342222 |

**Interpretation:** E005/E006 achieved validation Macro F1 0.784512/0.784825, but a paired Weighted CE run at seed=13 is needed before judging which loss generalizes more reliably. Changes below refer to comparisons under a fixed validation split; they are not significance tests.

## Record format

Each `E00x/` folder contains:
- `notebook.ipynb`: execution outputs and Colab-specific metadata removed; training logic retained.
- `config.json`: actual experimental configuration.
- `validation_metrics.json`: overall validation metrics.
- `validation_classification_report.csv`: precision/recall/F1 across specialties; **aggregates only**.
- `training_summary.json`: chosen checkpoint and training run summary.
- `comparison.md`: what changed, previous-run differences, caveats.

## Privacy, provenance and reproducibility

This is a **public** GitHub repository. **Do not commit** patient narratives, row-level labels/predictions, dataset CSVs, frozen test material, raw checkpoint/model weights, Colab output logs, tokens, credentials or proprietary data. Original datasets and complete experiment outputs remain in private/permissioned Google Drive storage.

Source experiments reside under `My Drive/Bitirme Projesi - Model Geliştirme/02 - Deney Çıktıları/`. Original run notebooks reside under `My Drive/Colab Notebooks/`. The historic top-level README describes earlier work and is not overwritten by this archive.

This repository version preserves the **reported results and code**, not execution evidence that the notebooks were rerun in GitHub Actions. The model is a research prototype, **not** a diagnostic or referral tool cleared for patient use.
