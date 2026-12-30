# Derive \(\tau_0\) from Residual Kinetics and GW170817 Horndeski Constraints

Date: 2026-12-30

---

## 1. Derivation of \(\tau_0\) from residual kinetics

### Overdamped residual weight

Effective residual Lagrangian density (schematic, NR or clock-frame):

\[
\mathcal{L}_w = \frac12 K(x)\,\dot w^2 - \frac12 m^2(x)\bigl(w-w_{\mathrm{eq}}\bigr)^2 + \cdots
\]

Euler–Lagrange in the overdamped limit (friction-dominated, inertial term negligible for slow residual evolution) yields

\[
\dot w \approx -\frac{m^2(x)}{K(x)}\bigl(w-w_{\mathrm{eq}}\bigr),
\]

hence

\[
\boxed{\tau(x) = \frac{K(x)}{m^2(x)}.}
\]

**This is the derivation:** the relaxation time is not an independent field; it is the ratio of residual kinetic coefficient to residual potential curvature.

### Gating from acceleration dependence

Require the NR gate

\[
\tau(x) = \tau_0\frac{1}{1+x^p},\qquad x=\frac{g}{a_\Psi}.
\]

Implement by

\[
K(x) = K_0,\qquad m^2(x) = m_0^2\,(1+x^p)
\]

(or any product decomposition with the same ratio). Then

\[
\boxed{\tau_0 = \frac{K_0}{m_0^2}.}
\]

High \(x\): large \(m^2\) \(\Rightarrow\) tiny \(\tau\) (Cassini). Low \(x\): \(\tau\to\tau_0\) (merger memory).

### Absolute scale

Natural residual frequency built from \(a_\Psi\):

\[
\omega_{\mathrm{nat}} = \frac{a_\Psi}{c},\qquad
\tau_{\mathrm{nat}} = \frac{c}{a_\Psi} = \frac{\mathcal{R}}{H}\approx 77\,\mathrm{Gyr}
\]

(for \(\mathcal{R}\approx 5.36\), \(H=H_0\)).

Identify

\[
m_0 \sim \omega_{\mathrm{nat}}\,f_{\mathrm{geom}}^{-1/2},\qquad
\tau_0 = \tau_{\mathrm{nat}}\,f_{\mathrm{geom}}
\]

with geometric / nesting efficiency \(f_{\mathrm{geom}}\in(0,1]\).

| \(f_{\mathrm{geom}}\) | \(\tau_0\) |
|----------------------|-----------|
| 1 | \(\sim 77\,\mathrm{Gyr}\) (too long) |
| 0.01 | \(\sim 0.77\,\mathrm{Gyr}\) (**merger window**) |
| 0.001 | \(\sim 0.08\,\mathrm{Gyr}\) |

**Derived content:** \(\tau_0=K_0/m_0^2\) and \(\tau_{\mathrm{nat}}=c/a_\Psi=\mathcal{R}/H\).  
**Not fully unique:** \(f_{\mathrm{geom}}\) (or equivalent ratio of residual mass to \(a_\Psi/c\)) remains an \(O(10^{-2})\) efficiency tied to nested leakage duty cycle — reduced, not eliminated.

**Paper-safe sentence:**  
> The residual relaxation time is the kinetic-to-curvature ratio \(\tau=K/m^2\) of the residual weight sector; its deep-regime value is a geometric fraction of the natural residual time \(c/a_\Psi=\mathcal{R}/H\), with \(f_{\mathrm{geom}}\sim 10^{-2}\) placing \(\tau_0\) in the Gyr merger window while the acceleration gate protects Cassini.

---

## 2. Horndeski constraints from GW170817

### Observational bound

Binary neutron star GW170817 + GRB 170817A:

\[
\left|\frac{c_T}{c}-1\right| \lesssim 10^{-15}
\]

(almost coincident arrival over \(\sim 40\,\mathrm{Mpc}\)).

### Effect on Horndeski

On cosmological backgrounds, tensor speed receives corrections from \(G_4(X)\) and \(G_5\) terms. Surviving late-time cosmology essentially requires

\[
G_4 = G_4(\phi)\quad\text{(no }X\text{ dependence)},\qquad G_5 \approx 0
\]

(or fine-tuned cancellations not generic).

**Allowed:**

\[
G_2(\phi,X),\quad G_3(\phi,X),\quad G_4(\phi).
\]

**Disallowed / highly constrained at late times:**

\[
G_4(X),\quad G_5(\phi,X).
\]

### Implications for this program

| Ingredient | GW170817 status |
|------------|-----------------|
| Clock scalar with \(G_4(\phi)\) | **Allowed** |
| Residual scalars with standard kinetic terms on \(g_{\mu\nu}\) | **Allowed** if no tensor-speed shift |
| Conformal matter coupling | **Allowed** |
| Disformal TeVeS-like matter metric | **Dangerous / excluded** in original form |
| BIMOND second tensor with \(c_T\neq c\) | **Excluded** |
| Gated residual friction along clock flow | **Allowed** (no new tensor kinetic structure) |

**Conclusion:** the residual program’s preferred covariant shell — restricted Horndeski clock + positive residual multiplet + single metric — is **exactly** the corner selected by GW170817. TeVeS-style completions are not.

---

## 3. Joint status

| Item | Status |
|------|--------|
| \(\tau = K/m^2\) | **Derived** from residual kinetics |
| Gate via \(m^2(x)\propto(1+x^p)\) | **Constructed** |
| \(\tau_{\mathrm{nat}}=c/a_\Psi=\mathcal{R}/H\) | **Derived** |
| \(f_{\mathrm{geom}}\sim 10^{-2}\) for Gyr window | **Motivated**, not unique |
| GW170817 \(\Rightarrow\) restricted Horndeski | **Standard constraint, applied** |
| Merger lensing with this \(\tau\) | **Still not computed** |

---

## Bottom line

\(\tau_0\) is derived as \(K_0/m_0^2\); its natural ceiling is \(\mathcal{R}/H\approx 77\,\mathrm{Gyr}\); a nested-leakage efficiency \(\sim 10^{-2}\) brings it into the merger window without spoiling the acceleration gate that protects Cassini. GW170817 forces the clock sector into restricted Horndeski (\(G_4(\phi)\) only), which is already the residual program’s covariant architecture — reinforcing single-metric, non-TeVeS completion.
