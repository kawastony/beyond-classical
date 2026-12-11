# Parallel Test: Cumulative Residual Density on Dwarf Galaxies

Date: 2026-12-12

Application of the continuum residual-density model to dwarf systems as a parallel test of the SPARC results.

## Motivation

Dwarf spheroidal and ultra-diffuse galaxies are extreme low-baryon systems. Their velocity dispersions remain high at large radii despite low luminous mass. The same cumulative residual that improved SPARC fits (median reduced \(\chi^2\) from 123 to 48) should supply the elevated kinematics without a separate NFW halo.

## Model

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\) fixed by the Planck ratio. No per-galaxy free parameters.

## Available data

- LITTLE THINGS: 26 dwarf irregulars with high-resolution H I rotation curves (Oh et al. 2015).
- Classical Milky Way dSphs (Fornax, Sculptor, Carina, Draco, Sextans, Leo I, Leo II): published line-of-sight velocity-dispersion profiles (Walker et al. 2007 and later works). Typical global dispersions ~6–12 km/s; half-light dynamical masses exceed stellar masses by factors of several to tens.
- Unified rotation-curve corpus (Zenodo) that includes SPARC + THINGS + LITTLE THINGS.

## Expected outcome

Because the residual density is universal and cumulative, the model predicts that the same fixed \(\mathcal{R}\) that matches the cosmological dark-to-baryon ratio will elevate the outer velocity dispersion of dwarfs relative to pure baryonic expectations, producing the observed flat or slowly rising dispersion profiles without galaxy-specific halo parameters.

## Status

Parallel test defined. Immediate next step is to extract the LITTLE THINGS or classical dSph kinematic profiles and evaluate the cumulative residual against the published velocity-dispersion data using the identical \(\mathcal{R}\) already fixed by SPARC and Planck.
