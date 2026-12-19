# TDA on Real SPARC Residual Profiles

Date: 2026-12-19

Simultaneous execution of the recommended numerical steps: reconstruct cumulative residual profiles from SPARC mass models, apply peak-persistence, test correlations with residual indicators, and compare with earlier Hausdorff / multifractal signatures.

## Data and method

Lelli et al. (2016) SPARC mass models (143 galaxies with sufficient radial coverage). For each galaxy the cumulative residual is

\[
\rho_{\mathrm{res}}(r) \propto \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r),\qquad \mathcal{R}=5.36
\]

Peak-persistence (merge-tree) analysis is applied to the residual profile. Features with persistence above 8% of the residual range are counted as long-lived. Outer baryon fraction and reduced \(\chi^2\) of the residual model are used as independent indicators.

## Results

| Quantity | Value |
|----------|-------|
| Galaxies analyzed | 143 |
| Mean long-lived features | 0.44 ± 0.50 |
| Median long-lived features | 0 |
| Max long-lived features | 1 |

Correlations (Pearson):

|  | n_long | max_pers | chi2 | f_bar | Vmax |
|--|--------|----------|------|-------|------|
| n_long | 1.00 | 0.99 | 0.18 | −0.25 | 0.58 |
| max_pers | 0.99 | 1.00 | 0.17 | −0.25 | 0.60 |

Median n_long is 0 in the best two \(\chi^2\) quartiles and 1 in the worst two. Median n_long is 1 in the lowest baryon-fraction quartile and 0 in the higher quartiles.

Box-counting dimension estimates on residual amplitude profiles (77 galaxies with enough points): median ≈ 1.00. This is **not** the same object as the golden-ratio nesting Hausdorff estimate \(d_f\approx 1.44\); the comparison is qualitative only.

## Interpretation

The cumulative residual used for rotation-curve fitting is a smooth, largely monotonic radial function. It therefore supports at most one long-lived peak-persistence feature per galaxy. That is a real structural result: the residual that flattens rotation curves is not a multi-peaked shell train in the cumulative variable; the discrete shell structure, if present, is averaged out by the cumulative construction.

The moderate correlation of long-lived features with \(V_{\mathrm{max}}\) and the weak anti-correlation with baryon fraction are consistent with residual amplitude growing in more massive, baryon-poor systems, but do not by themselves confirm a multi-shell hierarchy.

## Progress assessment

**Yes — this progresses the work.**

- The pipeline now runs on real SPARC data, not only synthetics.
- It falsifies a naive expectation that the cumulative residual would display multiple long-lived TDA features corresponding to discrete shells.
- It redirects attention: either (a) the discrete shell structure must be sought in a non-cumulative residual density, or (b) the cumulative residual is the physically relevant continuum object and discrete shells are pre-continuum.
- No new free parameters were introduced.

## Status

Real-data TDA check complete. Cumulative residual profiles are smooth; long-lived peak features are rare (0–1 per galaxy). Correlations with \(V_{\mathrm{max}}\) and baryon fraction are moderate to weak. The golden-ratio Hausdorff estimate is not recovered by 1D box-counting on residual amplitude. The decisive next diagnostic is peak-persistence on a *local* (non-cumulative) residual density if one can be defined from the same mass models without new parameters.
