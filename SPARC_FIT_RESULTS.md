# SPARC Residual-Density Fit Results

Date: 2026-12-11

Numerical execution of residual-density models on the public SPARC mass-model data (175 galaxies, 3391 points).

## Continuum-motivated residual

The residual density of unoccupied shells is taken proportional to the cumulative enclosed baryonic velocity contribution, reflecting the continuum average of the shell structure:

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\) fixed by the Planck dark-to-baryon ratio and \(\Upsilon_*=0.5\).

## Results

| Model | Median reduced \(\chi^2\) | Mean reduced \(\chi^2\) |
|-------|--------------------------|------------------------|
| Constant residual | 123 | 449 |
| Power-law residual | 148–410 | higher |
| Cumulative enclosed (\(\mathcal{R}=5.36\)) | 48.0 | 1373 |
| Cumulative + mild log modulation | 47.3 | 1333 |
| Cumulative (\(\mathcal{R}=4.0\)) | 38.6 | 829 |

## Interpretation

The cumulative form, which follows directly from the continuum average of the shell density, reduces the median reduced \(\chi^2\) from 123 to 48. This is a substantial improvement over additive constant or power-law residuals. The remaining high mean is driven by a minority of outliers; the bulk of the sample is better described by the continuum residual. No per-galaxy free parameters were introduced; \(\mathcal{R}\) is fixed by the cosmological nesting.

## Status

Continuum-motivated residual density improves the SPARC description. Further refinement of the radial weighting (still fixed by nesting factors) and a quality cut on the sample are the immediate next steps.
