# Memo: Fabric Patch Label Audit

**To:** Quality Head, Tantuvi Textiles  
**From:** ML Quality Audit  

Before buying a bigger model, we audited all 450 training patches without touching the gold test set. **Labels and data-entry errors were the main problem.**

## What went wrong

1. **Row shift (process bug):** In Batches 7–8 (`patch_0301–patch_0400`), Inspector A's paper-sheet entries shifted one row up, dropping agreement with C to chance (**κ = −0.032, −0.118**). Aligning the rows restores **κ = 0.889, 0.846**.
2. **Guideline gap:** After alignment, Inspector C still missed **25.4%** of A's `stain` patches as `ok` (15/59) and swapped vertical `broken_end` with horizontal `slub` 8 times.
3. **Bad frames & leakage:** Three blank dark frames (all labelled `ok`) and six pixel-exact duplicates of gold patches were removed.

## Impact on the gold set (120 patches, same Logistic Regression)

| Training labels | Patches | Macro-F1 | `stain` recall |
| --- | --- | --- | --- |
| Raw house-rule | 441 | 0.868 | 57.9% |
| Unanimous-only | 301 | 0.925 | 63.2% |
| **Cleaned labels** | **441** | **0.954** | **84.2%** |

Cleaning lifted macro-F1 by **+8.6 points** and `stain` recall by **+26.3 points** with zero model changes.

## Three changes for Monday morning

1. **Retire paper sheets:** Tablet-only entry locked to `image_id` so rows cannot shift.
2. **One-page visual guide:** Run a 20-patch huddle teaching orientation first and *"any faint smudge = stain."*
3. **Automated hygiene gates:** Reject blank frames (`mean < 15`) and block train/gold pixel duplicates before training.
