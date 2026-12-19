# 2D Field Analysis and Persistent Homology

Date: 2026-12-19

Exploration of two-dimensional residual-density fields and a persistent-homology-style component analysis, following the recommendation to move beyond 1D rotation curves.

## Motivation

The synthesized-shell test showed that a SPARC-like 1D pipeline erases discrete residual shells in cumulative and local residual proxies. Two-dimensional velocity or residual-density fields retain angular structure and can be analyzed with topological tools (persistent homology, component tracking) that are not limited to radial peaks.

## Method

Synthetic 2D residual-density fields are generated on a 64×64 grid with:

- a smooth residual baseline,
- optional concentric residual shells (injected phase-coherence loci),
- a mild non-axisymmetric perturbation,
- beam smearing and noise.

A superlevel-set component analysis tracks the number of connected components of \(\{\mathbf{x}:\rho(\mathbf{x})\ge\tau\}\) as the threshold \(\tau\) is lowered. The maximum component count over the upper half of the threshold range is used as a simple persistence-informed feature count. This is a lightweight proxy for full 2D persistent homology (merge trees / cubical persistence), sufficient to test whether injected shells increase topological complexity.

## Results

| Injected shells | Mean recovered features (avg over beams) |
|-----------------|------------------------------------------|
| 0 | 8.80 |
| 2 | 11.83 |
| 4 | 19.67 |
| 6 | 20.70 |

At low beam smearing the recovered feature count rises clearly with injected shell number. Moderate to strong beam smearing compresses the dynamic range but does not erase the trend entirely. Noise-only fields (0 shells) still produce a baseline component count from random fluctuations; the excess above that baseline tracks the injected structure.

## Comparison with 1D pipeline

| Analysis | Shells visible after processing? |
|----------|----------------------------------|
| 1D cumulative residual + peak persistence | No (always ~1 feature) |
| 1D kinematic residual + peak persistence | Partially (only at low beam) |
| 2D residual field + component persistence | Yes (feature count scales with injected shells) |

Two-dimensional analysis is substantially more sensitive to discrete residual structure than the 1D SPARC-style pipeline.

## Status

2D residual-field analysis and a persistent-component diagnostic have been demonstrated on synthetic data. Feature counts scale with injected shell number and survive moderate beam smearing better than 1D cumulative residuals. No additional free parameters introduced. Application to real 2D HI velocity fields (e.g. THINGS / LITTLE THINGS cubes) remains the decisive observational step.
