# Energy Transfer Equation and Spectral Dispersion Tests

Date: 2026-12-24

Builds on `FREQUENCY_COUPLING_RESIDUAL_OPERATOR.md`. Theory track.

---

## Part I — Energy transfer equation

### 1. Energy densities

**Residual potential energy density** (continuum stress of mismatch):

\[
U_{\mathrm{res}}(r,t) := \rho_{\mathrm{res}}(r,t)\,c^2
  = \mathcal{R}\,c^2\int d\omega\, S(\omega)\,
    \langle\rho_b\,w_\omega(\Delta\phi_\omega)\rangle_{\mathrm{cum}}.
\]

**Modal ordered energy density** (classical wave form; quantum optional):

\[
K_\omega(r,t) := \frac{1}{2}\,\varepsilon_0\,\omega^2 |a(\omega,r,t)|^2
\quad\text{(or }\hbar\omega |a|^2\text{ in number-normalized units)}.
\]

Total ordered spectral energy:

\[
K(r,t) = \int_0^{\infty} d\omega\, K_\omega(r,t).
\]

### 2. Continuity structure (Laws 1, 4)

Fixed volume and flux continuity require that energy leaving residual stress either (a) enters ordered modal energy or (b) leaves through a flux current on the cone, with no untracked creation:

\[
\partial_t\bigl(U_{\mathrm{res}} + K\bigr) + \nabla\cdot\mathbf{J}_{\mathrm{tot}} = 0.
\]

Split the current into residual flux and modal Poynting-like flux:

\[
\mathbf{J}_{\mathrm{tot}} = \mathbf{J}_{\mathrm{res}} + \mathbf{J}_{K}.
\]

### 3. Local transfer equation

Define the **transfer rate density** \(\Gamma\) as the power density moved from residual stress into ordered modes:

\[
\boxed{
\begin{aligned}
\partial_t U_{\mathrm{res}} + \nabla\cdot\mathbf{J}_{\mathrm{res}}
  &= -\Gamma,\\
\partial_t K + \nabla\cdot\mathbf{J}_{K}
  &= +\Gamma.
\end{aligned}}
\]

Modal resolution (each frequency channel):

\[
\partial_t K_\omega + \nabla\cdot\mathbf{J}_{K,\omega} = \Gamma_\omega,
\qquad
\Gamma = \int d\omega\,\Gamma_\omega.
\]

### 4. Constitutive form of \(\Gamma\) from mismatch healing

Healing means \(n_{\mathrm{res}}\to 1\) and \(\Delta\phi_\omega\to 0\). The natural rate is proportional to how fast mismatch is erased and to the residual energy still stored:

\[
\Gamma_\omega = \lambda_\omega\, U_{\mathrm{res}}^{(\omega)}\,\Theta\!-\mathrm{heal},
\]

where

- \(U_{\mathrm{res}}^{(\omega)}\) is the modal share of residual energy,
- \(\lambda_\omega > 0\) is a healing rate (\(\mathrm{s}^{-1}\)) set by the active-phase clock (Law 2): larger in active intervals, near zero in pause,
- \(\Theta\!-\mathrm{heal}\) is a switch that is 1 only when the system is in an active healing attempt (phase driven toward coherence), 0 in pure pause or pure elongation-loading.

**Loading (inverse transfer)** during residual growth:

\[
\Gamma_\omega^{\mathrm{(load)}} = -\mu_\omega\, K_\omega\,\Theta\!-\mathrm{load},
\]

so ordered mode energy can be partially converted into residual stress under elongation. Net:

\[
\Gamma_\omega = \lambda_\omega U_{\mathrm{res}}^{(\omega)}\,\Theta_{\mathrm{heal}}
             - \mu_\omega K_\omega\,\Theta_{\mathrm{load}}.
\]

### 5. Frequency recovery as energy consequence

From the residual operator, \(\omega_{\mathrm{obs}}/\omega_{\mathrm{coh}} = f(\Delta\phi_\omega)\). During healing (\(\Gamma_\omega > 0\), \(\Delta\phi_\omega\downarrow\)):

\[
\frac{d}{dt}\omega_{\mathrm{obs}}
  = f'(\Delta\phi_\omega)\,\partial_t\Delta\phi_\omega
  \ge 0
\]

under the sign convention that residual depresses frequency. Simultaneously \(K_\omega\) grows if the upshift feeds the coherent-frequency budget:

\[
\partial_t K_\omega \supset
  \frac{\partial K_\omega}{\partial\omega}\,\partial_t\omega_{\mathrm{obs}}.
\]

**PE = KE matching (operational):** healing is complete when

\[
\int dV\, U_{\mathrm{res}} \to 0
\quad\text{and}\quad
\omega_{\mathrm{obs}} \to \omega_{\mathrm{coh}}
\quad\text{and}\quad
\int dV\, K \text{ has absorbed the transferred budget}.
\]

### 6. Conservation identities

- **Global:** \(\frac{d}{dt}\int(U_{\mathrm{res}}+K)\,dV = -\oint\mathbf{J}_{\mathrm{tot}}\cdot d\mathbf{A}\).
- **Pause:** \(\lambda_\omega\approx 0\) \(\Rightarrow\) \(\Gamma_\omega\approx 0\) (except leakage flux); residual and frequency offset freeze.
- **Lightlike bound:** energy flux satisfies \(|\mathbf{J}_K| \le c\, K\); no superluminal signaling.

### 7. Fail conditions for the energy layer

| Failure | Meaning |
|---------|--------|
| \(\Gamma\) required to be negative while \(\Delta\phi\) decreases | Sign inconsistency |
| Net \(\int(U+K)\) grows without boundary flux | Violates Law 1/4 bookkeeping |
| \(\omega_{\mathrm{obs}}\) upshifts while \(U_{\mathrm{res}}\) increases | Contradicts H1 coupling |
| \(v_{\mathrm{sig}} > c\) | Forbidden |

---

## Part II — Spectral dispersion tests

Goal: distinguish **residual-mismatch coupling** from ordinary plasma dispersion, vacuum dispersion, Doppler, and standard GR redshift.

### A. Predicted residual-spectral signature

From Channel F1:

\[
\Delta\phi_\omega \propto \omega \int(n_{\mathrm{res}}-1)\,ds
\quad\Rightarrow\quad
\frac{\delta\omega}{\omega} \approx -\alpha\,\Delta\phi_\omega
  \propto -\omega \int(n_{\mathrm{res}}-1)\,ds
\]

in the linear shift model. So the **fractional** shift scales with frequency if \(\alpha\) is frequency-independent; the **absolute** shift \(\delta\omega\propto\omega^2\) in that case. (If \(\alpha\propto 1/\omega\), fractional shift becomes frequency-independent — a different constitutive choice; the default derived from F1 is fractional \(\propto\omega\).)

**Default prediction (F1 + linear f):**

\[
\frac{\delta\omega}{\omega} \propto -\omega\,\mathcal{I}_{\mathrm{res}},
\qquad
\mathcal{I}_{\mathrm{res}} = \int(n_{\mathrm{res}}-1)\,ds.
\]

### B. Rival templates

| Mechanism | Typical \(\delta\omega/\omega\) pattern |
|-----------|--------------------------------------|
| **Cold plasma** | \(\propto -\omega^{-2}\) (group delay); phase index \(n\approx 1 - \omega_p^2/(2\omega^2)\) |
| **GR gravitational redshift** | Frequency-independent fractional shift for a given potential difference (static) |
| **Doppler / bulk motion** | Frequency-independent fractional shift (to first order) |
| **Interstellar dispersion measure** | Same as plasma: delay \(\propto\omega^{-2}\) |
| **Residual mismatch (this theory, default)** | Fractional shift \(\propto -\omega\) (or absolute \(\propto\omega^2\)) tied to \(\mathcal{I}_{\mathrm{res}}\) |

### C. Differentiating test suite

**Test T1 — Multi-frequency same path**  
Observe \(\ge 3\) frequencies from the same source through the same residual region.  
Fit \(\delta\omega/\omega = A\,\omega^{p}\).  
- Plasma: \(p\approx -2\) (delay) / characteristic plasma index.  
- GR/Doppler: \(p\approx 0\).  
- Residual default: \(p\approx +1\).  
**Decision:** measure \(p\); residual wins only if \(p\) matches the constitutive choice and rivals fail.

**Test T2 — Active / pause modulation**  
If residual healing is intermittent (Law 2 clock), residual-induced shifts should **modulate** on the active/pause timescale, while plasma DM and static GR redshift do not.  
**Decision:** search for periodic or gated spectral-offset evolution correlated with an independent residual proxy (e.g. morphological residual class, or time-variable continuum stress).

**Test T3 — Healing upshift without potential change**  
GR redshift changes when the gravitational potential along the path changes. Residual healing can in principle restore frequency while the **macroscopic** potential (baryonic + locked continuum \(\mathcal{R}\)) stays fixed if only mismatch weight \(w_\omega\) collapses.  
**Decision:** identify epochs where \(\omega_{\mathrm{obs}}\) moves toward \(\omega_{\mathrm{coh}}\) without a corresponding change in continuum mass model.

**Test T4 — Fixed \(\mathcal{R}\) vs spectral residuals**  
Broadband residual density remains \(\mathcal{R}\langle\rho_b\rangle_{\mathrm{cum}}\) while **spectral** residuals vary with \(S(\omega)\).  
**Decision:** rotation-curve / continuum residual stays fixed-\(\mathcal{R}\); spectral differential shifts still track \(\omega\)-dependent mismatch. Halo retuning should not be required.

**Test T5 — Lightlike bound**  
No frequency channel with arrival implying \(v_{\mathrm{sig}} > c\).  
**Decision:** hard veto on any interpretation that needs superluminal group or phase transport.

### D. Minimal observational sketch

1. Choose a source class with stable multi-line or broadband spectrum (e.g. masers, pulsars, AGN lines) behind or within a candidate residual environment.  
2. Measure simultaneous frequency offsets relative to a laboratory / systemic reference.  
3. Fit rival templates (plasma DM + Doppler + GR) jointly; inspect residuals for an extra term \(\propto\omega\) (default residual).  
4. If time resolution allows, test gated evolution (T2).

### E. Honesty bounds

- A null result on T1–T3 does **not** kill residual density as continuum stress; it only constrains **frequency coupling strength** \(\alpha\) and \(\lambda_\omega\).  
- Claiming residual gravity from spectral data alone, without continuum residual tests, is overreach.  
- Morphology / kinematics programs remain independent anchors.

---

## Status

| Item | State |
|------|--------|
| Energy continuity for \(U_{\mathrm{res}}+K\) | Derived |
| Transfer rate \(\Gamma_\omega\) with heal/load switches | Defined |
| PE\(\leftrightarrow\)KE matching | Operational criterion given |
| Spectral rival table | Set |
| Differentiating tests T1–T5 | Specified |
| Observational claim | None — protocol only |

**Bottom line:** Residual stress and ordered mode energy exchange through a continuity-compatible transfer rate tied to mismatch healing and loading. Spectral tests can separate this coupling from plasma, Doppler, and static GR redshift by frequency scaling, time gating, and fixed-\(\mathcal{R}\) continuum behavior — if and only if the coupling amplitude is large enough to measure.
