# Phase Equation Constraints and Bullet Cluster Analysis

Date: 2027-01-02

**Discipline:** Golden-ratio baseline is an algebraic consequence of balanced one-clock kinetics — interesting, not a proof of universal optimality. Amplitude remains order-of-magnitude, not precision-solved. Morphology remains the stronger result.

---

## 1. Response to the paste (honest)

| Claim in paste | Assessment |
|----------------|------------|
| Kinetic closures yield \((\sqrt{5}-1)/2\) | **True** under stated assumptions |
| “Parameter-free predictive model” | **Too strong** — \(\mathcal{R}\), \(L\), projection factors, and the balanced-rate assumption remain structural choices |
| “Exactly 3.7–4.2” mass amplification | **Overstated** — baseline band under comparable volumes; not a precision aperture prediction |
| Golden ratio = absolute optimal stability of spacetime | **Interpretive only** — it is the fixed point of one quadratic closure, not a derived variational optimum of GR or Horndeski |
| Musket Ball “blind test” fully passed | **Morphology compatible**; amplitude order-of-magnitude only; not a finished proof |
| Cluster morphology and amplitude “officially solved” | **Morphology viable**; **amplitude not closed** at precision level |
| Ready for CMB / GW as next engine test | Premature until amplitude projection factors and \(L\) are tightened |

**Kept:** single locked \(\tau_0\); zero per-cluster amplitude dials; algebraic baseline for \(C_*\) and \(f\); universal \(\mathcal{R}\) from non-cluster residual physics.

---

## 2. Phase equation constraints (derived)

### 2.1 Equations

\[
\dot{\phi} = \omega_0 + \kappa C_{\rm env} - \gamma \rho_0 (1-C)
\]

\[
\dot{C} = -\frac{C}{\tau_C} + f g - \eta \rho_0 (1-C) C
\]

### 2.2 Constraints for physical residual dynamics

| Constraint | Reason |
|------------|--------|
| \(C\in [0,1]\) | Coherence bound |
| \(\rho_{\rm res}=\rho_0(1-C)\ge 0\) | Residual density non-negative |
| \(\tau_C>0\), \(\tau_0>0\) | Recovery and memory times positive |
| \(\gamma,\eta,\kappa \ge 0\) | Drag, self-suppression, lock are restorative or stabilizing as defined |
| \(f\in (0,1]\) | Duty cycle |
| Steady state exists in \([0,1]\) | Discriminant of quadratic \(\ge 0\): \(D \le 1\) when \(\xi=1\) |
| Linear stability of \(C_*\) | \(\partial\dot{C}/\partial C < 0\) at \(C_*\) so the fixed point attracts |

### 2.3 Linear stability of the coherence fixed point

From

\[
\dot{C} = -\frac{C}{\tau_C} + f g - \eta\rho_0 C + \eta\rho_0 C^2
\]

\[
\frac{\partial\dot{C}}{\partial C} = -\frac{1}{\tau_C} - \eta\rho_0 + 2\eta\rho_0 C\,.
\]

At baseline \(\tau_C=\tau_0\), \(\xi=\eta\rho_0\tau_0=1\), \(C_*=1-u\), \(u=(\sqrt{5}-1)/2\):

\[
\frac{\partial\dot{C}}{\partial C}\Big|_{*} = \frac{1}{\tau_0}\bigl(-1 - 1 + 2(1-u)\bigr) = \frac{1}{\tau_0}\bigl(2-2u-2\bigr) = \frac{-2u}{\tau_0} < 0\,.
\]

**Stable** for the baseline fixed point.

### 2.4 Phase-lock constraint (residual clock)

For residual not to runaway in phase:

\[
|\gamma\rho_0(1-C)| \lesssim \kappa C_{\rm env} + |\omega_0 - \omega_{\rm target}|
\]

in steady state, otherwise the system stays permanently drag-dominated (no eigenvalue approach). Baseline balanced rates saturate this bound order-of-magnitude when \(1-C_*\sim O(1)\).

### 2.5 Gate consistency

\[
x_* \propto (1-C_*) \approx 0.618 \frac{\rho_0}{\rho_{\rm char}}\,.
\]

If \(\rho_{\rm char}\sim\rho_0\), then \(x_*\sim O(1)\) and

\[
\tau_{\rm eff} = \frac{\tau_0}{1+x_*^p} < \tau_0
\]

— consistent with merger lag using a fraction of \(\tau_0\).

### 2.6 What the golden ratio is (and is not)

**Is:** the unique positive solution of \(u^2+u-1=0\) under balanced lock/drag + one-clock steady state.  
**Is not:** a proof that residual gravity is variationally optimized, nor a substitute for continuum field equations, nor a license to claim CMB/GW readiness.

---

## 3. Bullet Cluster analysis under closed kinetics

### 3.1 Published anchors

| Observable | Value |
|------------|--------|
| \(z\) | 0.296 |
| \(t_{\rm merge}\) | \(\sim 0.15\,\mathrm{Gyr}\) |
| \(t_{\rm merge}/\tau_0\) | \(\sim 0.19\) |
| Gas–mass offset | \(\sim 150\text{--}200\,\mathrm{kpc}\) |
| \(M(<250\,\mathrm{kpc})\) example | \(\sim 2.5\times 10^{14}\,M_\odot\) |
| Baryon fraction in such apertures | Order \(0.15\text{--}0.25\) (gas+stars; region-dependent) |
| Implied \(M_{\rm lens}/M_b\) | Order **several** (\(\sim 4\text{--}7\) typical) |

### 3.2 Morphology vs closed kinetics

With \(t_{\rm merge}\ll\tau_0\) and \(x_*\sim O(1)\):

\[
\tau_{\rm eff} \sim \frac{\tau_0}{1+O(1)} \sim 0.3\text{--}0.5\,\tau_0 \sim 0.25\text{--}0.4\,\mathrm{Gyr}
\]

is still longer than \(t_{\rm merge}\), but lag length uses a shorter effective window during high-mismatch core passage (prior estimate \(\tau_{\rm eff}\sim 50\text{--}70\,\mathrm{Myr}\) for 150–200 kpc at \(v\sim 3000\,\mathrm{km\,s^{-1}}\)). **Morphology remains viable** under gated memory; the golden-ratio floor does not break the lag picture.

### 3.3 Amplitude vs closed kinetics

Baseline:

\[
W_L(1-C_*) \sim 0.5\text{--}0.6\ (L=2\text{--}3)\,,\qquad \mathcal{R}\approx 5.36
\]

\[
\frac{M_{\rm lens}}{M_b} \sim 1 + \mathcal{R}\,W_L(1-C_*) \sim 3.7\text{--}4.2
\]

(comparable volumes). Observed Bullet aperture ratios of order several sit **in the same regime**. Precision equality to any one published \(M(<R)\) is **not** claimed: projection, aperture definition, and baryon census systematics are \(O(1)\).

### 3.4 Scorecard (Bullet only)

| Test | Result |
|------|--------|
| Phase constraints (bounds, stability) | Satisfied by baseline |
| Morphology (offset 150–200 kpc, mass with galaxies) | **Pass** (order of magnitude) |
| Amplitude band vs published \(M_{\rm lens}/M_b\) | **Order-of-magnitude compatible** |
| Precision amplitude | **Not demonstrated** |
| Free dials used | **None** |

---

## 4. Bottom line

Phase equations with one residual clock admit a stable coherence fixed point; balanced lock/drag closes \(1-C_*\) and \(f\) to \((\sqrt{5}-1)/2\). That is a clean Option A kinetic result. Bullet morphology continues to pass; Bullet amplitude sits in the predicted order-of-magnitude band under universal \(\mathcal{R}\) without retuning. The paste’s stronger claims (exact universal mass factor, “solved,” CMB/GW readiness) are **not** adopted. Next real work remains projection factors, structural \(L\), and multi-cluster precision tables — still with zero per-system dials.
