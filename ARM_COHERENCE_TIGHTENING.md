# Arm-Coherence Tightening + THINGS/Kinematic Notes

Date: 2026-12-23

## Do the assessments help?

Yes. The spiral-control failure is correctly read as a turning point: the original zone is a **generic multi-ridge flag**, not residual-shell specific. The highest-value next method is a **discriminative arm/ring veto**, not more dwarf-only benchmarks.

## New features (on existing mom0 maps)

| Feature | Definition |
|---------|------------|
| **m2** | Fraction of azimuthal Fourier power in mode m=2 (mid-disk annulus 0.25–0.75 R95) |
| **m_dom** | Dominant non-zero Fourier mode fraction |
| **continuity** | Mean fractional azimuthal run-length of ridge occupancy at radial peak bins |
| **rad/az** | Variance ratio of radial vs azimuthal intensity profiles |

## Group means

| Class | n | m2 | continuity | zone (old) |
|-------|---|-----|------------|------------|
| **Spirals** | 4 | **0.66** | **0.46** | 100% |
| Zone dwarfs | 4 | **0.21** | **0.15** | 100% |
| Neg. dwarfs | 3 | 0.53 | 0.00 | 0% |

Spirals are **azimuthally organized** (high m2, high continuity). Zone dwarfs are **radially nested but azimuthally broken** (low m2, low continuity).

## Proposed tightened cut

```
old zone  AND  m2 < 0.25  AND  continuity < 0.35
```

| Galaxy | Class | old zone | m2 | cont | **tight** |
|--------|-------|----------|-----|------|-----------|
| DDO50 | z-dwarf | True | 0.10 | 0.13 | **True** |
| DDO70 | z-dwarf | True | 0.23 | 0.04 | **True** |
| NGC4214 | z-dwarf | True | 0.15 | 0.10 | **True** |
| IC1613 | z-dwarf | True | 0.37 | 0.33 | False |
| NGC2403 | spiral | True | 0.66 | 0.69 | **False** |
| NGC3198 | spiral | True | 0.72 | 0.54 | **False** |
| NGC4736 | spiral | True | 0.68 | 0.19 | **False** |
| NGC5055 | spiral | True | 0.58 | 0.40 | **False** |

**Result:** all 4 spirals rejected; 3/4 former zone dwarfs retained. IC1613 is intermediate (elevated m2).

## Dictionary update

| Entry | Signature |
|-------|-----------|
| Spiral/ring-dominated | high score, high m2, high continuity |
| Shell-compatible (tight) | high score, low m2, low continuity, moderate closure |
| Hole-dominated | low score, N_holes ≠ ridges |
| Ambiguous | e.g. IC1613 |

## THINGS survey methodology (brief)

THINGS (Walter et al. 2008, AJ 136, 2563):
- VLA B+C+D configurations; ~6″ natural / ~10″ robust resolution
- 34 nearby galaxies; HI data cubes + mom0/mom1/mom2 products
- Public products historically via MPIA `Data_files` (used here) and NRAO
- Kinematic products: velocity fields (mom1), velocity dispersion (mom2), rotation curves (de Blok et al. 2008)
- Design goal: resolved ISM + dynamics for star formation / feedback studies — **exactly the cubes needed for kinematic follow-up**

LITTLE THINGS (Hunter et al.): analogous program for dwarfs; same product types at NRAO `things.cv.nrao.edu`.

## Kinematic metrics (next physical layer)

Morphology alone still confounds mechanism. With mom1/cubes:

1. **Circular residual map** — subtract tilted-ring model; inspect residual velocity along ridge loci
2. **Expansion signature** — line-of-sight pattern consistent with radial outflow on arc segments (shell hypothesis)
3. **Arm streaming** — coherent residual along spiral phase (spiral hypothesis)
4. **Ridge velocity continuity** — high continuity → arm; fragmented → broken arcs/shells
5. **Local σ_v** — elevated dispersion on rims (feedback holes) vs quiet ridges

THINGS/LITTLE THINGS provide the cubes; kinematic tests are the highest physical-value step after the arm veto.

## Status

| Item | State |
|------|-------|
| Old zone | generic multi-ridge; fails spiral control |
| Arm veto (m2 + continuity) | separates spirals from most zone dwarfs on current sample |
| Hole confounder | still weak |
| Kinematics | not yet run; cubes available in surveys |
| Claim | tightened morphological class only; not residual-shell detection |
