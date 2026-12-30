# One-Page Labelling Guide: Tantuvi Textiles Fabric Patches

**48 × 48 px greyscale cloth patches** · Warp runs top–bottom · Weft runs left–right · Dark table beneath cloth.

## Decision Order (Stop at the First "Yes")

1. **Blank / completely black frame (`mean < 15`)?** → **Do NOT label**; flag for camera check.
2. **Very dark, ragged tear where the black table shows through?** → **`hole`**
3. **Thin, dark *vertical* line across most of the patch?** → **`broken_end`**
4. **Short, bright *horizontal* lump/streak?** → **`slub`**
5. **Any soft, darker fading smudge/spot (even very faint)?** → **`stain`**
6. **Otherwise (gentle lighting fade from side to side is normal):** → **`ok`**

![Improved Labelling Guide: Clear vs Difficult Examples per Class](figures/labelling_guide_examples.png)

| Label | Short rule | Clear example | Difficult example (watch out!) |
| --- | --- | --- | --- |
| **`ok`** | Clean weave. Side-to-side lighting drift is normal. | `patch_0005` | `patch_0027` (bright patch, subtle weave contrast — still clean) |
| **`hole`** | Very dark, ragged edge; dark table shows through. | `patch_0275` | `patch_0431` (small tear near top edge — still a hole, not stain) |
| **`stain`** | Soft dark smudge with fading edges. **If you can see it, count it.** | `patch_0162` | `patch_0363` (very faint smudge on upper right — often missed as `ok`) |
| **`broken_end`** | Thin dark **vertical** line (warp thread missing/broken). | `patch_0128` | `patch_0340` (low-contrast vertical line on dark background) |
| **`slub`** | Short bright **horizontal** streak (thick weft yarn). | `patch_0006` | `patch_0255` (small short bright streak on right — do not miss as `ok`) |

## Entry Rules (Mandatory)

- **Tablet only — no paper sheets.** Every tap must stay bound to its `image_id` to prevent row-shift errors.
- **No guessing on unreadable frames.** Flag black/blank images instead of defaulting to `ok`.

## 20-Patch Independent Calibration Check

> **Honesty note:** No second human inspector was available during this automated run to complete the live 20-patch inter-rater trial. Before rolling out to new hires, have a person unfamiliar with the dataset label the 20 calibration patches below (`clean_labels.csv` holds the reference labels) using *only* this one page, and require **≥ 90% (18/20) exact agreement** (with zero `broken_end`↔`slub` swaps):
>
> `patch_0001`, `patch_0005`, `patch_0006`, `patch_0027`, `patch_0056`, `patch_0128`, `patch_0134`, `patch_0162`, `patch_0174`, `patch_0221`, `patch_0235`, `patch_0255`, `patch_0275`, `patch_0336`, `patch_0340`, `patch_0360`, `patch_0362`, `patch_0363`, `patch_0364`, `patch_0404`, `patch_0431`.
>
> *(Agreement % = matching labels ÷ 20 × 100. Inspect any mismatch immediately and update the example row above.)*
