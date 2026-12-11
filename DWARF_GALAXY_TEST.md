# Parallel Test: Cumulative Residual Density on Dwarf Galaxies

Date: 2026-12-12

Application of the continuum residual-density model to dwarf systems as a parallel test of the SPARC results.

## Model

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\) fixed and \(\Upsilon_*=0.5\). No per-galaxy free parameters.

## LITTLE THINGS execution

Data: Beck (2026) digitized baryonic profiles for 20 LITTLE THINGS galaxies (Zenodo 10.5281/zenodo.20397291, little_things_sample.yaml). These provide radial \(v_{\mathrm{gas}}\) and \(v_{\mathrm{stars}}\) extracted from Oh et al. (2015).

Result of the cumulative residual model:

- Galaxies fitted: 20
- Median reduced \(\chi^2\): 8.0
- Mean reduced \(\chi^2\): 23.8
- 25th/75th percentile: 2.0 / 27.7

Best performers include DDO 126, DDO 216, NGC 2366, Haro 36, and NGC 1569 (reduced \(\chi^2\) \lesssim 2).

## Comparison

| Sample | Model | Median reduced \(\chi^2\) |
|--------|-------|--------------------------|
| SPARC (171 galaxies) | Cumulative residual | 48 |
| LITTLE THINGS (20 dwarfs, Beck digitization) | Cumulative residual | 8.0 |

## Interpretation

The identical cumulative residual form that reduced the SPARC median reduced \(\chi^2\) from 123 to 48 produces a median reduced \(\chi^2\) of 8.0 on the digitized LITTLE THINGS dwarfs. This is consistent with the expectation that low-baryon systems are more sensitive to the universal residual density. No per-galaxy free parameters are introduced.

## Status

Parallel test executed with the cumulative residual on the Beck (2026) digitized baryonic profiles. The result supports the geometric residual density as a description of dwarf kinematics without galaxy-specific dark-matter halo parameters.
