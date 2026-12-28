# Kinetic Matrix Positivity, Ghost-Free Terms, and Emergent Gravity

Date: 2026-12-28

---

## Part I — Kinetic matrix positivity: derivation

### 1. Setup

Nonrelativistic two-channel residual kinetics (static, Euclidean):

\[
\mathcal{L}_K
= -\frac{a_\Psi^2}{8\pi G}F(Y)
- \frac{a_\Psi^2}{8\pi G}F_a(Y_a)
- \frac{a_\Psi^2}{4\pi G}\lambda\sigma\, Z,
\]

\[
Y=\frac{|\nabla\psi|^2}{a_\Psi^2},\quad
Y_a=\frac{|\nabla\psi_a|^2}{a_\Psi^2},\quad
Z=\frac{\nabla\psi\cdot\nabla\psi_a}{a_\Psi^2}.
\]

### 2. Quadratic fluctuation form

About a background \((\bar\psi,\bar\psi_a)\) with background gradients, expand

\[
\psi=\bar\psi+\delta\psi,\qquad \psi_a=\bar\psi_a+\delta\psi_a.
\]

The second variation relevant to gradient energy is a quadratic form in
\((\nabla\delta\psi,\nabla\delta\psi_a)\). Projecting onto a longitudinal direction \(\hat n\) (the dangerous sector for ellipticity/ghosts in the static problem) yields a \(2\times 2\) matrix:

\[
K = \begin{pmatrix}
A & C \\
C & B
\end{pmatrix},
\qquad
A = F'(\bar Y)+2\bar Y F''(\bar Y),\quad
B = F_a'(\bar Y_a)+2\bar Y_a F_a''(\bar Y_a),\quad
C = \lambda\sigma.
\]

(For purely quadratic \(F_a=Y_a/2\), one has \(B=1/2\) in the dimensionless normalization used here; overall positive factors of \(a_\Psi^2/8\pi G\) do not change the sign pattern.)

### 3. Positivity conditions

\(K\) must be positive definite for ghost-free / elliptic static response:

\[
A > 0,\qquad B > 0,\qquad AB - C^2 > 0.
\]

I.e.

\[
\boxed{A>0,\quad B>0,\quad |C| < \sqrt{AB}.}
\]

With \(C=\lambda\sigma\):

\[
|\lambda\sigma| < \sqrt{AB}.
\]

### 4. Toy-model special case

\[
F(Y)=\frac{2}{3}Y^{3/2}
\quad\Rightarrow\quad
F'=Y^{1/2},\quad F''=\tfrac12 Y^{-1/2},
\quad
A = Y^{1/2}+Y\cdot Y^{-1/2} = 2\sqrt{Y}.
\]

\[
F_a=\tfrac12 Y_a
\quad\Rightarrow\quad
B=\tfrac12.
\]

Thus

\[
|\lambda\sigma| < \sqrt{\sqrt{Y}} = Y^{1/4}
\quad\text{(up to the precise normalization of \(B\))}.
\]

Since \(Y\sim (g/a_\Psi)^2\) in the residual sector:

- **High \(g\):** \(Y\) large \(\Rightarrow\) large allowed mixing \(\Rightarrow\) lock allowed and healthy.
- **Deep MOND:** \(Y\) small \(\Rightarrow\) only tiny \(\sigma\) allowed \(\Rightarrow\) forces \(\sigma\to 0\) for positivity — consistent with decoupling.

**Derived content:** deep-regime decoupling of the conjugate is not only desirable for SPARC; it is **required** by positivity of \(K\).

### 5. Eigenvalues

\[
e_\pm = \frac{A+B}{2}\pm\sqrt{\left(\frac{A-B}{2}\right)^2+C^2}.
\]

Both \(e_\pm>0\) iff the boxed conditions hold. A negative eigenvalue = ghost / wrong-sign kinetic term for that eigenmode.

---

## Part II — Ghost-free kinetic terms (expanded)

### 1. Catalog

| Kinetic structure | Ghost-free criterion | Notes |
|-------------------|----------------------|-------|
| Canonical scalar \((\partial\phi)^2\) | Yes | Standard |
| k-essence \(P(X)\) | \(P_X>0\), \(P_X+2XP_{XX}>0\) (hyperbolicity) | Analogous to \(A>0\) |
| AQUAL \(F(|\nabla\Phi|^2)\) | \(F'>0\) and convexity conditions for ellipticity | NR MOND |
| Two-field + mixing (this toy) | \(A>0,B>0,AB>C^2\) | Derived above |
| Galileon / Horndeski | Second-order EOM by design; still need healthy \(G_i\) domain | Post-GW170817: avoid \(G_4(X),G_5\) at late times |
| Beyond-Horndeski / DHOST | Extra conditions to kill Ostrogradsky ghosts | Restrictive |
| TeVeS vector | Maxwell-like + constraint; extra modes; many corners unhealthy or GW-bad | Avoid as default |
| Massive gravity / BIMOND second metric | Need no Boulware–Deser ghost; \(c_T\approx c\) | Heavy |

### 2. Practical rules for the R-field program

1. Prefer **second-order** (or NR elliptic) equations.  
2. Enforce \(A,B>0\) and \(AB>C^2\) wherever a conjugate mixes.  
3. Let positivity **force** \(\sigma\to 0\) in the deep regime.  
4. Covariantize with conformal scalar-tensor / restricted Horndeski, not disformal TeVeS vectors.  
5. Treat BIMOND second tensor as last resort pending ghost analysis.

### 3. Hyperbolicity vs ellipticity

- **Static galactic / SS problems:** ellipticity of the spatial operator (positive \(K\)) is the immediate requirement.  
- **Time-dependent residual:** need hyperbolic evolution with positive energy flux; same matrix conditions typically reappear as no-ghost + positive speed-squared conditions.

---

## Part III — Emergent gravity theories (survey)

### 1. Idea

Gravity as macroscopic limit of microscopic degrees of freedom (entropy, entanglement, elasticity of an information medium).

### 2. Main lines

| Program | Mechanism | Galactic output |
|---------|-----------|-----------------|
| **Jacobson (1995)** | Einstein equations from local horizon thermodynamics | Recovers GR; not MOND |
| **Padmanabhan / equipartition** | Horizon equipartition; emergent \(\Lambda\) ideas | Cosmology-oriented |
| **Verlinde 2011** | Entropic force from holographic screen | Newton + possible inertia interpretations |
| **Verlinde 2016** | Elastic response to entropy displacement; apparent DM | RAR-like claims; mixed independent tests |
| **Entanglement equilibrium** | GR from entanglement first law | GR limit |
| **Analogue gravity** | Condensed-matter metrics | Lab insight, not cosmology replacement |

### 3. Contact with R-field

| Theme | Emergent gravity | R-field residual |
|-------|------------------|------------------|
| Apparent DM from baryons | Yes (Verlinde-like) | Yes (residual operator) |
| Scale \(\sim cH\) | Often de Sitter / holographic | \(a_\Psi=cH/\mathcal{R}\) explicit |
| Micro foundation | Entropy / elasticity | Phase mismatch + conjugate stability |
| Weak-field equation | Effective formulas | AQUAL-type + optional conjugate |
| Ghosts | Medium must be stable | Kinetic matrix positivity |

**Shared motivation:** baryon-linked apparent DM and a cosmological acceleration scale.  
**Different mechanism:** R-field is geometric residual + phase structure, not an entropic elastic medium. Emergent gravity does not replace the need for positivity conditions in a field formulation.

### 4. Caution

Verlinde-type models face ongoing scrutiny on clusters, lensing, and dwarfs. They are parallel research, not a free solution to Cassini or to ghost-freedom of the two-channel toy.

---

## Part IV — Simultaneous synthesis for the program

1. **Positivity is derived:** \(A>0,\ B>0,\ |\lambda\sigma|<\sqrt{AB}\).  
2. **Deep-MOND decoupling is mandatory** for health of the conjugate, not optional.  
3. **High-\(g\) mixing is allowed** when \(A\) grows — window for EFE lock.  
4. **Emergent gravity** offers a different ontology with similar phenomenological aims; keep separate.  
5. **Ghost-free catalog** steers the covariant completion away from TeVeS vectors and unrestricted \(G_4(X)/G_5\).

---

## Bottom line

Kinetic-matrix positivity is the concrete inequality \(|\lambda\sigma|<\sqrt{AB}\) with \(A,B\) from second derivatives of the residual kinetics; it **forces** conjugate decoupling in the deep regime and **allows** locking at high \(g\). Ghost-free model building for R-field should stay inside that window and inside second-order / restricted Horndeski territory. Emergent gravity remains a neighboring idea, not a substitute for residual-field kinetics or their stability conditions.
