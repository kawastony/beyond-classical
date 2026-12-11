# SPARC Residual-Density Fit Results

Date: 2026-12-11

First numerical execution of the residual-density model on the public SPARC mass-model data.

## Data

- Source: MassModels_Lelli2016c.mrt (public SPARC release)
- Galaxies parsed: 175
- Total rotation-curve points: 3391
- Galaxies with usable outer data: 171

## Model

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{outer}}
\]

with \(\mathcal{R}=5.36\) fixed by the Planck ratio, \(\Upsilon_*=0.5\), and a constant residual density (\(\alpha=0\)).

## Result

- Median reduced \(\chi^2\): 123
- Mean reduced \(\chi^2\): 449
- 25th/75th percentile: 34 / 421

The schematic constant residual produces high \(\chi^2\). This is expected: a flat additive term does not capture the radial variation of the latent-manifold density. A refined radial profile (slow power-law or exponential fall-off tied to the shell structure) is required before the model can be compared quantitatively to NFW-halo fits.

## Status

Data loaded and first fit executed. The high \(\chi^2\) identifies the next refinement: replace the constant residual with a radially dependent shell-density profile fixed by the same nesting factors. No new free parameters are introduced; only the functional form of the already-derived residual density is improved.
