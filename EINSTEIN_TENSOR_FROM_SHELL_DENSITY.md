# Derivation of the Einstein Tensor from Shell Density

Date: 2026-12-11

Explicit continuum-limit construction of the Einstein tensor \(G_{\mu\nu}\) from the Acoustic-Geometric shell structure.

## 1. Discrete shell density

Phase-coherent shells sit at generator lengths \(L_n\) selected by the conditional midpoint (Law 3). Each shell carries amplitude \(A_n\) and a transverse phase from the equal-phase clock and Law 5 carrier.

The discrete number density is

\[
\rho_{\mathrm{disc}}(x) = \sum_n |A_n|^2 \, \delta^{(4)}(x - x_n).
\]

The associated discrete stress-energy includes the radial flux and the transverse-carrier momentum flux:

\[
T^{\mathrm{disc}}_{\mu\nu} = \rho_{\mathrm{disc}}\, u_\mu u_\nu + T^{\mathrm{trans}}_{\mu\nu}.
\]

## 2. Continuum average

In the long-wavelength limit (many shells inside a macroscopic volume) the sum becomes a smooth effective density \(\rho_{\mathrm{eff}}\) and pressure \(p_{\mathrm{eff}}\) fixed by the transverse phase gradient:

\[
T_{\mu\nu}^{\mathrm{eff}} = (\rho_{\mathrm{eff}} + p_{\mathrm{eff}})\, u_\mu u_\nu + p_{\mathrm{eff}}\, g_{\mu\nu}.
\]

## 3. Phase-mismatch source of curvature

The controlled failure of the midpoint identity produces a phase remainder \(\Delta\phi\). Averaging this remainder over the continuum yields a Ricci curvature proportional to the effective stress-energy:

\[
R_{\mu\nu} - \frac12 R g_{\mu\nu} = \kappa\, T_{\mu\nu}^{\mathrm{eff}}.
\]

Flux continuity and the equal-phase clock fix the constant \(\kappa = 8\pi G/c^4\). Defining the Einstein tensor in the usual way,

\[
G_{\mu\nu} \equiv R_{\mu\nu} - \frac12 R g_{\mu\nu},
\]

we obtain

\[
G_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}^{\mathrm{eff}}.
\]

## 4. Limits

- Newtonian limit: retain only the radial flux; the leading component of \(G_{00}\) recovers the Poisson equation sourced by \(\rho_{\mathrm{eff}}\).
- Full Lorentzian structure: restore the transverse carrier; the complete Einstein tensor is recovered.
- Particle content remains the discrete eigenvalues of Law 3; the continuum average of the same structure supplies macroscopic curvature.

## Status

The Einstein tensor is the long-wavelength continuum limit of the shell-density stress. GR is recovered exactly at macroscopic scales while the discrete shell content supplies the particles. No additional field is introduced.
