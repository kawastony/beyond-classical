# Gated Anti-Cone Softening Mathematics and BIMOND Tensor Field Theory

Date: 2026-12-28

---

## Part I — Gated anti-cone softening: mathematics

### 1. Residual channels

Introduce two residual weights on nested shell loci:

\[
w \in [0,1]\quad\text{(cone / primary mismatch)},
\qquad
w_{\mathrm{a}} \in [0,1]\quad\text{(anti-cone / conjugate mismatch)}.
\]

Primary residual operator (schematic):

\[
\rho_{\mathrm{res}} = \mathcal{R}\,\langle\rho_b\, w\rangle_{\mathrm{cum}}.
\]

Conjugate channel (bookkeeping, not a second baryon fluid):

\[
\rho_{\mathrm{a}} = \mathcal{R}\,\langle\rho_b\, w_{\mathrm{a}}\rangle_{\mathrm{cum}}.
\]

### 2. Softening / “annihilation” as channel cancellation

Define the **net residual source** that enters the weak-field equation:

\[
\rho_{\mathrm{net}} = \mathcal{R}\,\langle\rho_b\,(w - \alpha\, w_{\mathrm{a}})\rangle_{\mathrm{cum}},
\]

with coupling \(\alpha\in[0,1]\). Full conjugate cancellation corresponds to \(\alpha=1\) and \(w_{\mathrm{a}}=w\).

**Softening dynamics** (relaxation toward fluidity):

\[
\partial_t w = -\Gamma_{\mathrm{h}}\,w + \Gamma_{\mathrm{l}}\,(1-w)\,\Theta_{\mathrm{load}},
\]
\[
\partial_t w_{\mathrm{a}} = -\Gamma_{\mathrm{h}}^{\mathrm{(a)}}\,w_{\mathrm{a}} + \Gamma_{\mathrm{l}}^{\mathrm{(a)}}\,(1-w_{\mathrm{a}})\,\Theta_{\mathrm{load}}^{\mathrm{(a)}}.
\]

Mutual softening (“pair annihilation” of rigidity) when both heal rates are driven together:

\[
\Gamma_{\mathrm{h}}^{\mathrm{(a)}} = \Gamma_{\mathrm{h}}\,\xi(w,w_{\mathrm{a}}),
\qquad
\xi\to 1\ \text{when both channels are loaded}.
\]

### 3. Acceleration gate (the selective rule)

Let \(x = g/a_\Psi\). Define a gate function \(G(x)\in[0,1]\):

\[
G(x) = \frac{x^{n}}{1+x^{n}}\qquad(n\geq 2),
\]

so

\[
G\to 0\ (x\ll 1),\qquad G\to 1\ (x\gg 1).
\]

**Gated conjugate weight:**

\[
\boxed{w_{\mathrm{a}} = G(x)\, w.}
\]

Then net weight:

\[
w_{\mathrm{net}} = w - \alpha\, w_{\mathrm{a}} = w\bigl(1 - \alpha\, G(x)\bigr).
\]

| Regime | \(x=g/a_\Psi\) | \(G\) | \(w_{\mathrm{net}}\) |
|--------|----------------|-------|---------------------|
| Deep MOND (LSB outskirts) | \(\ll 1\) | \(\approx 0\) | \(\approx w\) (full residual) |
| Transition | \(\sim 1\) | partial | reduced residual |
| Newtonian (Solar System) | \(\gg 1\) | \(\approx 1\) | \(\approx w(1-\alpha)\) |

For full SS cancellation take \(\alpha=1\Rightarrow w_{\mathrm{net}}\to 0\) when \(x\gg 1\).

### 4. Effect on the weak-field equation

Replace the standard AQUAL source structure by residual-modulated kinetics, schematically:

\[
\nabla\cdot\Bigl[\mu\!\left(\frac{|\nabla\Phi|}{a_\Psi}\right)\nabla\Phi\Bigr]
= 4\pi G\rho_b + 4\pi G\rho_{\mathrm{net}},
\]

or, in the pure modified-gravity dual picture, fold \(w_{\mathrm{net}}\) into an effective IF:

\[
\nu_{\mathrm{eff}}(y;x) = 1 + \bigl(\nu(y)-1\bigr)\,w_{\mathrm{net}}.
\]

Deep MOND (\(w_{\mathrm{net}}\approx 1\)): standard simple \(\nu\).  
Newtonian (\(w_{\mathrm{net}}\approx 0\)): \(\nu_{\mathrm{eff}}\to 1\) \(\Rightarrow\) pure Newtonian / no EFE leakage from residual sector.

### 5. Implied Cassini quadrupole suppression

With \(w_{\mathrm{net}}\to 0\) in the planetary interior, the residual-sourced piece of the exterior-matched tidal field vanishes. The dimensionless \(q\) in

\[
Q_2=-\frac{a_\Psi}{r_M}q(\eta)
\]

is replaced by

\[
q_{\mathrm{eff}}(\eta) = q_{\mathrm{AQUAL}}(\eta)\,(1-\alpha\,\bar G)_{\mathrm{interior}},
\]

where \(\bar G\) is the gate averaged over the matching region. For \(\alpha=1\) and \(\bar G\approx 1\),

\[
q_{\mathrm{eff}}\to 0\quad\Rightarrow\quad Q_2\to 0,
\]

i.e. **Cassini is satisfied by construction** of the gate — pending a full exterior solution that confirms no other multipole channels reopen \(q\).

### 6. Consistency requirements (must not break SPARC)

1. At typical LSB accelerations \(x\ll 1\), \(G\approx 0\) so \(\nu_{\mathrm{eff}}=\nu\) unchanged.  
2. Gate index \(n\) must be high enough that Solar System (\(x\sim 10^{6}\text{--}10^{8}\)) is fully gated, but not so pathological that transition-regime galaxies are distorted without fits.  
3. Live scale \(a_\Psi(z)=cH(z)/\mathcal{R}\) still sets the argument of \(G\) and of \(\nu\).  
4. Gate is a **new function**; it is motivated by anti-cone language but not yet forced by the minimal scalar action.

### 7. Energy-transfer reading

Mutual softening increases ordered flow:

\[
\Gamma_{\mathrm{soft}} \propto w\,w_{\mathrm{a}}\,G(x)\,\Theta_{\mathrm{active}},
\]

draining residual energy into coherent elongation (toward Law-3 eigenvalues) when the gate allows conjugate contact. In the deep-MOND regime conjugate contact is off, so residual can persist and source galactic dynamics.

---

## Part II — BIMOND tensor field theory

### 1. Field content

BIMOND (bimetric MOND) employs two Lorentzian metrics:

\[
g_{\mu\nu},\qquad \hat g_{\mu\nu}.
\]

Matter typically couples to \(g_{\mu\nu}\) only. Each metric has its own Levi-Civita connection \(\Gamma\), \(\hat\Gamma\) and curvature \(R_{\mu\nu}\), \(\hat R_{\mu\nu}\).

### 2. Action structure (schematic)

\[
S = \frac{1}{16\pi G}\int\sqrt{-g}\,R[g]\,d^4x
+ \frac{1}{16\pi G}\int\sqrt{-\hat g}\,\hat R[\hat g]\,d^4x
+ S_{\mathrm{int}}[g,\hat g;a_0]
+ S_{\mathrm{m}}[g,\psi_{\mathrm{m}}].
\]

The interaction \(S_{\mathrm{int}}\) depends on a scalar measure of **relative acceleration / connection difference**, e.g. built from

\[
\Delta^\lambda_{\mu\nu} = \Gamma^\lambda_{\mu\nu}-\hat\Gamma^\lambda_{\mu\nu},
\]

or from the relative acceleration of the two geometries in the nonrelativistic limit,

\[
\mathbf{a}_{\mathrm{rel}} = \nabla\Phi - \nabla\hat\Phi.
\]

A length scale in \(S_{\mathrm{int}}\) sets \(a_0\).

### 3. Nonrelativistic tensor \(\to\) potential limit

\[
g_{00}\approx -(1+2\Phi/c^2),\qquad
\hat g_{00}\approx -(1+2\hat\Phi/c^2).
\]

Interaction becomes a function of \(|\nabla\Phi-\nabla\hat\Phi|/a_0\). Variation yields a coupled system whose relative gradient sector reproduces MOND limits:

- \(|\mathbf{a}_{\mathrm{rel}}|\gg a_0\to\) Newtonian,
- \(|\mathbf{a}_{\mathrm{rel}}|\ll a_0\to\) deep MOND,
- external field enters through boundary values of \(\hat\Phi\).

### 4. Tensor-mode issues

| Issue | Content |
|-------|--------|
| Massive spin-2 | Interaction can give the second metric a mass; GW constraints apply |
| \(c_T\) | Must remain equal to \(c\) for the observed tensor mode (GW170817) |
| Ghosts | Kinetic matrix of the two metrics must be healthy |
| Solar System | Prefer GR-like PPN when relative accelerations are large |

### 5. BIMOND vs gated anti-cone R-field

| Feature | Gated anti-cone R-field | BIMOND |
|---------|-------------------------|--------|
| Geometry | One metric + residual weights | Two metrics |
| EFE control | Gate \(G(g/a_\Psi)\) on conjugate weight | Boundary values of partner potential |
| Extra fields | Weights \(w,w_{\mathrm{a}}\) (internal) | Full second tensor |
| GW risk | Low if metric-coupled scalar-only | Must be engineered carefully |
| Status | Candidate SS fix for simple IF | Contingent heavy upgrade |

**Recommendation:** exhaust gated anti-cone mathematics inside the single-metric residual framework before promoting a second tensor. BIMOND remains available if single-metric lensing/GW structure fails for independent reasons.

---

## Bottom line

**Gated anti-cone math:** net residual weight \(w(1-\alpha G(g/a_\Psi))\) with \(G\to 1\) at high acceleration implements selective softening: Newtonian interiors cancel conjugate residual (Cassini path), deep-MOND exteriors keep full residual (SPARC path). Still an added rule, not yet action-derived.

**BIMOND tensors:** two-metric theory with interaction depending on relative connection/acceleration; viable relativistic MOND geometry with stability and GW costs. Not required to implement the gate; do not escalate to BIMOND solely to pass Cassini if the gate can be written in the residual operator.
