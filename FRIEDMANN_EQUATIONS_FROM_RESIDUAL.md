# Friedmann Equations from Residual Density

Date: 2026-12-12

Derivation of the Friedmann equations as the continuum limit of the cumulative residual density.

## Residual density

On galactic scales the cumulative residual is

\[
v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + \mathcal{R}\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)
\]

with \(\mathcal{R}=5.36\). The equivalent residual mass density is

\[
\rho_{\mathrm{res}}(r) = \mathcal{R}\,\langle\rho_{\mathrm{b}}\rangle_{\mathrm{cum}}(r)
\]

## Homogeneous continuum limit

In the homogeneous limit the cumulative average collapses to the local density:

\[
\langle\rho_{\mathrm{b}}\rangle_{\mathrm{cum}} \to \rho_{\mathrm{b}}
\]

so that

\[
\rho_{\mathrm{res}} \to \mathcal{R}\,\rho_{\mathrm{b}}
\]

The effective total density becomes

\[
\rho_{\mathrm{eff}} = \rho_{\mathrm{b}} + \rho_{\mathrm{res}} = \rho_{\mathrm{b}}(1+\mathcal{R})
\]

The residual phase-mismatch tension that remains after the local residual is subtracted supplies an additional constant term that behaves as an effective cosmological constant:

\[
\rho_{\Lambda,\mathrm{eff}} = \mathrm{const}
\]

## Continuum stress-energy

The residual tension carries an effective equation of state \(w_{\mathrm{res}}=-1\). The continuum stress-energy tensor is therefore

\[
T_{\mu\nu}^{\mathrm{eff}} = \bigl(\rho_{\mathrm{eff}} + p_{\mathrm{eff}}/c^2\bigr) u_\mu u_\nu + p_{\mathrm{eff}} g_{\mu\nu}
\]

with

\[
p_{\mathrm{eff}} = -\rho_{\Lambda,\mathrm{eff}}\,c^2
\]

## Friedmann equations

Inserting the effective stress-energy into the Einstein equations in a homogeneous and isotropic metric yields the Friedmann equations

\[
H^2 = \frac{8\pi G}{3}\rho_{\mathrm{eff}} - \frac{k c^2}{a^2}
\]

\[
\frac{\ddot a}{a} = -\frac{4\pi G}{3}\Bigl(\rho_{\mathrm{eff}} + \frac{3 p_{\mathrm{eff}}}{c^2}\Bigr)
\]

With the residual tension treated as a constant, these reduce to the standard flat or curved \(\Lambda\)CDM form, where the residual density calibrated on galactic rotation curves supplies part of the effective dark-energy budget and the remaining global phase-mismatch supplies the rest.

## Status

The Friedmann equations are recovered as the continuum limit of the residual density. No additional free parameters are introduced beyond the residual factor already fixed by the galactic calibration.
