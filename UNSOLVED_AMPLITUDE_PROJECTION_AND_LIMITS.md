# Unsolved Problems: What Can Be Advanced Now

Date: 2027-01-02

The prior note listed: full amplitude closure; parameter-free exact prediction; cosmology-wide readiness; CMB/GW extension; finished-theory status. This document attacks the **solvable subset** and states hard limits on the rest.

---

## 1. Full amplitude closure — projection factor

### 1.1 Gap

Previous band used

\[
\frac{M_{\rm res}}{M_b} \sim \mathcal{R}\, W_L(1-C_*)
\]

assuming **comparable effective volumes**. Real apertures are projected cylinders; residual and baryons need not share the same 3D support.

### 1.2 Projection factor

Define

\[
\Pi \equiv \frac{\displaystyle\int_{\rm aperture}\rho_{\rm res}\,dV_{\rm los}}{\displaystyle\langle\rho_{\rm res}/\rho_b\rangle\,\displaystyle\int_{\rm aperture}\rho_b\,dV_{\rm los}}\,.
\]

Then

\[
\frac{M_{\rm res}}{M_b} = \mathcal{R}\, W_L(1-C_*)\,\Pi\,.
\]

| Case | \(\Pi\) |
|------|--------|
| Residual tracks baryons (same support) | \(\approx 1\) |
| Residual more extended than gas | \(>1\) |
| Residual more concentrated (e.g. galaxy-centered) | depends on aperture |

**Morphology already prefers residual peaked on galaxies**, so for large apertures that include both gas and galaxies, residual volume can exceed the gas volume → \(\Pi\gtrsim 1\) is natural, not a dial.

### 1.3 Tightened amplitude expression

With closed kinetics (\(1-C_*\approx 0.618\), \(f\approx 0.618\)), \(L=2\text{--}3\) (\(W_L\approx 0.85\text{--}0.94\)), \(\mathcal{R}\approx 5.36\):

\[
\mathcal{R}\, W_L(1-C_*) \approx 2.7\text{--}3.2\,.
\]

With \(\Pi \sim 1\text{--}2\) (residual galaxy-centered vs more compact gas):

\[
\frac{M_{\rm lens}}{M_b} \sim 1 + (2.7\text{--}3.2)\Pi \sim 3.7\text{--}7.4\,.
\]

This **covers** typical Bullet aperture ratios (several) and approaches MACS J0025 (\(\sim 10\)) at the high-
\(\Pi\) end without retuning \(\mathcal{R}\) or \(C_*\).

**Status:** Amplitude band is wider but **motivated** by morphology (galaxy-centered residual). Still not a precision aperture prediction.

---

## 2. Structural \(L\) (nested depth)

### 2.1 Not a free dial

\(L\) counts incomplete residual shells / eigenvalue layers that still contribute before lock. Option A requires \(L\) from **structure**, not mass fitting.

### 2.2 Working structural choice

| Choice | Rationale |
|--------|-----------|
| \(L=2\) | Minimal dual: active residual layer + one nested incomplete layer |
| \(L=3\) | Active + two nested (matches “few shells” language already in the residual dictionary) |

**Adopted for predictions:** report both \(L=2\) and \(L=3\); do not optimize \(L\) per cluster. Both keep \(W_L\) high and the amplitude band overlapping observed factors of several.

Larger \(L\) only saturates \(W_L\to 1\); it does not invent a new free amplitude parameter if \(L\) is fixed globally.

---

## 3. Parameter-free exact prediction — what is still missing

To claim **exact** \(M(<R)\) without remaining structural freedom requires **all** of:

1. \(\mathcal{R}\) independently fixed (non-cluster) — **done** at \(\approx 5.36\).  
2. \((C_*,f)\) from kinetics — **done** (golden-ratio baseline under stated assumptions).  
3. Global \(L\) — **chosen** (2 or 3), not fitted.  
4. **\(\Pi(R)\)** from a specified residual spatial template (e.g. galaxy-centered residual density with measured galaxy distribution) — **not yet computed on real maps**.  
5. Matched published baryon + lensing apertures on the same systems — **partial** (literature ranges, not a single uniform pipeline).

Until (4) and (5) are done, the theory is **order-of-magnitude predictive**, not exact-aperture predictive. That is progress past free dials; it is not finished amplitude closure.

---

## 4. Cosmology-wide readiness and CMB / GW — hard limits

| Extension | Why not ready |
|-----------|----------------|
| **CMB** | Residual memory at cluster scales does not automatically imply a residual contribution to the acoustic peaks, ISW, or lensing of the CMB. Need a relativistic, homogeneous-limit residual stress and its effect on expansion / perturbation equations. Not derived. |
| **GW** | Restricted Horndeski shell (\(c_T=c\)) was already required for GW170817 consistency. That constrains the continuum limit but does **not** predict residual-driven waveform modifications or stochastic backgrounds. No residual GW observable is calculated. |
| **Cosmology-wide** | Friedmann / residual-density sketches exist in the broader program; they are not locked to the same \(\tau_0\), \(\mathcal{R}\), and kinetic closures validated on mergers. |
| **Finished theory** | Morphology viable; amplitude order-of-magnitude; continuum covariant completion and multi-probe consistency incomplete. |

**Rule:** do not claim CMB/GW readiness from cluster kinetic closure alone.

---

## 5. Simultaneous status of the five unsolved items

| Item | Status after this step |
|------|------------------------|
| Full amplitude closure | **Advanced** — projection factor \(\Pi\) introduced; band \(\sim 3.7\text{--}7.4\) covers Bullet and approaches MACS without new dials. Precision still open. |
| Parameter-free exact prediction | **Not achieved** — needs map-level \(\Pi(R)\) and uniform aperture tables. |
| Cosmology-wide readiness | **Not achieved** — explicit block listed. |
| CMB / GW extension | **Not achieved** — explicit block listed; do not claim. |
| Finished-theory status | **Rejected** as a claim. |

---

## 6. What to do next (still Option A)

1. Specify a residual spatial template (galaxy-centered residual density proportional to stellar/galaxy map).  
2. Compute \(\Pi(R)\) on published Bullet / MACS geometry (even semi-analytic).  
3. Hold \(L\in\{2,3\}\) globally.  
4. Only then quote aperture ratios as predictions.  
5. Keep CMB/GW off the table until a residual continuum limit is written and constrained.

---

## Bottom line

The solvable pieces moved: projection factor \(\Pi\) widens the amplitude band in a morphology-motivated way; \(L\) is structural; exact prediction and cosmology/CMB/GW remain correctly blocked. The theory is more constrained and more honest — not finished.
