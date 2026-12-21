# LITTLE THINGS Sample: Radial-Nesting Scores

Date: 2026-12-21

First multi-galaxy application of the radial-nesting score to real HI moment-0 maps.

## Data

12 LITTLE THINGS robust-weighted primary-beam-corrected moment-0 maps from `things.cv.nrao.edu`:
WLM, DDO210, DDO154, DDO70, DDO155, DDO43, DDO50, NGC1569, NGC2366, NGC3738, NGC4214, IC1613.

## Ranked results (by z vs matched null)

| Galaxy | Score | Peaks | Arc | Closure | Null μ | z vs null | Shell μ | Δshell |
|--------|-------|-------|-----|---------|--------|-----------|---------|--------|
| DDO50 | 4.06 | 3 | 0.30 | 0.40 | 1.63 | high | 1.52 | +2.53 |
| NGC4214 | 3.17 | 2 | 0.35 | 0.40 | 1.75 | high | 1.46 | +1.70 |
| DDO70 | 4.19 | 3 | 0.35 | 0.35 | 1.69 | high | 1.46 | +2.73 |
| IC1613 | 5.52 | 4 | 0.50 | 0.25 | 1.74 | high | 2.18 | +3.33 |
| NGC3738 | 2.90 | 2 | 0.15 | 0.15 | 1.54 | high | 1.73 | +1.17 |
| DDO43 | 2.83 | 2 | 0.15 | 0.35 | 1.62 | high | 1.42 | +1.41 |
| WLM | 2.29 | 1 | 0.40 | 0.25 | 1.56 | high | 3.47 | −1.19 |
| DDO210 | 3.90 | 3 | 0.20 | 0.35 | 1.85 | 4.53 | 1.47 | +2.43 |
| DDO155 | 1.86 | 1 | 0.15 | 0.30 | 1.99 | −0.25 | 1.47 | +0.39 |
| NGC2366 | 1.06 | 0 | 0.25 | 0.30 | 1.71 | −2.04 | 2.89 | −1.82 |
| NGC1569 | 0.90 | 0 | 0.10 | 0.15 | 1.69 | −2.34 | 1.84 | −0.94 |
| DDO154 | 1.26 | 0 | 0.35 | 0.25 | 1.60 | −7.14 | 2.27 | −1.02 |

## Summary

| Statistic | Value |
|-----------|-------|
| n galaxies | 12 |
| Mean score | 2.83 ± 1.37 |
| z > 2 | 8/12 |
| Mean Δshell | +0.89 |
| Mean arc | 0.27 |
| arc > 0.2 | 7/12 |

**Caution on z:** several null ensembles have very small scatter on the galaxy mask, inflating z. Prefer **score**, **Δshell**, and **arc** as more stable discriminants.

## Interpretation

- A **majority** of the sample (8/12) exceeds the no-shell null on the nesting score.
- Several dwarfs (IC1613, DDO70, DDO50, DDO210) sit in or above the 4-shell synthetic range (Δshell > 0).
- A clear low-score group exists (NGC1569, NGC2366, DDO154) — the metric is not always high.
- High arc fractions appear in several systems; this is the ring-control-relevant signature from earlier work.

This is **survey-level pilot evidence**, not a detection of residual-density shells. Ordinary dwarf HI morphology (holes, arms, irregular structure) can elevate scores. The distribution is heterogeneous, which is scientifically useful: the score can be high or low.

## Conceptual notes (from concurrent framing)

- This step remains **calibration / falsifiability**, not a more fundamental derivation.
- Residual density as unintegrated potential; mass insertion (Law 2) as concentrated inertia that drives elongation of the developmental manifold — consistent with the macro residual program.
- Narrative six-law mapping is a parallel application domain; it does not alter the HI observational pipeline.

## Status

Real 12-galaxy LITTLE THINGS sample scored. Heterogeneous high/low nesting scores; several systems shell-compatible on Δshell. Null z-values often overstated due to tight synthetic scatter. Next: tighter morph-matched nulls, ring catalog cross-match, and expansion with THINGS spirals when available.
