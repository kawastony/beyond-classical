# Radial Hole Distributions and HI Shell Formation Theories

Date: 2026-12-22

## Data obtained

| Source | Status |
|--------|--------|
| CDS FTP/HTTP J/AJ/141/23 | 404 from this environment |
| VizieR default | 404 |
| **arXiv e-print 1008.1845 (Bagetakos et al. 2011)** | **Success** — full LaTeX tables extracted |
| Pokhrel et al. 2020 Table 2 (prior) | Success |
| THINGS spiral mom0 FITS | Still blocked |

Bagetakos summary (N_holes) and per-galaxy hole tables with galactocentric radius R (kpc) were parsed from the source tarball.

## Bagetakos N_holes (selected)

| Galaxy | N_holes | Diameter range (kpc) |
|--------|---------|----------------------|
| NGC 2403 | 173 | 0.10–1.78 |
| NGC 3031 | 306 | 0.09–0.57 |
| NGC 4214 | 56 | 0.11–1.23 |
| NGC 6946 | 56 | 0.20–2.14 |
| NGC 5194 | 47 | 0.29–1.34 |
| Holmberg II (DDO50) | 39 | 0.26–2.11 |
| NGC 3184 | 39 | 0.48–1.64 |
| IC 2574 | 27 | 0.32–2.02 |
| NGC 7793 | 27 | 0.10–1.06 |
| NGC 2366 | 26 | 0.21–0.69 |
| DDO 154 | 9 | 0.27–0.68 |

## Radial distribution pattern (R in kpc)

Parsed R column from individual hole tables:

| Galaxy | n | R_median | R_p16–p84 | Quartile hist (Q1–Q4) |
|--------|---|----------|-----------|------------------------|
| NGC 2403 | 174 | 6.6 | 3.2–10.3 | ~equal (44/40/45/45) |
| NGC 6946 | 57 | 7.5 | 5.4–11.8 | ~equal |
| NGC 5194 | 47 | 5.2 | 3.4–8.5 | ~equal |
| NGC 4214 | 55 | 3.0 | 1.6–4.2 | ~equal |
| Holmberg II | 39 | 3.1 | 1.8–4.3 | ~equal |
| NGC 2366 | 25 | 2.8 | 1.6–3.5 | ~equal |
| DDO 154 | 8 | 2.3 | 1.3–3.5 | ~equal |

**Pattern:** Cataloged HI holes are distributed **broadly and roughly uniformly** across galactocentric radius (within each galaxy’s observed range). They do **not** pile up at a few discrete radii. Quartile histograms are nearly flat.

That is the opposite of what a **nested multi-shell residual** would prefer: recurrence at quasi-discrete radial loci (the signal the radial-nesting score targets).

## Link to LITTLE THINGS nesting scores

Prior cross-match (Pokhrel N_holes vs nesting):

- High nesting **without** many holes: DDO210 (N_h=1)
- Low nesting **with** many holes: NGC2366 (N_h=11), DDO154 (N_h=9)
- High nesting **with** many holes: DDO50 (N_h=41)

Combined with Bagetakos radial stats:

1. Hole **count** is neither necessary nor sufficient for high nesting.
2. Hole **radial distribution** in spirals/dwarfs is typically smooth across R, not nested peaks.
3. Therefore a high radial-nesting score is unlikely to be produced solely by a standard feedback-hole population unless those holes are themselves radially organized (which the catalogs do not show as the default).

## HI shell / hole formation theories (concise)

Standard astrophysical channels:

1. **Stellar feedback (supernovae + winds)**  
   Expanding bubbles from young stellar associations. Dominant explanation in THINGS/LITTLE THINGS literature (Bagetakos 2011; Pokhrel 2020). Predicts holes correlated with recent SF, expansion velocities ~5–30 km/s, kinetic ages ~10–100 Myr. Radial distribution follows SF history and disk gas, not discrete global eigen-radii.

2. **Turbulence and disk instabilities**  
   Can open voids without a single central cluster. Still expects stochastic spatial distribution.

3. **Infall / ram-pressure / companion interactions**  
   Can create large asymmetric holes or arcs; usually one-sided or outer-disk, not concentric multi-shell stacks.

4. **Resonant rings (bar/spiral)**  
   Produce **closed** annular overdensities at Lindblad-type radii — morphologically closer to rings than to partial nested arcs. Our ring-control metric (high closure, low intermediate-arc fraction) is designed to flag this class.

5. **Residual-density / phase-coherence shells (this framework)**  
   Predicts quasi-discrete radial loci from phase-coherence structure, potentially arc-rich rather than fully closed, with nesting score elevated independent of local SF hole count. **Not confirmed** — only the diagnostic behavior is under test.

## Stronger control than hole count

The next discriminating tests (still open):

1. **Radial coincidence test:** do high-nesting galaxies show hole R histograms with discrete peaks aligned with nesting ridges? (Requires hole R lists for LITTLE THINGS SHELL-COMPAT set — Pokhrel machine-readable positions when available.)
2. **SF-matched nulls:** null maps with hole populations drawn from observed R and size distributions (Bagetakos/Pokhrel empirics), not just random holes.
3. **THINGS spiral mom0 nesting scores** with the same pipeline (data still blocked here).
4. **Type 1/2/3 hole mix** (Bagetakos morphological types) vs nesting — type-3 (broken/partial) might boost arc fraction more than type-1 (complete).

## Status

Bagetakos 2011 tables recovered via arXiv; radial hole distributions analyzed and found to be radially broad, not nested. Combined with Pokhrel cross-match, this further weakens “nesting score = hole count.” Shell formation theory context recorded. THINGS spiral FITS and full position-level LITTLE THINGS hole catalogs remain the main data gaps.
