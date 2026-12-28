# Toy Two-Field Action: Ghost Freedom, High-g Locking, and TeVeS

Date: 2026-12-28

**Pasted toy action:** Yes — **helpful**. Kept as the working testbed. Not discarded.

---

## 1. Toy action (NR core)

\[
\mathcal{L}_{\mathrm{NR}}
=-ho(\Phi_N+\psi-\psi_a)
-\frac{a_\Psi^2}{8\pi G}\frac{2}{3}\left(\frac{|\nabla\psi|^2}{a_\Psi^2}\right)^{3/2}
-\frac{1}{8\pi G}|\nabla\psi_a|^2
-\frac{\lambda}{4\pi G}\sigma(x)\,\nabla\psi\cdot\nabla\psi_a,
\]

with \(x=|\nabla\Phi_N|/a_\Psi\), and \(\sigma\to 1\) (high \(g\)), \(\sigma\to 0\) (deep MOND) as the stability-selected branch.

- \(\psi\): MOND-like residual (deep regime from \(|\nabla\psi|^3\)-type kinetics).
- \(\psi_a\): conjugate regulator (quadratic, healthy).
- Matter sees \(\Phi_N+\psi-\psi_a\).

---

## 2. Kinetic-matrix positivity (ghost-free conditions)

Linearize gradient kinetics about a background. Schematic \(2\times 2\) matrix for longitudinal fluctuations:

\[
K = \begin{pmatrix} \mu_\psi & \lambda\sigma \\ \lambda\sigma & \mu_a \end{pmatrix},
\qquad
\mu_\psi \sim F'(Y_\psi),\quad \mu_a \sim F_a'(Y_a)\sim O(1).
\]

**Ghost-freedom:**

\[
\mathrm{tr}\,K > 0,\qquad \det K = \mu_\psi\mu_a - (\lambda\sigma)^2 > 0.
\]

I.e.

\[
\boxed{|\lambda\sigma| < \sqrt{\mu_\psi\mu_a}.}
\]

### Numerical schematic checks

| Regime | \(\sigma\) | \(\lambda\) | Healthy? |
|--------|----------|------------|----------|
| High-\(g\) (\(\mu_\psi\) large) | 0–1 | 0.2–1 | **Yes** in scanned range |
| Deep (\(\mu_\psi\) small), \(\sigma=0\) | 0 | any | **Yes** |
| Deep, \(\sigma=1\), \(\lambda=1\) | 1 | 1 | **No** (det \(<0\)) |

**Conclusion:** positivity is natural if \(\sigma\to 0\) in the deep regime (as required for decoupling) and mixing is not extreme in the transition. The dangerous region is a **prematurely large** \(\sigma\) while \(\mu_\psi\) is still small — the gate/branch must not open too early.

---

## 3. High-\(g\) locking condition

Static EL equations (schematic):

\[
\nabla\cdot(\mu_\psi\nabla\psi + \lambda\sigma\nabla\psi_a) = 4\pi G\rho,
\]
\[
\nabla\cdot(\mu_a\nabla\psi_a + \lambda\sigma\nabla\psi) = 4\pi G\rho.
\]

**Strong-mixing limit** (\(\lambda\sigma\) large compared to \(|\mu_\psi-\mu_a|\)):

\[
\psi_a - \psi \sim O\!\left(\frac{\mu_\psi-\mu_a}{\lambda\sigma}\right)\times(\text{source asymmetry}).
\]

Thus

\[
\psi - \psi_a \to 0
\quad\Rightarrow\quad
\Phi_{\mathrm{res}}\to 0
\quad\Rightarrow\quad
\text{EFE residual quadrupole suppressed}.
\]

That is the **high-\(g\) lock** from the toy action. Combined with positivity, the working window is:

- high \(g\): \(\sigma\sim 1\), \(\mu_\psi\) large, lock on, healthy;
- deep: \(\sigma\sim 0\), MOND residual on, healthy.

---

## 4. Ghost-free kinetic terms (broader survey)

| Structure | Ghost risk |
|-----------|------------|
| Single AQUAL \(F(|\nabla\Phi|^2)\) | Generally OK in NR static sector; relativistic completion subtler |
| Quadratic conjugate \(F_a=Y/2\) | Healthy by design |
| Mixed \(\nabla\psi\cdot\nabla\psi_a\) | Healthy iff \(|\lambda\sigma|<\sqrt{\mu_\psi\mu_a}\) |
| Horndeski \(G_4(\phi)\) only | Second-order; \(c_T=c\) OK |
| \(G_4(X)\), \(G_5\) | Often ghosts or \(c_T\neq c\) after GW170817 |
| TeVeS vector kinetic sector | Extra modes; many corners excluded |
| BIMOND second tensor | Massive spin-2 / ghost risks unless tuned |

**R-field preference:** keep NR residual kinetics in the healthy window above; covariantize later with conformal scalar-tensor / restricted Horndeski, not TeVeS vectors.

---

## 5. Bekenstein TeVeS (contrast with the toy)

| Feature | Bekenstein TeVeS (2004) | R-field toy two-channel |
|---------|-------------------------|-------------------------|
| Fields | Metric + unit vector + scalar (+ auxiliary) | One metric + \((\psi,\psi_a)\) residual pair |
| Matter coupling | **Disformal** physical metric | Same metric; net potential \(\psi-\psi_a\) |
| MOND limit | Yes | Yes (from \(\psi\) kinetics) |
| SS / high-\(g\) | EFE quadrupole (IF-dependent) | Aimed cancellation via conjugate lock |
| GW170817 | **Problematic** (causal structure split) | Avoided at this NR level; covariantize carefully |
| Ghosts / extra modes | Vector sector risks | Controlled by \(\det K>0\) condition |

**Lesson:** TeVeS shows a complete relativistic MOND attempt and its GW failure mode. The toy keeps the useful idea (extra field regulating residual) without TeVeS’s disformal vector packaging.

---

## 6. What is now done vs still open

| Item | Status |
|------|--------|
| Adopt toy action as testbed | **Done** |
| Kinetic-matrix positivity condition | **Done** — \(|\lambda\sigma|<\sqrt{\mu_\psi\mu_a}\) |
| High-\(g\) locking condition | **Done** — strong mixing \(\Rightarrow\psi_a\approx\psi\) |
| Explicit proof \(\sigma\) emerges from variational principle alone | **Open** (still stability-selected branch) |
| Numerical \(Q_2\) from toy EL equations | **Open** |
| SPARC fit with locked high-\(g\) sector | **Open** |
| Covariant ghost-free completion | **Open** |

---

## Bottom line

The pasted toy action **helps** and is kept. Ghost-freedom requires \(|\lambda\sigma|<\sqrt{\mu_\psi\mu_a}\), which works if the conjugate mixes only when Newtonian (large \(\mu_\psi\)) and decouples in deep MOND. High-\(g\) locking follows from strong mixing. Bekenstein TeVeS remains the historical relativistic MOND foil — useful contrast, not the completion path.
