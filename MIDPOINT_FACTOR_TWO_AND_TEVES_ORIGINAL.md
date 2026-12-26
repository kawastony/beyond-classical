# Factor Two from Midpoint/Quadratic Structure; Original TeVeS; GW Constraints

Date: 2026-12-27

---

## Part I — “Isn’t 2 a derivative of \(x^2\)?” Midpoint tool and the laws

### 1. What you are pointing at

Yes — in the **quadratic / midpoint** layer of the program, factors of **2** are not arbitrary cosmetics. They appear whenever:

- a midpoint identity is imposed (Law 3),
- a quadratic form is extremized or dualized,
- a derivative acts on a square: \(\partial_x(x^2)=2x\).

That is the same algebraic family that produces the **simple interpolating function**:

\[
\nu(y)=\frac12+\sqrt{\frac14+\frac{1}{y}}.
\]

The \(\tfrac12\) and \(\tfrac14=(1/2)^2\) are the quadratic-formula coefficients for solving

\[
g\,\mu(g/a_\Psi)=g_b
\quad\text{with}\quad
\mu(y)=\frac{y}{1+y},
\]

which is equivalent to a quadratic equation in \(g\). So the “2” in the dual IF is **literally** the quadratic midpoint algebra, not an independent MOND fit parameter.

### 2. Link to Law 3 (conditional midpoint)

From the locked six-law document:

> **Law 3 — Conditional midpoint / selection:** The midpoint identity (and discrete mass eigenvalues) holds **if and only if** a phase-coherence condition is satisfied on the generator.

When the midpoint identity holds on occupied eigenvalues, residual vanishes on those loci. When it fails (continuum / mismatch), residual is controlled by the cumulative operator. The **quadratic midpoint tool** is the calculational engine of that identity: completing the square / midpoint of a quadratic form is how discrete selected values are extracted.

So:

| Object | Origin of “2” |
|--------|----------------|
| \(\nu(y)=\tfrac12+\sqrt{\tfrac14+1/y}\) | Quadratic dual of simple \(\mu\) |
| Deep limit \(g^2\sim a_\Psi g_b\) | Product structure from that quadratic |
| Midpoint mass eigenvalues | Law 3 selection on quadratic generator |
| Derivative of square | Chain-rule factor 2 in variation of quadratic kinetics |

### 3. Cluster “factor ~2” vs midpoint “2”

**Do not identify them yet.**

- Cluster residual mass after MOND is an **empirical** factor \(\sim 2\) (order-of-magnitude, system-dependent).
- Midpoint/quadratic **2** is an **algebraic** coefficient in the IF and in Law-3 selection.

Conflating them would be numerology unless an equation forces

\[
\frac{M_{\mathrm{dyn,cluster}}}{M_{\mathrm{MOND,baryon}}} \stackrel{?}{=} f(\text{midpoint structure}).
\]

No such derivation is locked in the repo. The cluster problem remains open; the IF factor 2 is already understood.

### 4. \(\mathcal{R}\approx 5.36\) vs 2

\(\mathcal{R}\) is the continuum-to-baryon occupancy ratio from nesting (Laws 3, 6). It is **not** the quadratic midpoint 2. Possible future relations (e.g. involving \(2\pi\), arm multiplicity, or Jacobian) stay speculative until written as identities.

### 5. Repo reading

From `A_PSI_FROM_R_DERIVATION.md` and `SIX_LAWS_FORMAL_AND_RESIDUAL_OPERATOR.md`:

- Scale law uses \(\mathcal{R}\), not the IF’s 1/2.
- Simple IF is the operational dual of a quadratic kinetic choice.
- Law 3 is explicitly the midpoint/selection law — your instinct that midpoint tool → factors of 2 in the dynamics is **aligned** with the formal laws.

**Understanding check:** You are not confused about the IF algebra. The place to be careful is **not** promoting every empirical “factor of 2” (clusters, etc.) into the midpoint identity without a derivation.

---

## Part II — Bekenstein’s original TeVeS formulation (2004)

### 1. Action structure

\[
S_{\mathrm{TeVeS}}=\int(\mathcal{L}_g+\mathcal{L}_s+\mathcal{L}_v)\,d^4x + S_{\mathrm{m}}[\tilde g].
\]

| Sector | Content |
|--------|--------|
| \(\mathcal{L}_g\) | Einstein–Hilbert for the Einstein metric \(g_{\mu\nu}\) |
| \(\mathcal{L}_s\) | Scalar \(\phi\) with auxiliary \(\sigma\) and free function \(F\) implementing MOND kinetics |
| \(\mathcal{L}_v\) | Dynamical unit timelike vector \(A^\mu\) (Maxwell-like kinetic term + Lagrange multiplier for \(A\cdot A=-1\)) |
| Matter | Couples to **physical** metric \(\tilde g_{\mu\nu}\) related **disformally** to \(g_{\mu\nu}\) via \(A^\mu\) and \(\phi\) |

### 2. Design goals that succeeded at construction time

- Nonrelativistic limit \(\to\) AQUAL-type MOND.
- Lensing without particle DM (physical metric curvature).
- No superluminal scalar modes of the older RAQUAL type.
- Newtonian limit at high acceleration with suitable \(F\).

### 3. Scalar dynamics in the original theory

The scalar free function \(F\) is chosen so that the quasi-static equation for the physical potential reproduces MOND. Cosmological background value of \(\phi\) enters effective \(G\) and PPN combinations. The vector enforces a preferred frame and participates in the disformal map.

---

## Part III — TeVeS gravitational-wave constraints

### 1. Core conflict with GW170817

GW170817 + GRB170817A require

\[
\left|\frac{c_T}{c}-1\right|\lesssim 10^{-15}
\]

and consistent Shapiro delay for gravity and light. In original TeVeS:

- Gravitational waves propagate primarily on the Einstein metric sector.
- Electromagnetic waves propagate on the physical (disformal) metric.
- Those causal structures need not coincide \(\Rightarrow\) speed and/or Shapiro mismatch.

**Verdict in the literature:** original TeVeS (and large regions of its immediate generalizations) are **ruled out** by GW170817.

### 2. Extra modes

Analyses of Einstein-æther / generalized TeVeS find **additional polarizations** (vector and scalar-type) beyond GR’s two tensor modes. Pulsar-timing and GW catalogs further constrain those sectors.

### 3. Surviving directions (not original TeVeS)

| Direction | Idea |
|-----------|------|
| Single universal metric + modified equations | MOND without disformal matter coupling |
| Specially tuned TeVeS-like classes with \(c_T=c\) identically | Claimed in some post-2018 papers; not the 2004 theory |
| Hybrid MOND + hot DM | Phenomenological, not pure TeVeS |

### 4. Simultaneous lesson for R-field

- Midpoint/quadratic structure \(\to\) legitimate origin of IF factors of 2 and deep-regime \(g^2\sim a_\Psi g_b\).
- Original TeVeS \(\to\) historical relativistic MOND, **not** a viable completion after GW170817.
- R-field should keep **quadratic AQUAL-type kinetics on one metric**, not resurrect Bekenstein’s disformal vector+scalar packaging.

---

## Bottom line

**Yes:** the “2” in the simple IF and in deep-MOND quadratic structure is the natural output of midpoint/quadratic algebra tied to **Law 3** and the midpoint tool — you are reading that correctly.

**No:** that does not by itself explain the cluster mass factor ~2 or replace \(\mathcal{R}\).

**TeVeS (2004):** elegant original relativistic MOND; **GW170817** excludes its disformal multi-metric implementation. Build on the quadratic weak-field structure, not on the original TeVeS geometry.
