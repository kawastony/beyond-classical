# T1 Spectral Analysis and Modal Energy Coupling

Date: 2026-12-24

## Status of T1 data

There is **no dedicated multi-frequency dataset** acquired for residual-mismatch gravity. What follows is a **method pilot** using published scalings from pulsar timing, FRBs, and laboratory gravitational redshift — to show what T1 would look like and what existing data already favor.

---

## Part I — T1 analysis (method pilot)

### Protocol recall

Fit

\[
\frac{\delta\omega}{\omega} = A\,\omega^{p}
\]

across \(\ge 3\) frequencies on the same path.

| Model | Expected \(p\) |
|-------|----------------|
| Residual mismatch (default F1) | \(+1\) |
| Cold plasma / DM delay | \(-2\) (time delay \(\propto\omega^{-2}\)) |
| Static GR redshift / Doppler | \(0\) (achromatic fractional shift) |

### What public data show

#### 1. Pulsar multi-frequency timing

Standard dispersive delay:

\[
t_{\mathrm{DM}}(\nu) = K\,\mathrm{DM}\,\nu^{-2}.
\]

Published work on frequency-dependent DM (Cordes et al. 2016 and follow-ons) finds **perturbations about the \(\nu^{-2}\) law** from multipath scattering, not a replacement of it. Chromatic DM noise remains a **plasma-family** effect (path-dependent electron column), with arrival-time residuals of ns–\(\mu\)s near 1.5 GHz for typical nearby pulsars.

**T1 reading:** dominant exponent is **plasma-like** (\(p\approx -2\) in delay). No published detection of a stable extra term with \(p\approx +1\) attributable to residual-mismatch gravity.

#### 2. Fast radio bursts

FRB dispersion and scattering:
- DM delay \(\propto\nu^{-2}\)
- Scattering times \(\tau\propto\nu^{\alpha}\) with \(\alpha\approx -4\) (thin-screen) to \(\approx -4.4\) (Kolmogorov)

Example: FRB 20210415C frequency-resolved scattering consistent with \(\alpha\approx -4\).

**T1 reading:** again **plasma/scattering**, not residual \(p=+1\).

#### 3. Laboratory gravitational redshift

Atomic-clock arrays measure

\[
\frac{\delta f}{f} \approx \frac{g\Delta h}{c^2}
\]

— fractional shift **independent of clock frequency** to leading order (achromatic), matching GR. Recent mm-scale tests confirm the expected gradient (\(\sim 10^{-19}/\mathrm{cm}\) level).

**T1 reading:** **\(p\approx 0\)** for gravitational redshift — rival template, not residual default.

### Synthetic discrimination example

Suppose three simultaneous fractional offsets (illustrative numbers):

| \(\omega/\omega_\mathrm{ref}\) | Plasma-only \(\delta\omega/\omega\) | Residual-only | GR-only |
|------------------------------|----------------------------------|---------------|--------|
| 1 | \(-4.0\times 10^{-6}\) | \(-1.0\times 10^{-6}\) | \(-1.0\times 10^{-6}\) |
| 2 | \(-1.0\times 10^{-6}\) | \(-2.0\times 10^{-6}\) | \(-1.0\times 10^{-6}\) |
| 4 | \(-0.25\times 10^{-6}\) | \(-4.0\times 10^{-6}\) | \(-1.0\times 10^{-6}\) |

Log-fit of \(|\delta\omega/\omega|\) vs \(\omega\) recovers \(p\approx -2\), \(+1\), \((0)\) respectively. **Real radio data look like column 1**, not column 2.

### Conclusion on T1

| Result | Meaning |
|--------|--------|
| Existing radio chromatic delays | Dominated by **plasma \(p\sim -2\)** |
| Lab GR redshift | **\(p\approx 0\)** |
| Residual default \(p=+1\)** | **Not detected** as a dominant term in these datasets |
| Implication for the theory | Frequency-coupling amplitude \(\alpha\) is **constrained to be small** on interstellar / lab paths already well modeled by plasma + GR; T1 is not a positive detection |

This is a **constraint**, not a kill of continuum residual density (which lives in the broadband \(\mathcal{R}\) sector). It limits how strongly frequency may couple into the residual operator on those paths.

---

## Part II — Modal energy coupling (deeper)

### 1. Modal budget

\[
K_\omega = \tfrac12\varepsilon_0\omega^2 |a(\omega)|^2,
\qquad
U_{\mathrm{res}}^{(\omega)} = \rho_{\mathrm{res}}(\omega)\,c^2.
\]

Transfer (from prior note):

\[
\Gamma_\omega = \lambda_\omega U_{\mathrm{res}}^{(\omega)}\Theta_{\mathrm{heal}}
           - \mu_\omega K_\omega\Theta_{\mathrm{load}}.
\]

### 2. Coupled evolution with mismatch

Mismatch for mode \(\omega\):

\[
\partial_t\Delta\phi_\omega
  = \frac{\omega}{c}\partial_t\!\int(n_{\mathrm{res}}-1)\,ds
  - \gamma_{\mathrm{coh}}\Delta\phi_\omega\,\Theta_{\mathrm{heal}},
\]

where \(\gamma_{\mathrm{coh}}\) is the coherence-restoration rate in active phase. Energy and mismatch close through \(n_{\mathrm{res}}\):

\[
n_{\mathrm{res}}-1 = \chi\,\frac{U_{\mathrm{res}}}{U_0}
\]

with susceptibility \(\chi\) and reference energy density \(U_0\). Then healing (\(\Gamma_\omega>0\)) lowers \(U_{\mathrm{res}}\), lowers \(n_{\mathrm{res}}\), lowers \(\Delta\phi_\omega\), and raises \(\omega_{\mathrm{obs}}\) toward \(\omega_{\mathrm{coh}}\) while feeding \(K_\omega\).

### 3. Cross-modal coupling

If the residual continuum is shared, modes couple indirectly:

\[
\partial_t U_{\mathrm{res}}
  = -\int d\omega\,\Gamma_\omega - \nabla\cdot\mathbf{J}_{\mathrm{res}}.
\]

A strong healing event in a high-\(\omega\) channel can reduce shared \(U_{\mathrm{res}}\) and thereby reduce mismatch for other frequencies — **cross-modal residual depletion**. Observable hint: simultaneous multi-frequency recovery toward coherent references, not independent per line.

### 4. Equipartition vs selective recovery

- **Selective:** only modes with \(\Delta\phi_\omega\neq 0\) exchange with \(U_{\mathrm{res}}\).  
- **Equipartition limit:** if nonlinearities mix modes, energy may cascade across \(\omega\) before radiation escapes.  
Fail condition: cascade producing \(v_{\mathrm{sig}}>c\) or violating flux continuity.

### 5. Pause freeze

In pause (\(\Theta_{\mathrm{heal}}=\Theta_{\mathrm{load}}=0\)):

\[
\partial_t K_\omega + \nabla\cdot\mathbf{J}_{K,\omega} = 0,
\qquad
\partial_t\Delta\phi_\omega \approx 0
\]

(aside from residual flux leakage). Modal energy and frequency offset are **frozen** — the spectral face of Law 2 pause.

### 6. Observable hierarchy

| Level | Observable |
|-------|------------|
| Continuum | Fixed-\(\mathcal{R}\) residual density in rotation curves |
| Spectral (T1) | Exponent \(p\) in \(\delta\omega/\omega\propto\omega^{p}\) |
| Modal coupling | Cross-frequency healing coherence; pause freeze |
| Energy | Joint evolution of continuum residual proxy and line energies |

---

## Bottom line

1. **T1 pilot on public data:** existing chromatic delays are **plasma-dominated** (\(p\sim -2\)); lab gravity is **achromatic** (\(p\approx 0\)). Default residual \(p=+1\) is **not** seen as dominant → **upper bound on frequency-coupling strength**, not a detection.  
2. **Modal energy coupling:** residual and modal energies exchange through \(\Gamma_\omega\) tied to mismatch; shared residual implies possible **cross-modal** healing; pause freezes the modal budget.  
3. Continuum residual density (\(\mathcal{R}\) sector) remains logically independent of this spectral constraint.

**Next empirical path:** either (a) design a T1 search for a *subdominant* \(p=+1\) term after plasma/GR subtraction, or (b) prioritize continuum residual / kinematic tests where frequency coupling is not required.
