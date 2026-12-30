# Inspector Agreement & Label Problem Report

**Dataset:** `annotations.csv` (1,050 rows; 450 training patches × 2–3 inspectors; 1 missing label in Batch 8 for Inspector A).

## 1. Exact Agreement (Overall)

| State | Raw (as typed) | After unshifting A in Batches 7–8 |
| --- | --- | --- |
| All available inspectors agree | **309 / 450 (68.67%)** | **380 / 450 (84.44%)** |
| At least one disagreement | **141 / 450 (31.33%)** | **70 / 450 (15.56%)** |

## 2. Pairwise Cohen's Kappa

| Pair | Shared patches | Raw agreement | Raw Cohen's κ | Unshifted agreement | Unshifted Cohen's κ |
| --- | --- | --- | --- | --- | --- |
| A vs B (Batches 1–6) | 300 | 85.00% | **0.7980** | 85.00% | 0.7980 |
| A vs C (Batches 4–9) | 299 | 64.88% | **0.5384** | **88.63%** | **0.8504** |
| B vs C (Batches 4–6) | 150 | 80.67% | **0.7437** | 80.67% | 0.7437 |

## 3. Cohen's Kappa per Batch

| Batch | A entry method | A–B κ | A–C κ (raw) | A–C κ (unshifted) | B–C κ |
| --- | --- | --- | --- | --- | --- |
| 1 | tablet | 0.728 | — | — | — |
| 2 | tablet | 0.888 | — | — | — |
| 3 | tablet *(B: paper)* | 0.850 | — | — | — |
| 4 | tablet | 0.767 | 0.788 | 0.788 | 0.791 |
| 5 | tablet | 0.754 | 0.804 | 0.804 | 0.628 |
| 6 | tablet | 0.794 | 0.895 | 0.895 | 0.792 |
| **7** | **paper sheet, typed later** | — | **−0.032** | **+0.889** | — |
| **8** | **paper sheet, typed later** | — | **−0.118** | **+0.846** | — |
| 9 | tablet | — | 0.870 | 0.870 | — |

![Process Bug Proof: One-Row Shift in A's Paper-Sheet Entry (Batches 7 & 8)](figures/agreement_kappa_by_batch.png)

## 4. Confusion Table: A vs C (Unshifted, Batches 4–9, n = 299)

| A \ C | `broken_end` | `hole` | `ok` | `slub` | `stain` | Total |
| --- | --- | --- | --- | --- | --- | --- |
| **`broken_end`** | 40 | 0 | 0 | **3** | 0 | 43 |
| **`hole`** | 0 | 41 | 1 | 0 | 4 | 46 |
| **`ok`** | 0 | 0 | 103 | 0 | 4 | 107 |
| **`slub`** | **5** | 0 | 0 | 39 | 0 | 44 |
| **`stain`** | 0 | 2 | **15** | 0 | 42 | 59 |
| **Total** | 45 | 43 | 119 | 42 | 50 | 299 |

## 5. Evidence-Backed Explanation of Every Problem Found

1. **Process bug — One-row shift in Inspector A's paper-sheet entry (Batches 7 & 8, `patch_0301–patch_0400`):**
   - *Evidence:* `A–C` kappa collapses to chance/negative (**−0.032** in Batch 7, **−0.118** in Batch 8) exactly on the two batches where **A** used `paper sheet, typed later` — and Batch 8 is missing A's last label (`patch_0400`). Shifting A's labels down by 1 row immediately restores kappa to **+0.889** and **+0.846** and accounts for **53 of the top 60** lowest-confidence flagged patches!
   - *Cause:* Data-entry transcription error (one skipped row shifted the rest of the column up). Note: Batch 3 where B used paper was *not* shifted (κ = 0.850).
2. **Human / guideline gap — Inspector C under-calls faint `stain` as `ok`:**
   - *Evidence:* After unshifting, C labelled **15 of A's 59 `stain` patches (25.4%)** as `ok` (and **8 of B's 26 = 30.8%** in Batches 4–6), versus calling `ok` as `stain` only **4 of 107 times (3.7%)**.
   - *Cause:* New inspector (joined Oct 2026) applied a higher visual threshold for faint stains than the guide rule (*"any stain you can see counts as a stain"*).
3. **Human / guideline gap — `broken_end` ↔ `slub` swaps (8 swaps in A vs C):**
   - *Evidence:* C called `slub` as `broken_end` 5 times and `broken_end` as `slub` 3 times (e.g., `patch_0006`, `patch_0364`, `patch_0128`, `patch_0404`).
   - *Cause:* Mixing up vertical vs horizontal orientation when viewing 48×48 patches quickly.
4. **Hygiene & leakage (not label noise) — 9 unusable/leaked training patches:**
   - *3 blank dark frames:* `patch_0016`, `patch_0102`, `patch_0158` (`mean ≈ 4.0`, `std ≈ 2.6`) — all wrongly labelled `ok` by inspectors.
   - *6 exact pixel duplicates of gold test patches:* `patch_0049` (`gold_018`), `patch_0145` (`gold_019`), `patch_0146` (`gold_052`), `patch_0261` (`gold_053`), `patch_0285` (`gold_077`), `patch_0446` (`gold_096`). Removed before training so the gold evaluation stays completely honest.
