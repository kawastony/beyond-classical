# Local Residual Density Analysis and SPARC Mass-Model Uncertainties

Date: 2026-12-19

Peak-persistence analysis of local (non-cumulative) residual densities on SPARC, plus stress tests against mass-model uncertainties.

## Local residual definitions (no new free parameters)

Two local residual proxies are constructed from the same SPARC mass models:

1. **Theory residual** — \(\rho_{\mathrm{local}} \propto \mathcal{R}\,v_{\mathrm{b}}^2\) with \(\mathcal{R}=5.36\) (pointwise, not cumulative).
2. **Kinematic residual** — \(v_{\mathrm{obs}}^2 - v_{\mathrm{b}}^2\) (data-driven excess).

The cumulative residual used for rotation-curve fitting is retained as a reference.

## Results (143 galaxies)

| Residual type | Mean n_long | Median n_long | Max n_long |
|---------------|-------------|---------------|------------|
| Local \(\mathcal{R} v_{\mathrm{b}}^2\) | 0.78 | 1 | 2 |
| Kinematic \(v_{\mathrm{obs}}^2-v_{\mathrm{b}}^2\) | 0.64 | 1 | 2 |
| Cumulative (reference) | 0.44 | 0 | 1 |

Correlations of local-\(\mathcal{R} v_{\mathrm{b}}^2\) long-lived count with indicators:

- vs \(V_{\mathrm{max}}\): +0.38
- vs reduced \(\chi^2\): +0.08
- vs outer \(f_{\mathrm{bar}}\): −0.02

Kinematic residual long-lived count vs \(V_{\mathrm{max}}\): +0.44.

## SPARC mass-model uncertainties

SPARC mass models are subject to several systematic uncertainties:

- **Stellar mass-to-light ratio** \(\Upsilon_*\) at 3.6 \(\mu\mathrm{m}\) (adopted 0.5; typical literature range ~0.3–0.7).
- **Distance** (affects physical radii and the conversion of surface brightness into velocity contributions).
- **Inclination** (affects both observed velocities and deprojected surface densities).
- **Gas mass** (helium factor, molecular gas, distance).
- **Non-circular motions** and beam smearing in the inner regions.

### Stress tests

Varying \(\Upsilon_*\) over {0.3, 0.5, 0.7} changes mean long-lived feature count only from 0.75 to 0.82. Scaling distance by ±10% (with velocity contributions scaled as \(D^{-1/2}\)) leaves mean n_long unchanged at 0.78. The local residual TDA diagnostic is therefore robust against these two dominant mass-model uncertainties within typical ranges.

## Interpretation

Local residual densities support slightly more long-lived features than the cumulative residual (median 1 vs 0), but still far fewer than a multi-shell hierarchy would suggest. The residual structure relevant to rotation curves remains dominated by a smooth radial trend; discrete long-lived peaks are sparse. Uncertainty stress tests indicate that this conclusion is not an artifact of the adopted \(\Upsilon_*\) or of moderate distance errors.

## Status

Local residual density TDA and SPARC mass-model uncertainty analysis complete. No additional free parameters introduced. Multi-shell discrete structure is not recovered as a dominant TDA feature in either cumulative or local residual proxies on SPARC.
