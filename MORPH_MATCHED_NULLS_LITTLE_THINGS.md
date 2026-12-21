# Morph-Matched Nulls on LITTLE THINGS Sample

Date: 2026-12-21

## What changed

Null models are now **morph-matched**:
- **dwarf_irregular:** flocculent patchiness + multiple HI holes + mild lopsidedness
- **starburst_dwarf:** central concentration + irregular outer gas + fewer holes

Null scatter is floored at σ ≥ 0.15 to avoid inflated z from over-uniform synthetics. Primary ranking uses **Δshell** (score − 4-shell morph-matched ensemble mean).

## Results (12 LITTLE THINGS galaxies)

| Galaxy | Morph | Score | Arc | Null μ±σ | z | Shell μ | Δshell | Class |
|--------|-------|-------|-----|-----------|---|---------|--------|-------|
| IC1613 | dIrr | 5.52 | 0.50 | 2.08±0.46 | 7.4 | 2.40 | **+3.11** | SHELL-COMPAT |
| DDO70 | dIrr | 4.19 | 0.35 | 1.81±0.32 | 7.4 | 1.76 | **+2.43** | SHELL-COMPAT |
| DDO210 | dIrr | 3.90 | 0.20 | 1.81±0.42 | 5.0 | 1.62 | **+2.28** | SHELL-COMPAT |
| DDO50 | dIrr | 4.06 | 0.30 | 1.71±0.15 | 15.6 | 1.79 | **+2.27** | SHELL-COMPAT |
| NGC4214 | SB dwarf | 3.17 | 0.35 | 1.92±0.24 | 5.2 | 1.87 | **+1.30** | SHELL-COMPAT |
| DDO43 | dIrr | 2.83 | 0.15 | 1.81±0.39 | 2.6 | 1.58 | +1.26 | elevated |
| NGC3738 | dIrr | 2.90 | 0.15 | 1.71±0.35 | 3.4 | 1.96 | +0.95 | elevated |
| DDO155 | dIrr | 1.86 | 0.15 | 1.89±0.46 | −0.1 | 1.41 | +0.46 | elevated |
| NGC1569 | SB dwarf | 0.90 | 0.10 | 1.67±0.24 | −3.2 | 2.10 | −1.20 | low |
| DDO154 | dIrr | 1.26 | 0.35 | 1.83±0.40 | −1.4 | 2.98 | −1.73 | low |
| WLM | dIrr | 2.29 | 0.40 | 1.94±0.47 | 0.7 | 4.04 | −1.75 | low |
| NGC2366 | dIrr | 1.06 | 0.25 | 1.80±0.41 | −1.8 | 3.59 | −2.53 | low |

## Summary

| Metric | Value |
|--------|-------|
| n | 12 |
| Mean score | 2.83 |
| z > 2 | 7/12 |
| Δshell > 0 | 8/12 |
| Δshell > 1 | **6/12** |
| Mean Δshell | +0.57 |
| arc > 0.2 | 7/12 |

**SHELL-COMPAT** = Δshell > 1 and score > 3: **IC1613, DDO70, DDO210, DDO50, NGC4214** (5/12).

## THINGS spiral data

Attempted `things.cv.nrao.edu/things/...` and MPIA paths for NGC 2403, 3184, 5055, 6946, IC 2574, etc. All returned **404 / unreachable**. THINGS spiral mom0 maps are not available via the same host path that served LITTLE THINGS. Spiral expansion remains blocked on data access.

## Interpretation

Morph-matched nulls (with HI holes) raise the bar relative to earlier smooth/flocculent-only nulls. The high-scoring subset survives this tighter control. Low scorers remain low. Heterogeneity is preserved and more credible.

Still **not a shell detection**: ordinary irregular structure may still drive high scores. Known-ring catalog cross-match and THINGS spirals are the next controls.

## Status

Morph-matched null pipeline applied to the 12-galaxy LITTLE THINGS sample. Five galaxies remain shell-compatible under tougher nulls. THINGS spiral FITS not obtainable from this environment.
