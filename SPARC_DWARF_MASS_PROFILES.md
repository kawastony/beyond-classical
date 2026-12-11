# SPARC Dwarf Mass Profiles

Date: 2026-12-12

Radial mass profiles for the SPARC dwarf subsample under the cumulative residual model.

## Sample

Lelli et al. (2016) SPARC mass models. Dwarfs defined as \(V_{\mathrm{max}} < 80\,\mathrm{km\,s^{-1}}\) (56 galaxies).

Mass definitions (\(G = 4.302\times 10^{-3}\,\mathrm{kpc\,M_\odot^{-1}\,(km\,s^{-1})^2}\), \(\Upsilon_*=0.5\)):

\[
M_{\mathrm{dyn}}(R) = \frac{v_{\mathrm{obs}}^2 R}{G},\quad
M_{\mathrm{bar}}(R) = \frac{(v_{\mathrm{gas}}^2 + \Upsilon_* v_{\mathrm{disk}}^2) R}{G},\quad
M_{\mathrm{res}}(R) = \frac{\mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}} R}{G}
\]

with \(\mathcal{R}=5.36\).

## Outer-mass statistics

| Quantity | Median | 25th | 75th |
|----------|--------|------|------|
| \(M_{\mathrm{dyn}}\) (outer) | \(4.0\times 10^6\,M_\odot\) | \(1.5\times 10^6\) | \(7.7\times 10^6\) |
| \(M_{\mathrm{bar}}\) (outer) | \(0.88\times 10^6\,M_\odot\) | \(0.37\times 10^6\) | \(2.5\times 10^6\) |
| \(M_{\mathrm{res}}\) (outer) | \(4.0\times 10^6\,M_\odot\) | \(1.4\times 10^6\) | \(9.6\times 10^6\) |
| \(f_{\mathrm{bar}}\) (outer) | 0.28 | 0.18 | 0.36 |

## Radial mass fractions (medians)

| Fractional radius | Median \(f_{\mathrm{bar}}\) | Median \(f_{\mathrm{res}}\) |
|-------------------|---------------------------|---------------------------|
| 0.25 | 0.329 | 1.159 |
| 0.50 | 0.304 | 1.020 |
| 0.75 | 0.273 | 0.986 |
| 1.00 | 0.276 | 1.048 |

## Median absolute masses (log10 M☉)

| Fractional radius | log \(M_{\mathrm{dyn}}\) | log \(M_{\mathrm{bar}}\) | log \(M_{\mathrm{res}}\) |
|-------------------|-------------------------|-------------------------|-------------------------|
| 0.25 | 5.46 | 5.08 | 5.59 |
| 0.50 | 6.19 | 5.60 | 6.13 |
| 0.75 | 6.44 | 5.78 | 6.43 |
| 1.00 | 6.60 | 5.94 | 6.61 |

## Interpretation

Across the SPARC dwarf subsample the residual mass tracks the dynamical mass at all fractional radii (median \(f_{\mathrm{res}} \approx 1\)). The baryonic mass remains a minority contributor (median \(f_{\mathrm{bar}}\) declining gently from ~0.33 at 0.25 Rmax to ~0.28 at Rmax). The cumulative residual therefore supplies the dominant mass contribution at every radius without requiring a galaxy-specific halo profile. The near-constancy of the residual-to-dynamical ratio is a direct consequence of the fixed residual density scaled to the local baryonic cumulative.

## Status

SPARC dwarf mass-profile analysis complete. The cumulative residual form remains unchanged.
