# AQUAL Nonlinear Dynamics and MOND Phenomenological Models

Date: 2026-12-27

Context: minimal R-field action reduces to AQUAL-type weak-field dynamics with scale \(a_\Psi=c H/\mathcal{R}\).

---

## Part I — AQUAL nonlinear dynamics

### 1. Definition

AQUAL (AQUAdratic Lagrangian; Bekenstein & Milgrom 1984) is the leading nonrelativistic field formulation of modified gravity MOND. The gravitational potential \(\Phi\) obeys

\[
\nabla\cdot\left[\mu\!\left(\frac{|\nabla\Phi|}{a_0}\right)\nabla\Phi\right]=4\pi G\rho_b,
\]

from varying a Lagrangian whose kinetic term is nonlinear in \(|\nabla\Phi|\).

### 2. Structure of the nonlinearity

| Regime | \(\mu(x)\) | Equation |
|--------|-----------|----------|
| Newtonian (\(x\gg 1\)) | \(\mu\to 1\) | \(\nabla^2\Phi=4\pi G\rho_b\) |
| Deep MOND (\(x\ll 1\)) | \(\mu\to x\) | \(\nabla\cdot(|\nabla\Phi|\nabla\Phi)\propto a_0\,4\pi G\rho_b\) |

Deep-regime algebraic consequence for spherical systems:

\[
g\,\mu(g/a_0)=g_b
\quad\Rightarrow\quad
g\approx\sqrt{a_0 g_b}\quad(g\ll a_0).
\]

### 3. Dual (\(\nu\)) form used in fits

Often one works with the inverse relation

\[
g = g_b\,\nu\!\left(\frac{g_b}{a_0}\right),
\]

where \(\nu\) is dual to \(\mu\). The **simple** pair used in the R-field working model is

\[
\mu(y)=\frac{y}{1+y},
\qquad
\nu(y)=\tfrac12+\sqrt{\tfrac14+\frac{1}{y}}.
\]

### 4. Nonlinear dynamical features unique to AQUAL

| Feature | Content |
|---------|--------|
| **Nonlinearity** | Superposition fails: two mass distributions do not produce the sum of their isolated fields |
| **External Field Effect (EFE)** | A uniform external field changes the internal effective \(\mu\); satellites and wide binaries feel the host |
| **Curl field** | The AQUAL acceleration is not always a pure gradient of a Newtonian-like potential in non-spherical geometries; a divergenceless correction appears |
| **Boundary-value sensitivity** | Solutions depend on asymptotic external field, not only on enclosed mass |
| **No thin-shell theorem** | Unlike Newtonian gravity, external multipoles are not fully screened by spherical shells |

### 5. QUMOND comparison

QUMOND (quasi-linear MOND) solves a Newtonian Poisson equation for an auxiliary density built from \(\nu\), then a second Poisson solve. Same spherical limits as AQUAL; different curl structure and numerics. Often preferred for galaxy simulations; Solar System EFE analyses exist for both.

### 6. Solar System consequence (recap)

Galactic external field + nonlinear \(\mu\) \(\Rightarrow\) Solar System **quadrupole**. Cassini bounds force sharp transitions; gradual simple IF preferred by RAR is pressured. This is the main local dynamical tension for AQUAL-type R-field kinetics.

---

## Part II — MOND phenomenological models

### 1. Phenomenology vs field theory

| Layer | Role |
|-------|------|
| **Phenomenological MOND** | Algebraic \(g=g_b\nu(g_b/a_0)\) applied radius-by-radius on rotation curves |
| **AQUAL / QUMOND** | Field equations; needed for non-spherical systems, lensing proxies, EFE, time-dependent problems |
| **Relativistic completions** | TeVeS, BIMOND, etc.; cosmology + lensing + GW |

R-field SPARC tests so far use the **phenomenological** dual form (spherical/disk approximation). Full AQUAL numerics are the upgrade path for non-axisymmetric and EFE-critical systems.

### 2. Interpolating-function phenomenology

| Family | Behavior |
|--------|----------|
| Simple | Gradual; good RAR; weak SS shielding |
| Standard \(\mu=x/\sqrt{1+x^2}\) | Classic; intermediate |
| Sharp / high-\(n\) | SS-friendly; can degrade RAR fit |
| Empirical SPARC log form | Data-driven; not derived from a Lagrangian |

### 3. Scaling relations (phenomenological targets)

| Relation | MOND expectation |
|----------|------------------|
| RAR | Tight \(g\leftrightarrow g_b\) with scale \(a_0\) |
| BTFR | \(M_b\propto V^4\) in deep regime |
| Faber–Jackson (pressure systems) | Analogous \(\sigma^4\) scaling |
| Surface-density threshold | \(\Sigma_\dagger\sim a_0/G\) marks dynamics transition |

### 4. EFE phenomenology

- Isolated dwarfs vs dwarfs in strong host fields should differ if EFE is real.
- Observational status remains debated (selection, tides, feedback).
- Any R-field completion that inherits AQUAL kinetics inherits this prediction.

### 5. Clusters and groups

Vanilla MOND / AQUAL underpredicts cluster dynamical mass even with EFE. Phenomenological fixes: additional sterile neutrinos, hybrid DM+MOND, or modified relativistic sectors. This is **not** solved by choosing a different IF alone.

### 6. Evolving-\(a_0\) phenomenology

Post MUSE-DARK: many analyses allow \(a_0(z)\). Algebraic MOND then becomes

\[
g=g_b\,\nu\!\left(\frac{g_b}{a_0(z)}\right).
\]

R-field supplies a specific law \(a_0(z)\to a_\Psi(z)=c H(z)/\mathcal{R}\) rather than a free \(\gamma\) in \((1+z)^\gamma\).

---

## Part III — Contact with the R-field program

| R-field element | AQUAL / MOND pheno contact |
|-----------------|----------------------------|
| Weak-field equation | AQUAL with \(a_0\to a_\Psi\) |
| Working IF | Simple \(\nu\) from chosen \(\mu\) |
| Live clock | Replaces fixed \(a_0\) by \(a_\Psi(z)\) |
| SPARC tests so far | Phenomenological spherical dual form |
| Next dynamical upgrade | Full AQUAL solver + EFE boundary conditions |
| SS gate | Same Cassini quadrupole problem as AQUAL |
| Clusters | Same residual-mass problem unless extended |

### Practical order

1. Keep phenomenological simple IF + live \(a_\Psi\) for population RAR/BTFR tests.  
2. Quantify Cassini quadrupole for this IF + local \(g_{\mathrm{ext}}\).  
3. Only if galaxies + SS can be co-satisfied, invest in full AQUAL numerics and relativistic embedding.  
4. Treat cluster residual mass as a later, likely extension-requiring problem.

---

## Bottom line

AQUAL supplies the nonlinear field dynamics behind MOND phenomenology: non-superposition, EFE, curl structure, and the deep-regime \(\sqrt{a_0 g_b}\) law. Phenomenological models are the rotation-curve engine; AQUAL is the consistent nonrelativistic field theory. The R-field minimal action is built to recover AQUAL with a **derived live scale**. Its near-term risks are exactly AQUAL’s: Cassini quadrupole vs gradual IF, and clusters. Its near-term strength is a fixed \(\mathcal{R}\)-tied evolving scale already aligned with intermediate-\(z\) RAR trends.
