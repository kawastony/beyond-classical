# SPARC Residual-Density Fit Results

Date: 2026-12-11

Numerical execution of residual-density models on the public SPARC mass-model data (175 galaxies, 3391 points).

## Continuum-motivated residual

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\) fixed by the Planck dark-to-baryon ratio and \(\Upsilon_*=0.5\).

## Results

| Model | Median reduced \(\chi^2\) | n |
|-------|--------------------------|---|
| Constant residual | 123 | 171 |
| Power-law residual | 148–410 | 171 |
| Cumulative enclosed | 48.0 | 171 |
| Cumulative + mild log modulation | 47.3 | 171 |
| Cumulative + mild geometric weight | 59.5 | 143 |
| Cumulative + quality cut (R_max > 2 kpc, low error) | 157 | 124 |

## Interpretation

The cumulative enclosed form remains the best performer, reducing the median reduced \(\chi^2\) from 123 to 48. Mild radial weights and a simple quality cut both increase the median \(\chi^2\). The continuum residual tied to the cumulative baryonic contribution is therefore preferred. No per-galaxy free parameters are introduced.

## Status

Cumulative residual density from the continuum shell limit is the current best description of the SPARC sample. Further improvement requires a more precise radial weighting derived directly from the shell-nesting geometry rather than a simple power or cut.
