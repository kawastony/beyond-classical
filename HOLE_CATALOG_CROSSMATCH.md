# HI Hole Catalog Cross-Match (Pokhrel et al. 2020)

Date: 2026-12-21

Cross-match of the 12-galaxy LITTLE THINGS nesting-score sample against published HI hole counts from Pokhrel, Simpson & Bagetakos (2020), AJ 160, 66 (arXiv:2006.01735), Table 2.

## Data access note

- VizieR (`astroquery.vizier`) returned HTTP 404 from this environment for J/AJ/136/2563 and J/AJ/141/23.
- CDS FTP paths also 404.
- NED image pulls were too memory-heavy for this session.
- Pokhrel Table 2 was parsed from the ar5iv HTML version of arXiv:2006.01735.
- THINGS spiral mom0 FITS remain unavailable; Bagetakos et al. (2011) THINGS hole catalog not fully ingested here.

WLM row parsing required manual correction from surrounding text (N_holes = 4, not 100).

## Cross-match table

Nesting metrics from morph-matched null analysis. Hole counts N_h from Pokhrel Table 2.

| Galaxy | Nesting score | Δshell | Class | N_holes (Pokhrel) |
|--------|---------------|--------|-------|-------------------|
| IC1613 | 5.52 | +3.11 | SHELL-COMPAT | 11 |
| DDO70 | 4.19 | +2.43 | SHELL-COMPAT | 9 |
| DDO210 | 3.90 | +2.28 | SHELL-COMPAT | **1** |
| DDO50 | 4.06 | +2.27 | SHELL-COMPAT | **41** |
| NGC4214 | 3.17 | +1.30 | SHELL-COMPAT | 21 |
| DDO43 | 2.83 | +1.26 | elevated | 15 |
| NGC3738 | 2.90 | +0.95 | elevated | 3 |
| DDO155 | 1.86 | +0.46 | elevated | 3 |
| NGC1569 | 0.90 | −1.20 | low | 5 |
| DDO154 | 1.26 | −1.73 | low | 9 |
| WLM | 2.29 | −1.75 | low | 4 |
| NGC2366 | 1.06 | −2.53 | low | 11 |

## Correlation check

| Quantity | Value |
|----------|-------|
| Spearman-like trend | **Weak / mixed** |
| Highest N_holes (DDO50=41) | SHELL-COMPAT |
| Lowest N_holes (DDO210=1) | Also SHELL-COMPAT |
| NGC2366 (N_h=11) | **low** nesting |
| DDO154 (N_h=9) | **low** nesting |

Hole count alone does **not** determine nesting score. DDO210 is shell-compatible with only 1 cataloged hole; NGC2366 is low-score with 11 holes.

## Interpretation

1. Published HI holes are a real confounder class, but they are **not a one-to-one explanation** of high nesting scores.
2. High nesting can occur with few holes (DDO210); many holes need not produce high nesting (NGC2366, DDO154).
3. The nesting score is sensitive to **radial organization** (recurrence / arcs), not only to the presence of discrete voids.
4. Residual-density shells remain unproven; ordinary holes are neither necessary nor sufficient for a high score in this sample.

## THINGS spirals / Bagetakos 2011

Not completed: VizieR and THINGS FITS hosts blocked. When available, repeat the same cross-match for spirals using Bagetakos et al. (2011) J/AJ/141/23.

## Status

Pokhrel hole catalog cross-match completed for the 12-galaxy sample. Nesting score is not reducible to hole count. THINGS spiral maps and Bagetakos catalog still pending external data access.
