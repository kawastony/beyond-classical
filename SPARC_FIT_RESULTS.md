# SPARC Residual-Density Fit Results

Date: 2026-12-11

Numerical execution of residual-density models on the public SPARC mass-model data.

## Data

- Source: MassModels_Lelli2016c.mrt
- Galaxies: 175
- Points: 3391
- Galaxies fitted: 171

## Models tested

### Constant residual (\(\alpha=0\))
\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{outer}}
\]
Median reduced \(\chi^2\): 123

### Power-law residual
\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{outer}}\,\left(\frac{r}{r_{\mathrm{outer}}}\right)^{\alpha}
\]
with \(\mathcal{R}=5.36\) fixed.

| \(\alpha\) | Median reduced \(\chi^2\) |
|-----------|-------------------------|
| -0.1      | 148                     |
| -0.2      | 200                     |
| -0.3      | 255                     |
| -0.4      | 322                     |
| -0.5      | 410                     |

## Result

The constant residual outperforms the power-law fall-offs. All schematic forms yield high \(\chi^2\). This indicates that a simple additive residual (constant or power-law) does not yet capture the radial structure of the latent-manifold density. A more carefully derived functional form—tied to the shell nesting and the local baryonic gradient rather than a global outer average—is required.

## Status

Data loaded and multiple residual forms tested. The high \(\chi^2\) identifies the next refinement: derive the residual-density profile directly from the continuum limit of the shell structure rather than imposing a simple power law. No new free parameters have been introduced.
