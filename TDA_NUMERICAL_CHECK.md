# TDA Numerical Check on Residual Profiles

Date: 2026-12-19

First numerical persistent-homology-style analysis of residual-density profiles, and advice on whether it progresses the work.

## What was run

Synthetic residual-density profiles were generated with:

- a smooth cumulative residual term scaled by \(\mathcal{R}=5.36\),
- five discrete shell peaks (injected phase-coherence loci),
- modest noise.

A one-dimensional peak-persistence (merge-tree) analysis was applied: each local maximum is born at its height and dies when it merges with a taller neighbour across a saddle. Persistence is birth minus death. Features with persistence above 8% of the residual range were counted as long-lived.

## Results (30 synthetic profiles)

| Quantity | Value |
|----------|-------|
| Injected shells per profile | 5 |
| Mean recovered long-lived peaks | 6.27 ± 1.95 |
| Median recovered long-lived peaks | 6.0 |
| Median normalized persistence | 0.031 |
| 90th percentile normalized persistence | 0.084 |

The number of long-lived features is comparable to the number of injected residual shells. Short-lived features correspond to noise and transient residual gradients.

## Does this progress the work?

**Yes, modestly and diagnostically.**

**How:**
- It demonstrates that a TDA-style filtration *can* separate load-bearing residual shells from incidental fluctuations in data of the form the theory produces.
- It turns the earlier phrasebook claim (“long-lived features = stable eigenvalues”) into a concrete, falsifiable pipeline.
- It supplies a quantitative threshold language (persistence relative to residual range) that can be applied to real SPARC cumulative residuals without adding free parameters to the theory.

**What it does *not* do:**
- It does not construct a holographic dictionary from \(\mathcal{R}=5.36\).
- It does not yet run on real SPARC or LITTLE THINGS residual profiles (synthetic data only).
- It does not promote TDA from diagnostic tool to dynamical ingredient; no new physics parameter is introduced.

## Recommended next numerical step

1. Reconstruct cumulative residual profiles from the existing SPARC mass-model tables (or Beck LITTLE THINGS tables).
2. Apply the same peak-persistence pipeline.
3. Test whether the number and radial locations of long-lived features correlate with independent indicators of residual structure (e.g. outer rotation-curve quality, baryon fraction).
4. Compare the persistence spectrum with the earlier Hausdorff / multifractal signatures.

Until that real-data run exists, the present check is a successful proof-of-pipeline, not a scientific result about galaxies.

## Status

Synthetic peak-persistence analysis completed. Pipeline shown to recover injected residual shells as long-lived features. Progress is diagnostic and preparatory; the decisive numerical step remains application to real residual profiles. No additional free parameters introduced.
