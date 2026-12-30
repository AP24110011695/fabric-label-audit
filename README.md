# Task 3: Label Quality Audit and Clean-Up

Tantuvi Textiles (fictional) wanted to know whether **bad labels** — not a small model — caused disappointing fabric defect detection. Auditing 450 training patches (without touching `gold_labels.csv` until the final test) proved that **data-entry and labelling errors were the main bottleneck**.

## Final Gold-Set Results (120 untouched test patches)

Same model and settings for every run: `StandardScaler + LogisticRegression(max_iter=2000, random_state=42)` on the 19 features from `patch_features.py`.

| Label set | Train n | Gold Macro-F1 | `broken_end` | `hole` | `ok` | `slub` | `stain` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **(a) House-rule (raw)** | 441 | **0.8681** | 0.800 | 1.000 | 1.000 | 0.778 | 0.579 |
| **(b) Unanimous-only (raw)** | 301 | **0.9254** | 0.900 | 1.000 | 1.000 | 1.000 | 0.632 |
| **(c) Cleaned labels** | 441 | **0.9536** | 0.900 | 1.000 | 0.977 | 1.000 | **0.842** |

Cleaning the labels raised macro-F1 by **+0.0855** and `stain` recall by **+26.3 percentage points** — using all 441 usable patches and beating both baselines.

## Key Findings

- **Raw agreement:** 309 / 450 agree (**68.67%**), 141 / 450 disagree (**31.33%**). After fixing the row shift: **380 / 450 agree (84.44%)**.
- **Process bug (Batches 7–8):** Inspector A's paper-sheet entries were shifted one row up (`A–C` κ = **−0.032** and **−0.118**). Shifting A down 1 row restores κ to **+0.889** and **+0.846**.
- **Human/guideline gaps:** Inspector C missed **15/59 (25.4%)** of A's `stain` patches as `ok` and swapped `broken_end` ↔ `slub` 8 times.
- **Hygiene:** Removed **3 blank dark frames** (`patch_0016`, `patch_0102`, `patch_0158`) and **6 exact pixel duplicates of gold patches** (`patch_0049`, `patch_0145`, `patch_0146`, `patch_0261`, `patch_0285`, `patch_0446`).

![Process Bug Proof](figures/agreement_kappa_by_batch.png)

## Repository Files

- `label_audit_solution.ipynb` — executed notebook with all outputs and plots visible
- `agreement_report.md` — overall/per-batch Cohen's κ, confusion table, and evidence
- `label_audit.csv` — 103 rows (9 removed, 91 relabelled, 3 kept) with actions and reasons
- `clean_labels.csv` — 441 usable training patches (`image_id,final_label`)
- `flagged_contact_sheet.png` — top 60 lowest-confidence flagged patches with captions
- `memo.md` — concise ≤300-word memo to the quality head
- `labelling_guide.md` — improved one-page guide with clear & difficult patch examples
- `figures/` — `agreement_kappa_by_batch.png`, `labelling_guide_examples.png`, `certificate_10_difficult.png`, `eye_check_20.png`
