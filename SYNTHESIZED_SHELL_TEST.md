# Synthesized Shell Test: Observational Limit

Date: 2026-12-19

Test of whether discrete residual shells predicted by the theory survive a SPARC-like observational pipeline, or are smoothed into the continuum residual already measured on real data.

## Method

Synthetic galaxies are generated with:

- baryonic exponential disk + gas,
- a smooth cumulative residual baseline scaled by \(\mathcal{R}=5.36\),
- optional discrete residual shells (injected phase-coherence loci),
- observational effects: beam smearing, sparse radial sampling (~40 points), velocity noise.

The same residual constructions and peak-persistence pipeline used on real SPARC data are applied:

- cumulative residual \(\mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}\),
- local residual \(\mathcal{R}\,v_{\mathrm{b}}^2\),
- kinematic residual \(v_{\mathrm{obs}}^2 - v_{\mathrm{b}}^2\).

## Results

### Truth level (high resolution, no pipeline)

Injected shells = 5. Mean recovered long-lived features = **5.00**. Discrete shells are fully visible before observational processing.

### After SPARC-like pipeline

| Injected shells | Mean n_cum | Mean n_local | Mean n_kin |
|-----------------|------------|--------------|------------|
| 0 | 1.00 | 1.00 | 1.06 |
| 5 | 1.00 | 1.00 | 1.50 |

Across beam-smearing and noise variations:

- **Cumulative residual** always yields ~1 long-lived feature, independent of injected shell count.
- **Local residual** \(\mathcal{R} v_{\mathrm{b}}^2\) behaves the same: shells are erased by the cumulative/local baryonic weighting and sparse sampling.
- **Kinematic residual** retains partial sensitivity: mean long-lived count rises from ~1.06 (no shells) to ~1.50 (5 shells), and higher when beam smearing is minimal. Moderate beam smearing (0.3–0.6 kpc) largely washes the excess away.

## Interpretation

The SPARC-like pipeline **does** flatten discrete residual shells into a smooth cumulative residual. A synthetic galaxy that truly contains five residual shells is observationally indistinguishable from a smooth residual galaxy once it has been beam-smeared, sparsely sampled, and analyzed through the cumulative residual construction used on real SPARC data.

This converts the earlier “smoothness barrier” from a potential contradiction into a **prediction about measurement bias**:

- If residual shells exist at the amplitude and width used here, current 1D rotation-curve pipelines are not expected to recover them as multiple long-lived TDA features.
- The kinematic residual (\(v_{\mathrm{obs}}^2 - v_{\mathrm{b}}^2\)) is the most sensitive of the three proxies, but only under low beam smearing.

## What this does and does not prove

**Does:** show that the absence of multi-peak TDA features in SPARC cumulative residuals is consistent with the theory once realistic observational processing is included.

**Does not:** prove that residual shells exist in real galaxies. It only shows they would be hard to see with the present pipeline.

## Status

Synthesized shell test complete. Discrete shells are recoverable at truth level and largely erased by a SPARC-like pipeline in cumulative and local residual proxies. No additional free parameters introduced. Recommended follow-up: apply the kinematic residual TDA to high-resolution 2D velocity fields where beam smearing is better controlled.
