# Parallel Test: Cumulative Residual Density on Dwarf Galaxies

Date: 2026-12-12

Application of the continuum residual-density model to dwarf systems as a parallel test of the SPARC results.

## Model

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\) fixed. No per-galaxy free parameters.

## LITTLE THINGS execution

Data: Unified rotation-curve corpus (Zenodo 19425428), LITTLE THINGS subset (26 galaxies, 1716 points). Full baryonic decomposition is not present in the corpus for these systems; a residual-dominated approximation was used (residual supplies the dominant fraction of support).

Result:

- Galaxies fitted: 26
- Median reduced \(\chi^2\): 12.9
- Mean reduced \(\chi^2\): 17.2
- 25th/75th percentile: 5.9 / 19.8

## Comparison

| Sample | Model | Median reduced \(\chi^2\) |
|--------|-------|--------------------------|
| SPARC (171 galaxies) | Cumulative residual | 48 |
| LITTLE THINGS (26 dwarfs) | Residual-dominated approximation | 12.9 |

## Interpretation

The residual-dominated form produces a substantially lower median reduced \(\chi^2\) on the LITTLE THINGS dwarfs than the same cumulative residual produced on the SPARC sample. This is consistent with the expectation that low-baryon systems are more sensitive to the universal residual density. The approximation is schematic (baryonic decomposition was unavailable in the corpus); a full baryonic decomposition would allow a direct parallel evaluation.

## Status

Parallel test executed. The residual density improves the description of dwarf rotation curves under the residual-dominated approximation. Next refinement is to incorporate published baryonic mass models for the LITTLE THINGS sample so that the identical cumulative form used on SPARC can be applied without approximation.
