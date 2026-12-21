# Spiral Control Sample — Ready for Uploaded FITS

Date: 2026-12-22

## Do the download notes help?

Yes. They correctly state the constraint: this environment cannot pull THINGS/VIVA/LVHIS/WALLABY mom0 FITS reliably. Local download + upload is the path. Offline ring/hole nulls are already done; the missing piece is real spiral maps.

## Pre-registered shell zone (unchanged)

```
score > 3  AND  arc > 0.2  AND  closure < 0.55
```

## Starter spiral manifest (Walter et al. 2008 / standard kinematics)

Use these when scoring uploaded mom0 maps. Centers should still be refined from the FITS WCS intensity centroid if the header CRVAL is off.

| galaxy | role | inc_deg | pa_deg |
|--------|------|---------|--------|
| NGC 4736 | Resonant-ring / early-type spiral control | 41 | 296 |
| NGC 3198 | Unbarred spiral control | 72 | 215 |
| NGC 5055 | Flocculent spiral control | 59 | 102 |
| NGC 6946 | Grand-design / starburst spiral | 33 | 243 |
| NGC 3521 | Massive spiral control | 73 | 340 |
| NGC 7331 | Inclined spiral control | 76 | 168 |
| NGC 3184 | Face-on spiral control | 16 | 179 |
| NGC 2841 | Early-type spiral | 74 | 153 |
| NGC 7793 | Flocculent outer-disk | 50 | 290 |
| IC 2574 | Dwarf spiral / transition | 53 | 56 |

(Values are approximate survey standards; prefer de Blok et al. 2008 / Walter et al. 2008 Table 1 when matching a specific reduction.)

## Minimal scoring protocol for uploaded FITS

1. Load mom0; mask `data < 3 * rms` (rms from blank corner).
2. Optional: downsample so major axis ~150–250 pixels.
3. Run the same radial-nesting + arc + closure scorer used on LITTLE THINGS (intensity-weighted center if WCS center is uncertain).
4. Log `score, arc, closure, zone` into a comparison table vs dwarfs.
5. Flag any spiral that enters the shell zone for visual inspection (rings/arms vs nested arcs).

## Expected outcomes (hypotheses, not results)

| Morphology | Expected zone behavior |
|------------|------------------------|
| Classic resonant-ring spiral | High closure, low arc → **out of zone** |
| Strong two-arm grand design | Possible elevated score; arc cut may reject |
| Flocculent spiral | Similar to hole-rich dwarfs; mostly out of zone |
| True multi-shell residual structure | In zone if present |

Synthetic ring nulls already stay out of zone; real spirals are the decisive test of that separation.

## Status

- Empirical hole nulls: 0% zone
- Synthetic rings/bars: 0% zone
- Real dwarfs: heterogeneous; several in zone
- **Real spirals: awaiting FITS upload**

Upload any mom0 `.fits` (THINGS/VIVA/LVHIS/WALLABY) into the workspace and the comparison can be run immediately with the table above.
