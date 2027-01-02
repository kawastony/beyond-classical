# Option A Follow-up: Coherence \(C\) Derivation and Residual Aperture Integral

Date: 2027-01-02

Path: Option A — amplitude quantities from the same physics as \(\tau_0\); no per-cluster dials.

---

## 1. Residual aperture integral (explained)

### What it is

Lensing mass in an aperture is the projected integral of total effective density. In residual language:

\[
M_{\rm lens}(<R) = M_b(<R) + M_{\rm res}(<R)
\]

with

\[
M_{\rm res}(<R) = \int_{|\boldsymbol{\theta}|<\theta_R} \Sigma_{\rm res}(\boldsymbol{\theta})\,dA\,,
\qquad
\Sigma_{\rm res} = \int_{-\infty}^{\infty}\rho_{\rm res}\,d\ell\,.
\]

### Residual density

\[
\rho_{\rm res}(\mathbf{x}) = \rho_0\,\bigl(1 - C(\mathbf{x})\bigr)\,.
\]

After nested leakage:

\[
M_{\rm res}(<R) = W_L\int_{\rm aperture}\rho_0\,(1-C)\,dV_{\rm los}\,,
\qquad W_L = 1-(1-f)^L\,.
\]

### What each piece does

| Symbol | Role |
|--------|------|
| \(M_b\) | Observed baryons (stars + gas) in the same aperture |
| \(C\) | Phase coherence (1 = perfect lock, residual vanishes) |
| \(\rho_0\) | Characteristic residual density scale |
| \(W_L\) | Fraction of nested residual layers that contribute |
| \(f,L\) | Duty cycle and nest depth |

**Morphology** comes from *where* \((1-C)\) is large (lag vs gas).  
**Amplitude** comes from *how large* the integral of \((1-C)\) is.

Option A requires \(C\), \(f\), \(L\), \(\rho_0\) to be fixed by residual dynamics, not by matching \(M_{\rm lens}\).

---

## 2. Coherence \(C\) — derivation from the phase equation

### 2.1 Dynamical equations (minimal set already in use)

\[
\dot{\phi} = \omega_0 + \kappa\, C_{\rm env} - \gamma\,\rho_{\rm res}
\]

\[
\dot{C} = -\frac{C}{\tau_C} + f\, g(C_{\rm env}, S) - \eta\,\rho_{\rm res}\, C
\]

with

\[
\rho_{\rm res} = \rho_0\,(1-C)\,.
\]

Substitute:

\[
\dot{C} = -\frac{C}{\tau_C} + f\, g - \eta\,\rho_0\,(1-C)\, C\,.
\]

### 2.2 Steady state (\(\dot{C}=0\))

\[
0 = -\frac{C_*}{\tau_C} + f\, g - \eta\rho_0\, C_* + \eta\rho_0\, C_*^2\,.
\]

Rearrange as a quadratic in \(C_*\):

\[
\eta\rho_0\, C_*^2 - \Bigl(\frac{1}{\tau_C} + \eta\rho_0\Bigr) C_* + f\, g = 0\,.
\]

Physical root in \([0,1]\):

\[
C_* = \frac{1}{2}\left[
1 + \frac{1}{\eta\rho_0\tau_C}
\;-\;
\sqrt{\left(1 + \frac{1}{\eta\rho_0\tau_C}\right)^2 - \frac{4 f g}{\eta\rho_0}}
\right]
\]

(taking the branch continuous with \(C_*\to 0\) when drive \(f g\to 0\)).

### 2.3 Residual floor from steady coherence

\[
\langle 1-C\rangle_* = 1 - C_*\,.
\]

This is the **coherence floor** that enters the aperture integral. It is determined by:

| Parameter | Meaning |
|-----------|---------|
| \(\tau_C\) | Coherence relaxation time |
| \(\eta\rho_0\) | Residual self-suppression of coherence |
| \(f g\) | Gated environmental / mission drive |

### 2.4 Link to \(\tau_0\) (Option A requirement)

Gate already uses:

\[
\tau(x) = \frac{\tau_0}{1+x^p}\,,\qquad x\propto (1-C)\,.
\]

Candidate identifications (to be fixed, not fitted):

- \(\tau_C\) proportional to \(\tau_0\) (same residual clock family), or  
- \(\tau_C = \tau(\langle x\rangle)\) evaluated at steady residual,  
- \(f\) from the fraction of time the phase equation spends in lock vs drag (function of \(\kappa,\gamma,\rho_0\)).

If \(\tau_C\propto\tau_0\) and \(f\) is fixed by the same dimensionless ratios that appear in residual kinetics, then \(C_*\) (and thus the amplitude floor) is **no longer free** — it is predicted once \(\tau_0\) and the dimensionless groups \((\eta\rho_0\tau_0,\, \kappa/\gamma,\ldots)\) are set.

**Status:** Steady-state formula written. Full reduction of all dimensionless groups to \(\tau_0\) (or one universal residual scale) is the remaining Option A derivation step — not yet closed.

---

## 3. Duty cycle \(f\) (sketch toward Option A)

In the phase equation, residual drag wins when \(\gamma\rho_{\rm res} \gtrsim \kappa C_{\rm env}\). A simple duty-cycle estimate:

\[
f \sim \frac{\kappa C_{\rm env}}{\kappa C_{\rm env} + \gamma\rho_0(1-C_*)}
\]

(or a time average of the indicator that lock term exceeds drag). Then \(f\) depends on the same \((C_*,\rho_0)\) already in the steady-state problem — again no independent cluster dial if those are universal.

\(L\) (nest depth) remains the most structural unknown: it should come from counting incomplete shell / eigenvalue layers in the cone construction, not from mass fitting.

---

## 4. What is and is not claimed

| Item | Status |
|------|--------|
| Aperture integral form | Written |
| Steady-state \(C_*\) from phase equation | Written (quadratic) |
| \(\langle 1-C\rangle\) as residual floor | Identified |
| Full Option A closure (all groups fixed by \(\tau_0\) alone) | **Not yet** |
| Per-cluster amplitude fits | **Forbidden** |

---

## 5. Next derivation step under Option A

1. Set \(\tau_C = \alpha_\tau\,\tau_0\) with \(\alpha_\tau\) a pure number from residual kinetics (to be fixed once).  
2. Express \(\eta\rho_0\tau_0\) as a dimensionless residual coupling fixed by the same kinetics.  
3. Close \(f\) via the lock/drag ratio.  
4. Only then insert \(C_*\) and \(W_L\) into the aperture integral and compare to published Bullet \(M(<R)\) as a **prediction**.

---

## Bottom line

The residual aperture integral is the projection of \(\rho_0(1-C)\) with nested leakage. Coherence \(C\) has an explicit steady-state solution from the phase equation; that solution is the natural Option A route to a non-adjustable residual floor. Full reduction to \(\tau_0\) is the remaining derivation work — not a fit.
