# Option A: Residual Kinetics, Closed \(C\) and \(f\), Bullet Aperture Prediction Attempt

Date: 2027-01-02

**Rule:** No per-cluster amplitude dials. \(\tau_0 = 0.8\,\mathrm{Gyr}\) locked.

---

## 1. Residual kinetic equations

### 1.1 Phase / coherence sector

\[
\dot{\phi} = \omega_0 + \kappa\, C_{\rm env} - \gamma\,\rho_{\rm res}
\]

\[
\dot{C} = -\frac{C}{\tau_C} + f\, g(C_{\rm env},S) - \eta\,\rho_{\rm res}\, C
\]

\[
\rho_{\rm res} = \rho_0\,(1-C)
\]

### 1.2 Residual energy continuity

\[
\partial_t U_{\rm res} + \nabla\cdot\mathbf{J}_{\rm res} = -\Gamma(U_{\rm res},\tau) + S
\]

Gate:

\[
\tau(x) = \frac{\tau_0}{1+x^p}\,,\qquad x = \frac{\rho_{\rm res}}{\rho_{\rm char}} = \frac{\rho_0}{\rho_{\rm char}}(1-C)\,.
\]

### 1.3 Natural scales (kinetics)

Identify characteristic rates with the locked memory time:

| Identification | Choice under Option A |
|----------------|----------------------|
| \(\tau_C\) | \(\tau_C = \alpha_\tau\,\tau_0\) with \(\alpha_\tau = \mathcal{O}(1)\) |
| Residual drag rate | \(\gamma\rho_0 \sim 1/\tau_0\) (drag competes with memory) |
| Lock rate | \(\kappa C_{\rm env}\sim 1/\tau_0\) when environment is coherent |
| Dissipation | \(\Gamma \sim U_{\rm res}/\tau(x)\) |

Dimensionless residual coupling:

\[
\xi \equiv \eta\rho_0\,\tau_0\,.
\]

If residual self-suppression of coherence operates on the same clock as memory, \(\xi = \mathcal{O}(1)\).

**Working Option A assignment (not a fit to Bullet mass):**

\[
\alpha_\tau = 1\,,\qquad \xi = 1\,,\qquad \tau_C = \tau_0\,.
\]

These are the simplest kinetic closures: one residual clock rules coherence recovery and residual drag.

---

## 2. Closed steady-state coherence and duty cycle

### 2.1 Steady \(C_*\)

With \(\tau_C=\tau_0\), \(\xi=\eta\rho_0\tau_0=1\):

\[
\eta\rho_0\, C_*^2 - \Bigl(\frac{1}{\tau_0}+\eta\rho_0\Bigr)C_* + f g = 0
\]

\[
\Rightarrow\quad C_*^2 - \bigl(1+\xi^{-1}\bigr)\xi\,\frac{C_*}{\xi}\ldots
\]

Equivalently (\(\xi=1\)):

\[
C_*^2 - 2\, C_* + \frac{f g\,\tau_0}{\rho_0\eta}\,\eta\rho_0 = 0
\]

More cleanly, define the dimensionless drive

\[
D \equiv f\, g\,\tau_0\qquad (\text{with }g\text{ scaled so }D\in[0,1]\text{ when fully driven})\,.
\]

Then for \(\xi=1\):

\[
C_*^2 - 2 C_* + D = 0
\quad\Rightarrow\quad
C_* = 1 - \sqrt{1-D}
\]

(the root in \([0,1]\) with \(C_*\to 0\) as \(D\to 0\)).

Residual floor:

\[
1-C_* = \sqrt{1-D}\,.
\]

### 2.2 Duty cycle from lock/drag balance

\[
f = \frac{\kappa C_{\rm env}}{\kappa C_{\rm env} + \gamma\rho_0(1-C_*)}
\]

With kinetic closure \(\kappa C_{\rm env}\sim\gamma\rho_0\sim 1/\tau_0\) in a coherent environment:

\[
f \approx \frac{1}{1+(1-C_*)} = \frac{1}{2-C_*}
\]

when the two rates match at characteristic residual density. For strong environmental lock the numerator can be larger; for the baseline balanced case use the expression above.

Self-consistent sketch: insert \(1-C_*=\sqrt{1-D}\) and \(D=f g\tau_0\). With \(g\tau_0\sim 1\) (drive normalized to residual clock):

\[
D \approx f\,,\qquad 1-C_* = \sqrt{1-f}\,,\qquad f = \frac{1}{2-C_*}\,.
\]

Solving numerically for baseline balanced kinetics yields order-unity values, e.g.:

| Quantity | Baseline Order-A value |
|----------|----------------------|
| \(f\) | \(\sim 0.6\text{--}0.7\) |
| \(C_*\) | \(\sim 0.4\text{--}0.5\) |
| \(1-C_*\) | \(\sim 0.5\text{--}0.6\) |

**These are kinetic estimates, not mass fits.** Exact algebraic root depends on the normalization of \(g\); the point is that Option A produces **\(O(1)\) residual floor**, not a free tiny or huge number.

### 2.3 Nested leakage

\(L\) is still structural (shell count). Baseline: if a few incomplete layers participate,

\[
W_L = 1-(1-f)^L \sim 0.7\text{--}0.95
\]

for \(L=2\text{--}5\) and \(f\sim 0.6\). Without a first-principles \(L\), treat \(W_L\sim O(1)\) as the Option A expectation (leakage does not vanish and does not require extreme nesting).

---

## 3. Bullet Cluster data (published anchors used)

| Quantity | Published character |
|----------|---------------------|
| \(z\) | \(0.296\) |
| Time since core passage | \(\sim 0.15\,\mathrm{Gyr}\) |
| \(M(<250\,\mathrm{kpc})\) (lens model example) | \(\sim 2.5\times 10^{14}\,M_\odot\) |
| Galaxy-halo fraction in that aperture | \(\sim 11\pm 5\%\) |
| Gas fraction in 250 kpc apertures | \(\sim 10\text{--}16\%\) of total (region-dependent) |
| Gas vs mass offset | \(\sim 150\text{--}200\,\mathrm{kpc}\) class |

Baryon fraction of aperture mass is order **\(\sim 0.15\text{--}0.25\)** combining gas+stars in typical quoted ranges — i.e. lensing mass is several times baryons.

---

## 4. Aperture prediction attempt (honest)

### 4.1 Structure

\[
M_{\rm lens}(<R) = M_b(<R) + W_L \rho_0 (1-C_*)\, V_{\rm eff}
\]

\(V_{\rm eff}\) = effective volume contributing inside the aperture (geometry-dependent).

### 4.2 What kinetics fix vs what remains

| Fixed by Option A kinetics (baseline) | Still open |
|--------------------------------------|------------|
| \(1-C_*\sim O(1)\) (not \(\ll 1\)) | Absolute scale \(\rho_0\) |
| \(f\sim O(1)\), \(W_L\sim O(1)\) | Effective volume / projection factor |
| \(\tau_0\) (morphology) | Precise \(L\) |

**Critical point:** Kinetics close the **dimensionless** residual floor to \(O(1)\). They do **not** by themselves set \(\rho_0\) in \(\mathrm{M}_\odot\,\mathrm{kpc}^{-3}\). That scale must come from residual energy tied to baryons, e.g.

\[
\rho_0 = \mathcal{R}\,\langle\rho_b\rangle_{\rm char}
\]

with \(\mathcal{R}\) the residual ratio already used in the broader residual program (order-unity to several, not a free cluster dial if \(\mathcal{R}\) is universal).

### 4.3 Order-of-magnitude verdict

If \(\rho_0 \sim \mathcal{R}\langle\rho_b\rangle\) with \(\mathcal{R}\sim O(1\text{--}10)\) and \(W_L(1-C_*)\sim O(1)\), then

\[
M_{\rm res} \sim O(1\text{--}10)\, M_b
\]

inside the same effective volume — **the right order of magnitude** to supply a factor of several over baryons, which is what Bullet apertures need.

**This is not a precision prediction of \(2.5\times 10^{14}\,M_\odot\).** It is an Option A statement that:

1. Dimensionless residual floor is \(O(1)\), not a fitted micro-parameter.  
2. Amplitude then hinges on a **universal** residual-to-baryon scale \(\mathcal{R}\), not on per-cluster \(C\) or \(f\).  
3. Morphology remains controlled by \(\tau_0\) independently.

### 4.4 What would count as success or failure next

| Outcome | Interpretation |
|---------|----------------|
| One universal \(\mathcal{R}\) matches Bullet, MACS J0025, and Musket Ball aperture ratios | Option A amplitude path viable |
| Each cluster needs a different \(\mathcal{R}\) | Amplitude still effective, not derived |
| \(\mathcal{R}\) forced to extreme values (\(\gg 10\) or \(\ll 1\)) | Kinetics closure insufficient; revisit \(\xi\), \(\alpha_\tau\) |

---

## 5. Bullet data vs residual kinetics (summary table)

| Bullet observable | Residual kinetics response |
|-------------------|----------------------------|
| Gas–mass offset 150–200 kpc | \(\tau_{\rm eff}\sim 50\text{--}70\,\mathrm{Myr}\) from gated \(\tau_0\) — morphology OK |
| \(t_{\rm merge}\sim 0.15\,\mathrm{Gyr}\ll\tau_0\) | Strong memory regime — expected |
| \(M_{\rm lens}/M_b \sim\) several | Requires \(\mathcal{R}\,W_L(1-C_*)\sim\) several with \(O(1)\) kinetic factors — **order-of-magnitude open but not absurd** |
| Precision \(M(<250\,\mathrm{kpc})\) | **Not predicted** until \(\mathcal{R}\) and projection are fixed universally |

---

## 6. Status under Option A

| Task | Status |
|------|--------|
| Residual kinetic equations written | Done |
| \(\tau_C=\tau_0\), \(\xi=1\) kinetic closure | Done (baseline) |
| Steady \(C_*\), \(1-C_*\), \(f\) from kinetics | Done (\(O(1)\) values) |
| \(W_L\sim O(1)\) | Provisional (\(L\) still structural) |
| Bullet morphology | Pass (prior) |
| Bullet amplitude as precision prediction | **Not yet** — needs universal \(\mathcal{R}\) |
| Per-cluster dials | Still forbidden |

---

## Bottom line

Residual kinetics with one clock (\(\tau_0\)) close coherence and duty cycle to **order-unity** residual floor and leakage — the right *qualitative* amplitude regime for Bullet. The remaining amplitude object is a **universal** residual-to-baryon scale \(\mathcal{R}\), not a cluster-by-cluster coherence knob. Precision aperture mass is not claimed; order-of-magnitude consistency is allowed. Next: fix \(\mathcal{R}\) from non-cluster residual physics (or prior residual-program value) and predict multi-cluster aperture ratios without retuning.
