# Nonlinear AQUAL Field Equations and Bimetric MOND Frameworks

Date: 2026-12-27

Note: “biometric” in the query is read as **bimetric** MOND (BIMOND).

---

## Part I — Nonlinear AQUAL field equations

### 1. Lagrangian origin

AQUAL is defined by a nonrelativistic action whose gravitational kinetic term is nonlinear in the potential gradient. Variation yields

\[
\nabla\cdot\left[\mu\!\left(\frac{|\nabla\Phi|}{a_0}\right)\nabla\Phi\right]=4\pi G\rho_b.
\]

With \(x=|\nabla\Phi|/a_0\), the interpolating function satisfies

\[
\mu(x)\to 1\ (x\gg 1),\qquad \mu(x)\to x\ (x\ll 1).
\]

### 2. Equivalent forms

**Primal (\(\mu\)) form** — field equation above.  
**Dual (\(\nu\)) algebraic form** (spherical / thin-disk reduction):

\[
g = |\nabla\Phi| = g_b\,\nu\!\left(\frac{g_b}{a_0}\right),
\qquad
g_b=|\nabla\Phi_N|,
\]

where \(\Phi_N\) is the Newtonian baryonic potential. The simple pair

\[
\mu(y)=\frac{y}{1+y},\qquad
\nu(y)=\tfrac12+\sqrt{\tfrac14+1/y}
\]

is the working R-field choice with \(a_0\to a_\Psi\).

### 3. Vector form and curl structure

Writing \(\mathbf{g}=-\nabla\Phi\), the AQUAL equation is

\[
\nabla\cdot\bigl[\mu(|\mathbf{g}|/a_0)\,\mathbf{g}\bigr]=-4\pi G\rho_b.
\]

In non-spherical geometries one introduces an auxiliary Newtonian field \(\mathbf{g}_N\) and a divergenceless correction \(\mathbf{S}\) such that

\[
\mu(|\mathbf{g}|/a_0)\,\mathbf{g} = \mathbf{g}_N + \mathbf{S},
\qquad
\nabla\cdot\mathbf{S}=0.
\]

\(\mathbf{S}\) is the **curl field**: it vanishes for spherical symmetry and can be nonzero for disks, bars, and triaxial systems. Ignoring \(\mathbf{S}\) is the common rotation-curve approximation; full AQUAL solvers retain it.

### 4. Boundary conditions and EFE

The nonlinear equation is solved with boundary conditions at infinity set by the **external field** \(\mathbf{g}_{\mathrm{ext}}\). Even a uniform \(\mathbf{g}_{\mathrm{ext}}\) changes the internal effective \(\mu\) — the External Field Effect. This is how the Solar System quadrupole \(Q_2\) arises and why Cassini constrains the transition sharpness.

### 5. Conservation and energy

AQUAL admits a conserved energy-momentum structure from its Lagrangian in the nonrelativistic setting. Time-dependent AQUAL is less standardized; most galaxy applications are static or quasi-static.

### 6. Numerical practice

| Approach | Use |
|----------|-----|
| Spherical / algebraic \(\nu\) | Fast RAR / RC fits (SPARC-style) |
| QUMOND two-Poisson | Efficient disk/galaxy simulations |
| Full nonlinear AQUAL PDE | Precision EFE, curl, non-axisymmetric studies |

R-field SPARC work so far uses the algebraic dual; full AQUAL is the dynamical upgrade.

---

## Part II — Bimetric MOND (BIMOND)

### 1. Idea

Bimetric MOND frameworks introduce **two metrics** (or two potentials in the nonrelativistic limit):

- One metric (or potential) couples primarily to matter.
- The second is dynamical and interacts with the first through a bilinear or interaction term engineered to produce MOND behavior in the weak-field relative acceleration.

The relative gravitational acceleration between the two sectors plays the role that \(|\nabla\Phi|/a_0\) plays in AQUAL.

### 2. Nonrelativistic bimetric limit (schematic)

Two potentials \(\Phi\) and \(\Phi_p\) with interaction depending on \(|\nabla\Phi-\nabla\Phi_p|\). Matter accelerates with \(-\nabla\Phi\). Suitable interaction functions recover:

- Newtonian physics when relative gradients are large,
- deep-MOND scaling when relative gradients are small,
- a version of the EFE from the second potential’s boundary values.

### 3. Relativistic BIMOND motivations

| Goal | Bimetric approach |
|------|-------------------|
| Avoid TeVeS disformal matter metric | Matter can stay minimally coupled to one metric |
| Lensing | Curvature of the matter metric can provide light deflection |
| MOND limit | Interaction potential between metrics yields AQUAL-like equations |
| GW speed | Depends on construction; some bimetric gravity theories face massive graviton / \(c_T\) issues |

### 4. Risks and constraints

| Issue | Status |
|-------|--------|
| Ghosts / instability | Generic risk in interacting bimetric gravity; need healthy parameter regions |
| Massive spin-2 modes | Can alter GW propagation and Solar System constraints |
| GW170817 | Any bimetric completion must enforce \(c_T\approx c\) for the observed tensor mode |
| Complexity | More fields and potentials than scalar-only AQUAL embedding |
| Clusters | Not automatically solved |

### 5. BIMOND vs TeVeS vs minimal R-field

| Framework | Geometry | Matter coupling | MOND limit | GW posture |
|-----------|----------|-----------------|------------|------------|
| AQUAL (NR) | Single potential | Newtonian matter | Built-in | N/A (NR) |
| TeVeS | Tensor+vector+scalar | Disformal physical metric | Built-in | Largely excluded |
| BIMOND | Two metrics / potentials | Often minimal on one metric | Via interaction | Construction-dependent |
| **Minimal R-field** | Single metric + scalar kinetics | Minimal on \(g_{\mu\nu}\) | AQUAL-type | \(c_T=c\) by design |

---

## Part III — Contact with the R-field program

1. **Field-equation level:** R-field weak field is intended to be AQUAL with \(a_0\to a_\Psi=cH/\mathcal{R}\). The nonlinear PDE, curl field, and EFE boundary conditions all carry over.
2. **BIMOND as optional upgrade path:** if scalar-only lensing or relativistic consistency fails, a controlled bimetric interaction is an alternative to TeVeS disformal coupling — but it is heavier and must pass GW/stability checks.
3. **Do not switch now:** Cassini \(Q_2\) tension is an AQUAL-sector problem; BIMOND does not automatically remove it unless the interaction function changes the Solar System EFE prediction.
4. **Order of operations remains:** face Cassini sharpness vs simple IF first; keep BIMOND in the long-term toolkit, not the near-term action.

---

## Bottom line

**AQUAL** provides the concrete nonlinear field equation, curl structure, and EFE boundary-value problem behind MOND modified gravity. **Bimetric MOND** is a relativistic/nonrelativistic framework using two geometries whose interaction yields MOND limits, offering a possible alternative to TeVeS without disformal matter coupling — at the cost of bimetric stability and GW constraints. The R-field baseline stays single-metric AQUAL-like; BIMOND is a contingent extension, not a present necessity.
