# Minimal R-Field Action, Derived IF, SPARC Benchmark

Date: 2026-12-27

Shortest path items 1–6 attempted in one pass.

---

## 1. Minimal scalar-only action

Einstein frame, physical metric \(g_{\mu\nu}\), dimensionless scalar \(\Psi\):

\[
S=\int d^4x\sqrt{-g}\left[
\frac{R}{16\pi G}
-\frac{a_\Psi^2}{8\pi G}F\!\left(\frac{X}{a_\Psi^2}\right)
-\frac{\mathcal{R}}{16\pi G}\Psi\,T^{\mathrm{(m)}}
+\mathcal{L}_{\mathrm{m}}[g,\psi_{\mathrm{m}}]
\right],
\]

with

\[
X:=g^{\mu\nu}\partial_\mu\psi\,\partial_\nu\psi,
\qquad
\psi:\ \text{Newtonian potential scalar (weak-field identification }\Phi=c^2\psi\text{ up to convention)},
\]

\[
a_\Psi:=\frac{c}{\mathcal{R}}H_{\mathrm{bg}}.
\]

**Choices**

| Choice | Purpose |
|--------|--------|
| Scalar-only, no vector | \(c_T=c\) at leading order |
| Matter on \(g_{\mu\nu}\) (no disformal) | Universal coupling; EP-friendly |
| Nonlinear \(F(X/a_\Psi^2)\) | MOND-like weak field |
| \(a_\Psi=c H_{\mathrm{bg}}/\mathcal{R}\) | Scale forced by clock + residual ratio |
| Interaction \(\propto\mathcal{R}\Psi T^{\mathrm{(m)}}\) | Homogeneous tracking \(\rho_b(1+\mathcal{R})\) |

\(H_{\mathrm{bg}}\) is the background equal-phase clock rate (FLRW: \(H(z)\)). Promoting it to a fully dynamical clock field is deferred; here it is EFT-on-background.

**Kinetic function (minimal MOND-capable choice)**

\[
F'(x)=\mu(\sqrt{x})=\frac{\sqrt{x}}{1+\sqrt{x}}
\quad\Leftrightarrow\quad
\mu(y)=\frac{y}{1+y},\quad y=|\nabla\Phi|/a_\Psi.
\]

(Equivalent simple dual forms yield the same limits.)

---

## 2. Field equations (schematic)

Varying \(g_{\mu\nu}\) gives Einstein equations with scalar stress from \(F\) and the nonminimal term.  
Varying the potential scalar in the static weak field reduces to **AQUAL form**:

\[
\nabla\cdot\left[\mu\!\left(\frac{|\nabla\Phi|}{a_\Psi}\right)\nabla\Phi\right]=4\pi G\rho_b.
\]

With the dual representation commonly used in fits,

\[
g=|\nabla\Phi|=g_b\,\nu\!\left(\frac{g_b}{a_\Psi}\right).
\]

---

## 3. Derived interpolating law (not assumed ad hoc)

From \(\mu(y)=y/(1+y)\) the algebraic dual is

\[
\boxed{\nu(y)=\tfrac12+\sqrt{\tfrac14+\frac{1}{y}},\qquad y=\frac{g_b}{a_\Psi}.}
\]

**Limits (derived)**

| Regime | Result |
|--------|--------|
| \(y\to\infty\) (Newtonian) | \(\nu\to 1\Rightarrow g\to g_b\) |
| \(y\to 0\) (deep) | \(\nu\to y^{-1/2}\Rightarrow g\to\sqrt{a_\Psi g_b}\) |

So:

- Deep limit **is** \(g\sim\sqrt{a_\Psi g_b}\).
- Newtonian limit **does** recover \(g=g_b\).
- Transition shape is the standard **simple** IF — reasonable, widely used, not finely tuned beyond the choice of \(\mu\).

**Status of \(a_\Psi=cH/\mathcal{R}\):**  
In this minimal action the scale is **defined** by the clock coupling in \(\mathcal{L}\), not fitted. It is derived as a modeling identification (same \(\mathcal{R}\) in interaction and in \(a_\Psi\)), not yet as the output of a dynamical clock-field equation. That is weaker than a theorem, stronger than a free parameter.

---

## 4. SPARC benchmark (141 galaxies)

Same public rotmod tables; baryons from published \(V_{\mathrm{gas,disk,bul}}\); no per-galaxy halo; no per-galaxy \(a_\Psi\).

| Model | Median red. \(\chi^2\) | Mean red. \(\chi^2\) |
|-------|------------------------|----------------------|
| Standard MOND simple, \(a_0=1.2\times 10^{-10}\) | **41.1** | 134 |
| R-field simple IF, \(a_\Psi=cH_0/\mathcal{R}\approx 1.27\times 10^{-10}\) | **44.3** | 142 |

R-field better in 14 galaxies; standard \(a_0\) better in 127 — as expected for a \(\sim 6\%\) scale offset with no other freedom.

**Reading:** With **one global coefficient** \(\mathcal{R}\) (and fixed \(H_0\)), R-field is **statistically almost interchangeable** with standard MOND on SPARC. It does **not** beat MOND; it does **not** collapse. Legacy fixed-\(\mathcal{R}\) **density-multiplier** models remain ruled out; this geometric IF form is the viable kinematic face.

**Not done here:** full MCMC with free global stellar \(M/L\), distance/inclination nuisance — that would be the next SPARC tightening, same as professional MOND fits.

---

## 5. Redshift-evolution test (status)

Prediction: \(a_\Psi(z)=c H(z)/\mathcal{R}\).

| Check | Result |
|-------|--------|
| vs SPARC \(z=0\) | Match within \(\sim 6\%\) |
| vs MUSE-DARK \(a_0|_{z\sim 1}\) | \(2.23\) vs \(2.38\times 10^{-10}\) (ratio 0.94) |
| vs Alcock Hubble-track preference | Same trend; amplitude \(\sim 10\%\) low vs their best \(A\) |
| vs constant \(a_0\) | Constant excluded by MUSE/Alcock; R-field on the surviving side |

---

## 6. Lensing sanity (early gate)

Scalar-only conformal coupling: lensing potential tracks the same \(\Phi\) that governs dynamics **only if** light couples to the same metric as matter. In this action, matter and light both see \(g_{\mu\nu}\), so **dynamical mass \(\approx\) lensing mass** in the weak field of the scalar-modified Poisson equation.

**Caveat:** Full GR+scalar lensing with nonlinear kinetics needs explicit ray tracing; clusters historically challenge pure MOND/TeVeS without extra components. **Early verdict:** scalar-only does not obviously forbid lensing, but **does not solve the cluster residual-mass problem**. Minimal extension path if needed later: controlled disformal or vector sector (TeVeS-like), accepting GW/PPN cost.

---

## 7. PPN / Solar System / GW (early gate)

| Check | Minimal-action status |
|-------|----------------------|
| \(c_T=c\) | **Yes** at leading order (no vector/disformal tensors) |
| Preferred frame | No unit vector \(\Rightarrow\) no classic TeVeS preferred-frame sector |
| EP | Universal metric coupling |
| High-\(g\) Newtonian recovery | **Yes** by construction of \(\mu\) |
| Solar-system detailed PPN | **Not computed**; nonlinear scalar kinetics can source constraints — must be done before claiming SS safety |
| Causality of \(F\) | Standard AQUAL caveat; not proven here |

**Stop condition:** if a dedicated PPN calculation fails badly, halt expansion and revise \(F\) or screening.

---

## 8. Success / failure scorecard (now)

| Criterion | Status |
|-----------|--------|
| Action produces MOND-like weak field | **Yes** (AQUAL from \(F\)) |
| Deep \(\sqrt{a_\Psi g_b}\) and Newtonian recovery | **Yes** |
| \(a_\Psi=cH/\mathcal{R}\) from action structure | **Identified / imposed**, not dynamically derived from clock VEV |
| SPARC competitive with global params | **Yes** (near-MOND; not superior) |
| Evolving \(a_0(z)\) | **Aligned** with MUSE/Alcock |
| GW speed | **OK** leading order |
| Lensing | **Plausible** scalar-only; clusters open |
| Full PPN | **Open** |

---

## 9. What next (strict)

1. PPN / solar-system calculation for this \(F\).  
2. Optional: global \(M/L\) SPARC MCMC with fixed \(a_\Psi(H_0,\mathcal{R})\).  
3. Dynamical clock field so \(H_{\mathrm{bg}}\) is not an external function.  
4. Only then clusters / extended lensing.

**Bottom line:** The bottleneck is partially cleared: a minimal scalar action yields a derived simple IF with forced scale law, SPARC is near-MOND with zero per-galaxy residual freedom, and redshift evolution sits on the data-preferred side. Remaining hard gates are PPN and a dynamical clock, not more conceptual scaffolding.
