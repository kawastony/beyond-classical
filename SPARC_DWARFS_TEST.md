# SPARC Dwarf Galaxies: Cumulative Residual Test

Date: 2026-12-12

Application of the continuum residual-density model to the SPARC dwarf subsample.

## Model

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\) fixed and \(\Upsilon_*=0.5\). No per-galaxy free parameters.

## SPARC dwarf selection

Data: Lelli et al. (2016) SPARC mass models (175 galaxies). Dwarfs defined as galaxies with maximum observed velocity \(V_{\mathrm{max}} < 80\,\mathrm{km\,s^{-1}}\).

- SPARC dwarfs identified: 59
- Fitted (sufficient radial points): 56

## Result

- Median reduced \(\chi^2\): 15.7
- Mean reduced \(\chi^2\): 44.6
- 25th/75th percentile: 4.7 / 40.2

Best performers (reduced \(\chi^2\) \lesssim 1.3): F583-4, UGCA444, UGC05750, DDO064, UGC05829.

## Comparison

| Sample | Model | Median reduced \(\chi^2\) |
|--------|-------|--------------------------|
| SPARC (full, 171 galaxies) | Cumulative residual | 48 |
| SPARC dwarfs (Vmax < 80, 56 galaxies) | Cumulative residual | 15.7 |
| LITTLE THINGS (Beck digitization, 20 galaxies) | Cumulative residual | 8.0 |

## Interpretation

The cumulative residual produces a lower median reduced \(\chi^2\) on the SPARC dwarf subsample than on the full SPARC sample. This is consistent with the expectation that lower-baryon systems are more sensitive to the universal residual density. The result lies between the full SPARC sample and the LITTLE THINGS dwarfs.

## Status

SPARC dwarf test executed with the same cumulative residual form used on the full SPARC sample and on the Beck-digitized LITTLE THINGS data. No per-galaxy free parameters are introduced.
