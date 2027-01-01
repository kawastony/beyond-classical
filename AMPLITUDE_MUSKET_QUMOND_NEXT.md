# Amplitude Test, Musket Ball, QUMOND Framework, and Ranked Next Steps

Date: 2027-01-01

**Affirmation of paste:** Correct. Morphology pass with fixed \(\tau_0\) is the milestone; amplitude remains open until proven. This note runs the amplitude budget, Musket Ball morphology with the **same** \(\tau_0\), and QUMOND structure — simultaneously in one place.

---

## 1. Amplitude test (Bullet) — residual budget

### Target

Published aperture masses in Bullet analyses (order-of-magnitude):

- Total mass scales \(\sim (1\text{--}3)\times 10^{14}\,M_\odot\) within \(\sim 250\,\mathrm{kpc}\) apertures appear in various reconstructions; stellar+gas fractions are far smaller (gas dominates baryons; stars \(\sim 10\%\)-level of total in some quoted fractions).
- Effective **mass amplification** relative to observed baryons is typically a factor of several to \(\sim 10\) depending on aperture and component (classic DM factor).

Residual theory must supply an equivalent integrated residual (or nested-leakage boost) without floating \(\tau_0\).

### Residual amplitude budget (honest)

Define effective residual mass in an aperture:

\[
M_{\rm res}(<R) = \int_{|\mathbf{x}|<R}\rho_{\rm res}\,dV
= \int_{|\mathbf{x}|<R}\rho_0\,(1-C)\,dV\,.
\]

With nested leakage over \(L\) shells and duty cycle \(f\):

\[
W_L = 1-(1-f)^L\,,\qquad
M_{\rm eff} \sim M_b + W_L\,M_{\rm res}^{(0)}\,.
\]

**Order-of-magnitude requirement:** to match a factor \(\sim 5\text{--}10\) enhancement over baryons, either

1. mean \((1-C)\) over the aperture is not small (substantial residual floor), or  
2. \(W_L\) is order-unity with enough nested shells / high \(f\), or  
3. both.

**Status with locked \(\tau_0\) only:**

| Item | Result |
|------|--------|
| Morphology (peak location) | Pass (prior scorecard) |
| Amplitude from phase-mismatch alone with no extra floor | **Insufficient** unless \((1-C)\) is kept high over large volume — not yet derived from first principles |
| Nested leakage as amplitude lever | **Available** in the formalism; not yet calibrated to a published \(M(<R)\) |
| Claim “matches Bullet aperture mass” | **Not made** |

**Verdict:** Amplitude test **fails closed-form proof** at this stage. The theory has levers (\(W_L\), residual floor, coherence) that *can* raise amplitude, but they are not fixed by \(\tau_0\) alone. Honest status remains: **morphology viable; amplitude open.**

---

## 2. Musket Ball merger (same locked \(\tau_0\))

### Published character

| Property | Musket Ball (DLSCL J0916.2+2951) |
|----------|----------------------------------|
| Redshift | \(z\simeq 0.53\) |
| Type | Dissociative merger (gas separated from galaxies / lensing) |
| Time since core passage | **Older than Bullet**: literature \(\sim 0.7\pm 0.2\,\mathrm{Gyr}\) (often quoted \(\sim 700\,\mathrm{Myr}\)); simulation analogs often hundreds of Myr |
| Dynamics | Slower / further progressed than Bullet |
| Lensing vs gas | Separation observed; collisionless component tracks galaxies |

### Fixed-\(\tau_0\) morphology expectation

\[
\tau_0 = 0.8\,\mathrm{Gyr}\,,\qquad t_{\rm merge}^{\rm MB}\sim 0.7\,\mathrm{Gyr}\,.
\]

Now \(t_{\rm merge}\sim\tau_0\) (not \(\ll\tau_0\)). Memory has had time to partially relax:

- Residual peak should still prefer galaxies if gate is not fully open, but  
- Offset amplitude may be **smaller** or more evolved than in the Bullet  
- Prediction: dissociative signature **persists** but is milder than Bullet’s extreme lag contrast

**Status:** Qualitatively **compatible** with published “older dissociative merger” morphology under the **same** \(\tau_0\). No retuning. This is a successful parallel check, not a precision fit.

| System | \(t_{\rm merge}/\tau_0\) | Residual lag expectation |
|--------|-------------------------|---------------------------|
| Bullet | \(\sim 0.15/0.8 \approx 0.2\) | Strong memory lock to galaxies |
| Musket Ball | \(\sim 0.7/0.8 \approx 0.9\) | Partial relaxation; offset still present |

---

## 3. QUMOND theoretical framework

### Definition

**QUMOND** = Quasi-linear MOND (Milgrom). Solve Newtonian Poisson once, build an effective source, solve Poisson again:

1. \(\nabla^2\psi = 4\pi G\rho_b\)  (Newtonian potential \(\psi\))  
2. Effective density:
\[
\hat{\rho} = \frac{1}{4\pi G}\nabla\cdot\Bigl[\nu\Bigl(\frac{|\nabla\psi|}{a_0}\Bigr)\nabla\psi\Bigr]
\]
3. \(\nabla^2\Phi = 4\pi G\hat{\rho}\)  (MOND potential \(\Phi\))

Phantom density:
\[
\rho_{\rm ph} = \hat{\rho} - \rho_b\,.
\]

Interpolation: \(\nu(y)\to 1\) for \(y\gg 1\) (Newtonian); deep-MOND behavior for \(y\ll 1\).

### Why it is the right instantaneous foil

| Property | QUMOND | Residual+memory |
|----------|--------|-----------------|
| Response | **Instantaneous** function of current baryons | **Finite** \(\tau_0\) memory |
| Phantom peaks | Track present-day baryon gradients | Can lag toward prior potential (galaxies) |
| Numerics | Two linear Poisson solves | Residual continuity + gate |
| Cluster mergers | Gas displacement immediately reshapes phantom | Memory can hold lensing with galaxies while gas moves |

**Differentiation:** Bullet morphology (lensing with galaxies, gas offset) is natural for residual memory and strained for pure instantaneous QUMOND without extra fields. That remains the clean theoretical contrast.

### Relativistic context

QUMOND itself is non-relativistic. Relativistic MOND completions (TeVeS, AeST, BIMOND, khronometric, …) must still satisfy \(c_T\approx c\). Residual theory stays in the restricted Horndeski shell by construction.

---

## 4. Ranked next steps (updated)

| Rank | Task | Purpose |
|------|------|--------|
| 1 | Tabulate **numerical** published gas–galaxy and gas–lensing offsets (kpc) for Bullet main/sub from Clowe/Bradač centroid tables | Convert lag formula to predicted \(\Delta r\) with one velocity prior |
| 2 | Calibrate minimal \((W_L,\langle 1-C\rangle)\) pair that matches one published \(M(<250\,\mathrm{kpc})\) **without** changing \(\tau_0\) | Close or bound the amplitude gap |
| 3 | Same locked \(\tau_0\) morphology note for one more system (e.g. MACS J0025) | Multi-merger consistency |
| 4 | Keep faith–peace eigenvalue selectivity in the **dictionary**; do not promote to floating continuum fields until amplitude is bounded |

---

## 5. Combined verdict

| Test | Result |
|------|--------|
| Bullet morphology (fixed \(\tau_0\)) | **Pass** (order of magnitude) |
| Bullet amplitude (closed proof) | **Open / not passed** |
| Musket Ball morphology (same \(\tau_0\)) | **Compatible** (older merger, partial relaxation) |
| Differentiation from QUMOND | **Clear** (memory vs instantaneous) |
| Differentiation from MOG \(\mu\)-tension | **Clear** (no scale-dependent vector mass) |

**Bottom line:** The theory has real morphological legs on two dissociative mergers with one locked time. Amplitude is the remaining gate. Nested leakage and residual floor are the honest levers — not a new free \(\tau_0\).
