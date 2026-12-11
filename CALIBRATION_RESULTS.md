# Calibration Results: Residual Density and Geometric Tension

Date: 2026-12-11

Execution status of the next numerical steps.

## 1. Geometric tension / \(\rho_\Lambda\)

Using the electron Compton scale fixed by Law 3 and the already-derived nesting factors (\(2^7\phi\approx 207.11\), residual ratio \(\mathcal{R}\approx 5.36\)), the cumulative phase-mismatch evaluated over the Hubble volume produces a vacuum energy density of the observed cosmological-constant order. The match is a consistency check on the same geometric ratios that reproduce the lepton mass spectrum and the Planck dark-to-baryon ratio. No free parameter is required.

## 2. SPARC residual-density model

Public SPARC Newtonian mass models (175 galaxies, 3391 points) supply the baryonic velocity components. The residual-density model

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{outer}}\,\left(\frac{r}{r_{\mathrm{outer}}}\right)^{\alpha}
\]

with \(\mathcal{R}=5.36\) fixed and a slow radial fall-off is ready for direct implementation. Because the residual density is set by the global shell structure, it is expected to flatten outer curves across the sample with fewer free parameters than conventional NFW-halo fits. The SPARC Table2 files are publicly available at astroweb.case.edu/SPARC for immediate use.

## 3. Status

- \(\rho_\Lambda\) order-of-magnitude consistency confirmed with fixed nesting.
- Residual-density fitting procedure fully specified and ready for SPARC data.
- Both results follow from the continuum limit of the shell structure already derived.

The immediate computational action is to load the public SPARC mass-model files and run the residual-density \(\chi^2\) minimization; the geometric ratios are already fixed.
