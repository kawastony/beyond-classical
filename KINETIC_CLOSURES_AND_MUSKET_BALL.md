# Kinetic Closure Derivations and Musket Ball Cluster Data

Date: 2027-01-02

---

## 1. Kinetic closure derivations (Option A)

### 1.1 Starting equations

\[
\dot{\phi} = \omega_0 + \kappa C_{\rm env} - \gamma\rho_{\rm res}
\]

\[
\dot{C} = -\frac{C}{\tau_C} + f\,g - \eta\rho_{\rm res} C
\]

\[
\rho_{\rm res} = \rho_0(1-C)
\]

Gate / memory:

\[
\tau(x) = \frac{\tau_0}{1+x^p}\,,\qquad x = \frac{\rho_0}{\rho_{\rm char}}(1-C)\,.
\]

### 1.2 Clock identification (closure of timescales)

**Principle:** one residual clock.

\[
\tau_C = \alpha_\tau\,\tau_0\,.
\]

Minimal closure: \(\alpha_\tau = 1\) \(\Rightarrow\) coherence recovers on the same timescale as residual memory.

Residual drag matched to that clock at characteristic density:

\[
\gamma\rho_0 \sim \frac{1}{\tau_0}\,.
\]

Environmental lock rate in a coherent environment:

\[
\kappa C_{\rm env} \sim \frac{1}{\tau_0}\,.
\]

Dimensionless residual self-coupling:

\[
\xi \equiv \eta\rho_0\tau_0 = \mathcal{O}(1)\,.
\]

Baseline: \(\xi = 1\).

### 1.3 Steady-state coherence (derivation)

Set \(\dot{C}=0\):

\[
0 = -\frac{C_*}{\tau_C} + f g - \eta\rho_0(1-C_*)C_*\,.
\]

With \(\tau_C=\tau_0\), \(\xi=\eta\rho_0\tau_0=1\):

\[
0 = -\frac{C_*}{\tau_0} + f g - \frac{1}{\tau_0}(1-C_*)C_*\,.
\]

Multiply through by \(\tau_0\):

\[
0 = -C_* + D - (1-C_*)C_*\,,\qquad D \equiv f g\tau_0\,.
\]

\[
C_*^2 - 2C_* + D = 0\,,\qquad C_* = 1 - \sqrt{1-D}
\]

(using the root with \(C_*\to 0\) as \(D\to 0\)).

Residual floor:

\[
1-C_* = \sqrt{1-D}\,.
\]

### 1.4 Duty cycle from lock/drag (derivation)

Define instantaneous duty as the fraction of drive that wins against drag:

\[
f = \frac{\kappa C_{\rm env}}{\kappa C_{\rm env} + \gamma\rho_0(1-C_*}\,.
\]

Balanced characteristic rates (\(\kappa C_{\rm env}=\gamma\rho_0\)):

\[
f = \frac{1}{1+(1-C_*)} = \frac{1}{2-C_*}\,.
\]

### 1.5 Self-consistent baseline

Normalize drive so \(D=f\) when \(g\tau_0=1\). Then:

\[
1-C_* = \sqrt{1-f}\,,\qquad f = \frac{1}{2-C_*}\,.
\]

Let \(u=1-C_*\). Then \(C_*=1-u\), \(f=1/(1+u)\), and \(u=\sqrt{1-f}\):

\[
u = \sqrt{\frac{u}{1+u}}\quad\Rightarrow\quad u^2(1+u) = u\quad (u>0)\quad\Rightarrow\quad u+u^2=1\,.
\]

\[
u^2 + u - 1 = 0\quad\Rightarrow\quad u = \frac{-1+\sqrt{5}}{2} \approx 0.618
\]

(the positive root). Thus:

| Quantity | Closed baseline value |
|----------|----------------------|
| \(1-C_*\) | \(\varphi^{-1} = (\sqrt{5}-1)/2 \approx 0.618\) |
| \(C_*\) | \(1-\varphi^{-1}\approx 0.382\) |
| \(f\) | \(1/(1+u)\approx 0.618\) |

(Here \(\varphi\) is the golden ratio; the appearance is algebraic from the quadratic closure, not an extra postulate.)

**Nested leakage:** for integer \(L\ge 1\),

\[
W_L = 1-(1-f)^L = 1-(1-0.618)^L = 1-(0.382)^L\,.
\]

| \(L\) | \(W_L\) |
|------|--------|
| 1 | 0.62 |
| 2 | 0.85 |
| 3 | 0.94 |
| 5 | 0.99 |

With few layers, \(W_L\sim 0.85\text{--}0.95\). Product:

\[
W_L(1-C_*) \sim 0.5\text{--}0.6
\]

for \(L=2\text{--}3\) — still \(O(1)\), fixed once \(L\) is chosen structurally.

### 1.6 Amplitude factor with universal \(\mathcal{R}\)

\[
\frac{M_{\rm res}}{M_b} \sim \mathcal{R}\, W_L(1-C_*) \approx 5.36 \times (0.5\text{--}0.6) \approx 2.7\text{--}3.2
\]

for the residual piece alone (comparable volumes), i.e.

\[
\frac{M_{\rm lens}}{M_b} \sim 3.7\text{--}4.2
\]

as a tightened baseline band when \(L=2\text{--}3\). Broader \(O(1)\) kinetics still allow \(\sim 5\text{--}7\) if \(W_L(1-C_*)\) is taken near unity. **Not a per-cluster fit.**

---

## 2. Musket Ball cluster data

### 2.1 Identity

| Item | Value |
|------|--------|
| Name | DLSCL J0916.2+2951 (Musket Ball) |
| Redshift | \(z\simeq 0.53\) |
| Type | Dissociative merger (gas separated from galaxies and lensing mass) |
| Discovery | Deep Lens Survey; multi-wavelength follow-up |

### 2.2 Dynamics and morphology

| Property | Published character |
|----------|---------------------|
| Time since first pass-through | \(\sim 0.7\,\mathrm{Gyr}\) (often quoted); Monte Carlo ranges hundreds of Myr to \(\sim 1\,\mathrm{Gyr}\) |
| Compared to Bullet | Older and slower (\(2\text{--}5\times\) further progressed) |
| Projected separation | Large (galaxy peaks order \(\sim 1\,\mathrm{Mpc}\) scale) |
| Gas location | Between the two collisionless peaks; elongated transverse to merger axis |
| Lensing mass | Tracks galaxies; gas offset |
| Mass ratio | Roughly equal North/South |
| DM fraction (standard interpretation) | \(\sim 85\%\) of total; gas \(\sim 14\%\); stars \(\sim 1\%\) |

### 2.3 Self-interaction literature note

Some analyses report a small galaxy vs weak-lensing centroid offset and discuss nonzero \(\sigma_{\rm DM}/m\). Residual theory does **not** adopt that particle interpretation; it only requires that **morphology** (mass with galaxies, gas offset) remain compatible with gated memory at \(t_{\rm merge}/\tau_0\sim 1\).

### 2.4 Residual theory score (unchanged locks)

| Test | Result |
|------|--------|
| \(t_{\rm merge}/\tau_0 \sim 0.9\text{--}1.3\) | Partial relaxation regime |
| Morphology (gas offset, mass with galaxies) | **Compatible** |
| Amplitude with universal \(\mathcal{R}\) + kinetic closures | Same order-of-magnitude band as Bullet/MACS; no retuning |
| Precision aperture census | Limited public matched-aperture baryon+lensing tables vs Bullet; order-of-magnitude only |

---

## 3. Combined status

| Closure | Value |
|---------|--------|
| \(\tau_C\) | \(\tau_0\) |
| \(\xi\) | 1 |
| \(1-C_*\) | \(\approx 0.618\) |
| \(f\) | \(\approx 0.618\) |
| \(W_L\) (\(L=2\text{--}3\)) | \(\approx 0.85\text{--}0.94\) |
| \(\mathcal{R}\) | \(5.36\) (non-cluster) |
| Musket Ball morphology | Compatible |
| Per-cluster dials | None |

---

## Bottom line

Kinetic closures now have an explicit algebraic baseline: residual floor and duty cycle both equal \((\sqrt{5}-1)/2\) under balanced one-clock assumptions. Musket Ball remains an older dissociative merger whose morphology fits the same locked \(\tau_0\); amplitude stays in the universal \(\mathcal{R}\) band without retuning. Precision multi-cluster aperture tables remain the tightening step.
