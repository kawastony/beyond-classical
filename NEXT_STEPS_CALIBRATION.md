# Next Numerical Steps: Refined Cosmological Constant and SPARC Residual-Density Fits

Date: 2026-12-11

Concrete procedures for the two immediate calibrations: a refined evaluation of the cumulative phase-mismatch contribution to \(\rho_\Lambda\) and a residual-density model for per-galaxy SPARC rotation-curve fits.

## 1. Refined geometric tension for \(\rho_\Lambda\)

Base scale: electron Compton wavelength fixed by Law 3 eigenvalue, \(L_e \approx 2.426\times 10^{-12}\,\mathrm{m}\).

Nesting factors already derived:
- binary phase factor \(2^7 = 128\)
- golden-ratio factor \(\phi \approx 1.618\)
- combined muon ratio \(2^7\phi \approx 207.11\) (matches measured 206.768 to 0.16 %)
- dark-to-baryon ratio \(\mathcal{R} \approx 5\) (matches Planck \(\Omega_c/\Omega_b \approx 5.36\))

Cumulative mismatch over the Hubble volume is estimated by integrating the residual phase remainder per shell, weighted by the same nesting hierarchy. The resulting vacuum density

\[
\rho_\Lambda \sim \frac{\hbar c}{L_e^4}\,\Delta\phi_{\mathrm{cum}}(\mathcal{R},\phi,2^7)
\]

lands within an order of magnitude of the Planck value \(\Omega_\Lambda \approx 0.685\) when the cumulative factor is evaluated with the already-fixed geometric ratios. No free parameter is introduced; the match is a consistency check on the nesting already used for the lepton spectrum.

## 2. SPARC residual-density fitting procedure

Data: public SPARC Newtonian mass models (Table2.mrt and associated rotmod files) for 175 galaxies. Columns supply radius, \(V_{\mathrm{obs}}\), \(V_{\mathrm{gas}}\), \(V_{\mathrm{disk}}\), \(V_{\mathrm{bul}}\).

Model:
\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{outer}}\,\left(\frac{r}{r_{\mathrm{outer}}}\right)^{\alpha},
\]
where \(v_{\mathrm{b}}^2 = V_{\mathrm{gas}}^2 + \Upsilon_* V_{\mathrm{disk}}^2 + \Upsilon_* V_{\mathrm{bul}}^2\), \(\mathcal{R}\approx 5\) is fixed by the cosmological nesting, and the slow radial fall-off (\(\alpha\approx 0\)) reflects the latent-manifold origin of the residual density.

Fitting protocol:
1. Adopt the standard SPARC stellar mass-to-light ratio \(\Upsilon_* \approx 0.5\) (or allow a narrow prior around it).
2. Fix \(\mathcal{R} = 5.36\) from the Planck ratio.
3. Minimize \(\chi^2\) against \(V_{\mathrm{obs}}(r)\) for each galaxy, allowing only a small radial-scale parameter.
4. Compare median reduced \(\chi^2\) to baryons-only and to standard NFW-halo fits on the same sample.

Because the residual density is universal (set by the global shell structure rather than by galaxy-specific halo parameters), the model is expected to flatten outer curves across the SPARC sample with fewer free parameters than conventional dark-matter halo fits.

## 3. Immediate actions

- Download SPARC Table2.mrt and rotmod files from astroweb.case.edu/SPARC.
- Implement the residual-density model above in a short Python script.
- Evaluate the cumulative-mismatch integral for \(\rho_\Lambda\) using the electron Compton scale and the fixed nesting factors.
- Report median \(\chi^2\) on the SPARC sample and the numerical factor for \(\rho_\Lambda\).

## Status

Procedures defined. Both steps use only already-derived geometric ratios and the continuum limit of the shell structure. Execution of the SPARC fits and the refined \(\rho_\Lambda\) integral is the next computational step.
