# Cassini Quadrupole Derivation and BIMOND Geometry

Date: 2026-12-28

---

## Part I — Deriving the Solar System EFE quadrupole (AQUAL)

### 1. Setup

AQUAL field equation:

\[
\nabla\cdot\left[\mu\!\left(\frac{|\nabla\Phi|}{a_\Psi}\right)\nabla\Phi\right]=4\pi G\rho.
\]

Solar System interior: Newtonian accelerations \(\gg a_\Psi\), but embedded in a nearly uniform Galactic external field

\[
\mathbf{g}_{\mathrm{ext}},\qquad g_{\mathrm{ext}}\sim (1.8\text{--}2.3)\times 10^{-10}\,\mathrm{m\,s^{-2}}\sim O(a_\Psi).
\]

The external field breaks spherical symmetry and sources multipoles in the interior potential.

### 2. Weak interior perturbation about the external field

Write

\[
\nabla\Phi = \mathbf{g}_{\mathrm{ext}} + \nabla\phi,
\]

with \(|\nabla\phi|\ll g_{\mathrm{ext}}\) near the Sun on planetary scales relative to the variation of the external field (uniform-\(g_{\mathrm{ext}}\) approximation).

Linearizing AQUAL in the interior about a background where \(\mu\) is set by \(g_{\mathrm{ext}}\) yields an anisotropic effective Poisson equation. The leading Solar System observable beyond Newtonian is a **quadrupolar** tidal field aligned with \(\hat{\mathbf{s}}=\mathbf{g}_{\mathrm{ext}}/g_{\mathrm{ext}}\) (toward the Galactic Center).

### 3. Quadrupole parameter \(Q_2\)

The anomalous potential is parametrized as

\[
\delta\Phi_Q = \frac{1}{2}Q_2\,(\mathbf{r}\cdot\hat{\mathbf{s}})^2 + \cdots
\]

(with trace adjustments depending on convention), so dimensions of \(Q_2\) are \(\mathrm{s^{-2}}\).

**Scaling structure (AQUAL literature):**

\[
Q_2 \sim -\kappa_\mu\,\frac{a_\Psi}{r_M}\,f\!\left(\frac{g_{\mathrm{ext}}}{a_\Psi}\right),
\]

where

\[
r_M = \sqrt{\frac{GM_\odot}{a_\Psi}}
\]

is the MOND transition radius of the Sun, and \(\kappa_\mu\) depends on the **shape** of \(\mu\) (sharpness of the transition). For the simple IF, \(f\) is O(1) when \(g_{\mathrm{ext}}\sim a_\Psi\).

### 4. Numbers for the R-field working scale

\[
a_\Psi = \frac{c H_0}{\mathcal{R}}\approx 1.27\times 10^{-10}\,\mathrm{m\,s^{-2}},
\qquad
r_M \approx 6.8\times 10^3\,\mathrm{AU}.
\]

\[
\frac{g_{\mathrm{ext}}}{a_\Psi}\approx 1.5\text{--}1.9.
\]

**Observational anchor (Park et al. 2026):**

\[
Q_2 = (1.6\pm 1.8)\times 10^{-27}\,\mathrm{s^{-2}}\quad(1\sigma),
\]

consistent with zero.

**Theoretical expectation for gradual (simple) IF:**
published AQUAL/QUMOND evaluations for gradual transitions typically produce

\[
|Q_2| \sim 10^{-26}\,\mathrm{s^{-2}}
\]

(order of magnitude), i.e. several times above the Cassini ceiling unless the IF is sharpened.

### 5. What a full derivation must still compute

To promote the order-of-magnitude tension to a precise R-field number:

1. Fix \(\mu\) (simple) and \(a_\Psi\).
2. Solve AQUAL (or QUMOND) for Sun + uniform \(g_{\mathrm{ext}}\).
3. Extract the interior quadrupole coefficient along \(\hat{\mathbf{s}}\).
4. Compare to \((1.6\pm 1.8)\times 10^{-27}\,\mathrm{s^{-2}}\).

That is a numerical PDE boundary-value problem, not a one-line algebra. Until it is run, the program status remains:

> **Simple IF + live \(a_\Psi\) is in the same Cassini tension class as gradual MOND.**

### 6. Escape routes (ordered)

| Route | Effect |
|-------|--------|
| Sharpen \(\mu\) (high transition index) | Can pass Cassini; tends to hurt SPARC RAR |
| Suppress EFE via residual phase structure | Speculative within R-field; not derived |
| Hybrid / non AQUAL embedding | Changes the problem definition |
| Accept tension and treat model as galactic-only effective | Narrows the claim |

---

## Part II — BIMOND geometry

### 1. Geometric idea

**Bimetric MOND (BIMOND)** uses two metrics, \(g_{\mu\nu}\) and \(\hat g_{\mu\nu}\) (or two potentials in the NR limit). Matter couples to one metric; the interaction between the two geometries depends on relative accelerations / relative Christoffel structure and is engineered so that the relative acceleration obeys a MOND-like law.

### 2. Nonrelativistic geometry

Two potentials \(\Phi\), \(\hat\Phi\):

- Matter acceleration: \(-\nabla\Phi\).
- Interaction Lagrangian density depends on \(|\nabla\Phi-\nabla\hat\Phi|/a_0\).
- Limits:
  - large relative gradient \(\to\) Newtonian,
  - small relative gradient \(\to\) deep MOND,
  - external field enters through boundary values of the partner potential.

### 3. Relativistic geometry

| Element | Role |
|---------|------|
| Two metrics | Each with its own curvature |
| Interaction potential | Function of a scalar built from the difference of connections or relative accelerations |
| Matter sector | Typically minimal on one metric (avoids TeVeS-style disformal matter map) |
| Length scale | Sets \(a_0\) |

### 4. Possible advantages vs TeVeS

| Issue | BIMOND intent |
|-------|----------------|
| Disformal matter metric | Can be avoided |
| Lensing | Curvature of the matter metric can provide light deflection |
| Preferred-frame vector | Not required in the same way as TeVeS |

### 5. Costs and open problems

| Issue | Content |
|-------|--------|
| Ghosts / stability | Interacting bimetric theories need healthy kinetic regions |
| Massive spin-2 | Can affect GW speed and Solar System constraints |
| GW170817 | Must still enforce \(c_T\approx c\) for the observed mode |
| Cassini EFE | Not automatically solved; depends on the interaction function |
| Complexity | Heavier than scalar-only AQUAL embedding |

### 6. R-field decision rule

BIMOND is a **contingent geometry upgrade**, not a present requirement.

Escalate to bimetric structure only if:

1. scalar-only AQUAL-like kinetics fail a defined test (e.g. lensing), **and**
2. a controlled BIMOND interaction can pass GW/stability, **and**
3. Cassini / SPARC are already under control or improved by the same interaction.

Until then, geometry stays: **one metric + nonlinear scalar kinetics + live \(a_\Psi\)**.

---

## Bottom line

**Cassini quadrupole:** derived as the EFE-induced anisotropic tidal response of AQUAL about \(g_{\mathrm{ext}}\); parametrized by \(Q_2\). For simple IF + \(a_\Psi=cH_0/\mathcal{R}\), order-of-magnitude expectations remain **above** the 2026 Cassini bound — precise PDE extraction still pending, tension class unchanged.

**BIMOND:** two-metric geometry aimed at MOND without TeVeS disformal matter coupling; viable long-term option with its own stability/GW costs. Not the next step while the single-metric Cassini gate is open.
