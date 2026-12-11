# SPARC Dwarf Baryon Fractions

Date: 2026-12-12

Baryon fractions for the SPARC dwarf subsample and their relation to the cumulative residual fit quality.

## Sample and definition

Lelli et al. (2016) SPARC mass models. Dwarfs defined as \(V_{\mathrm{max}} < 80\,\mathrm{km\,s^{-1}}\) (56 galaxies with sufficient radial coverage).

Baryon fraction evaluated at the outermost reliable point:

\[
f_{\mathrm{bar}} = \frac{M_{\mathrm{bar}}}{M_{\mathrm{dyn}}} = \frac{(v_{\mathrm{gas}}^2 + \Upsilon_* v_{\mathrm{disk}}^2) R}{v_{\mathrm{obs}}^2 R}
\]

with \(\Upsilon_*=0.5\) and \(G = 4.302 \times 10^{-3}\,\mathrm{kpc\,M_\odot^{-1}\,(km\,s^{-1})^2}\).

## Baryon fraction statistics

| Statistic | Value |
|-----------|-------|
| Median \(f_{\mathrm{bar}}\) | 0.276 |
| Mean | 0.331 |
| 25th/75th percentile | 0.180 / 0.365 |
| Range | 0.062 – 1.161 |

## Correlation with residual model performance

Pearson correlations:

- \(f_{\mathrm{bar}}\) vs reduced \(\chi^2\): +0.15
- \(f_{\mathrm{bar}}\) vs \(V_{\mathrm{max}}\): −0.42
- Reduced \(\chi^2\) vs \(V_{\mathrm{max}}\): +0.03

Median \(f_{\mathrm{bar}}\) by reduced-\(\chi^2\) quartile:

| Quartile | Median \(f_{\mathrm{bar}}\) |
|----------|--------------------------|
| Q1 (best) | 0.236 |
| Q2 | 0.311 |
| Q3 | 0.251 |
| Q4 (worst) | 0.282 |

## Extreme systems

Lowest baryon fractions (\(f_{\mathrm{bar}} \lesssim 0.1\)): ESO444-G084, NGC3741, NGC1705, NGC3109, D631-7, UGCA442.

Highest baryon fractions (\(f_{\mathrm{bar}} \gtrsim 0.9\)): UGC06628, UGC04305, PGC51017, F563-V1, F574-2. Several of these exceed unity, consistent with the known sensitivity of outer dynamical masses to inclination and distance uncertainties in the original SPARC reductions.

## Interpretation

SPARC dwarfs are baryon-poor on average (median \(f_{\mathrm{bar}} \approx 0.28\)). There is no strong correlation between baryon fraction and the quality of the cumulative residual fit (Pearson +0.15). The residual density accounts for the rotation curves across the observed range of baryon fractions without requiring a galaxy-specific adjustment. The weak anti-correlation of \(f_{\mathrm{bar}}\) with \(V_{\mathrm{max}}\) is consistent with the known mass dependence of baryon retention in low-mass systems.

## Status

SPARC dwarf baryon-fraction analysis complete. The cumulative residual form remains unchanged.
