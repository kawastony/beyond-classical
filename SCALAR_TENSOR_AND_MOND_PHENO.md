# Scalar–Tensor Gravity Implications and MOND Phenomenological Models

Date: 2026-12-26

Context: R-field program with live clock \(a_\Psi=c H/\mathcal{R}\) and scalar-led GW-safer action sketch.

---

## Part I — Scalar–tensor gravity: structure and implications

### 1. What scalar–tensor theories are

Beyond Einstein–Hilbert, a dynamical scalar \(\phi\) couples to curvature and/or matter:

\[
S = \int d^4x\sqrt{-g}\left[
  \frac{1}{16\pi G}\bigl(F(\phi)R - Z(\phi)(\partial\phi)^2 - 2U(\phi)\bigr)
  + \mathcal{L}_{\mathrm{m}}[A^2(\phi)g_{\mu\nu},\psi_{\mathrm{m}}]
\right].
\]

| Ingredient | Role |
|------------|------|
| \(F(\phi)\) | Nonminimal curvature coupling (Brans–Dicke-like if \(F\propto\phi\)) |
| \(Z(\phi)\) | Scalar kinetic normalization |
| \(U(\phi)\) | Potential (mass, tracking, DE-like vacuum) |
| \(A(\phi)\) | Conformal matter coupling (Jordan vs Einstein frame) |

**Jordan frame:** matter sees metric \(\tilde g = A^2(\phi)g\).  
**Einstein frame:** curvature term canonical; matter may feel a fifth force via \(A(\phi)\).

### 2. Classic constraints

| Probe | Implication |
|-------|-------------|
| Solar-system PPN | \(|\gamma-1|\ll 1\) \(\Rightarrow\) strong constraints on massless Brans–Dicke \(\omega\) |
| Binary pulsars | Extra scalar dipole radiation restricted |
| GW170817 | \(c_T\approx c\); conformal scalar–tensor typically safe for tensors; disformal / vector extensions riskier |
| Equivalence principle | Composition-dependent couplings tightly bounded; universal coupling preferred |
| Cosmology | Scalar can drive inflation or DE; must pass CMB + structure constraints |

### 3. Implications for the R-field program

| R-field need | Scalar–tensor resource |
|--------------|------------------------|
| Geometric response without particle DM | Scalar as carrier of residual / mismatch response |
| Live scale \(a_\Psi\propto H\) | Scalar effective mass or kinetic scale tied to background \(H\) (EFT on FLRW) |
| Bookkeeping \(\rho_b(1+\mathcal{R})\) | Nonminimal or trace coupling with strength \(\mathcal{R}\) |
| GW safety | Stay in conformal scalar–tensor sector first; avoid TeVeS-like disformal matter metric until required |
| EP | Couple universally to phase measure / baryonic stress, not to composition labels |

**Caution:** Ordinary Brans–Dicke does **not** produce MOND. MOND-like weak-field limits need **nonlinear kinetics** (AQUAL-type) or carefully engineered free functions — standard linear scalar–tensor is not enough.

### 4. Screening and why it matters

Scalar–tensor models often invoke screening (chameleon, Vainshtein, symmetron) so solar-system tests pass while cosmology or galaxies see modifications. MOND-like theories instead use an **acceleration threshold**: modification on when \(g\lesssim a_\Psi\). That is a different logic from density-dependent chameleon screening, though both aim to hide effects in the Solar System.

R-field gate \(g\lesssim a_\Psi(z)\) is acceleration-based (MOND-like), not density-chameleon by default.

---

## Part II — MOND phenomenological models

### 1. Core phenomenology (model-independent targets)

| Relation | Content |
|----------|---------|
| **RAR** | \(g_{\mathrm{obs}} = \nu(g_b/a_0)\,g_b\) with small scatter |
| **BTFR** | \(M_b \propto V^4\) (deep-regime expectation) |
| **Newtonian limit** | \(g\to g_b\) for \(g_b\gg a_0\) |
| **Deep limit** | \(g\to\sqrt{a_0 g_b}\) for \(g_b\ll a_0\) |
| **EFE** | External field can suppress internal deep-regime behavior |

### 2. Interpolating-function zoo (nonrelativistic)

| Name | \(\mu(x)\) or \(\nu(y)\) | Notes |
|------|------------------------|-------|
| **Simple** | \(\nu(y)=\tfrac12+\sqrt{\tfrac14+1/y}\) | Analytic; used in our R-field working IF |
| **Standard** | \(\mu(x)=x/\sqrt{1+x^2}\) | Classic |
| **RAR fit (McGaugh–Lelli)** | Empirical log form fitted to SPARC | Data-driven, not derived |
| **Exponential / sharp** | Rapid transition | Stronger solar-system suppression |
| **Family with free transition sharpness** | Extra parameter | Fits RAR + SS quadrupole tension discussions |

Shape differences matter at the transition; deep and Newtonian ends are shared.

### 3. Nonrelativistic field models

| Model | Equation | Role |
|-------|----------|------|
| **AQUAL** | \(\nabla\cdot[\mu(|\nabla\Phi|/a_0)\nabla\Phi]=4\pi G\rho_b\) | Nonlinear Poisson; MOND field theory |
| **QUMOND** | Two-potential quasi-linear scheme | Easier numerics; same limits |
| **QUMOND + EFE** | Boundary conditions encode external field | Galaxy morphology / satellite tests |

### 4. Relativistic phenomenological extensions

| Model | Content |
|-------|---------|
| **TeVeS** | Tensor + vector + scalar; MOND limit; lensing; GW-constrained |
| **Generalized TeVeS / æther-MOND** | Improved vector sector |
| **BIMOND / bimetric MOND** | Two metrics | Alternative relativistic route |
| **RelMOND / other covariantizations** | Various actions engineered for MOND IF + cosmology |
| **Evolving-\(a_0\) MOND** | \(a_0(z)=A(1+z)^\gamma\) or \(\propto H(z)\) | Data-driven after MUSE-DARK |

### 5. Where phenomenology stands after MUSE-DARK

| Assumption | Pressure from data |
|------------|---------------------|
| Fixed universal \(a_0\) | Strongly challenged at intermediate \(z\) |
| \(a_0\propto H(z)\) | Preferred among one-parameter evolution laws (Alcock) |
| \(a_0\propto (1+z)^{3/2}\) | Disfavored vs MUSE bins |
| Pure IF shape debates | Still secondary to scale evolution |

R-field uses the **simple IF shape** as working form and claims the **scale law** \(a_\Psi=cH/\mathcal{R}\) as the structural prediction.

---

## Part III — Cross-implications

### Scalar–tensor \(\to\) R-field

- Provides the safe relativistic home for a scalar residual field.
- Forces clarity on Jordan vs Einstein frame and matter coupling.
- Demands screening or acceleration-gating compatible with PPN.

### MOND pheno \(\to\) R-field

- Supplies the IF target and RAR/BTFR checklist.
- Evolving-\(a_0\) phenomenology is the empirical lane R-field already occupies via H1.
- EFE and cluster failures of vanilla MOND remain open problems for any geometric residual theory.

### R-field distinctives

| Feature | Typical MOND pheno | R-field |
|---------|-------------------|--------|
| Scale origin | Empirical \(a_0\) or hand-set \(a_0(z)\) | \(cH/\mathcal{R}\) from clock + residual ratio |
| Cosmological density | Often separate | \(\rho_b(1+\mathcal{R})\) bookkeeping |
| Ontology | Modified inertia/gravity | Geometric residual response / R-field |
| Live clock | Optional extension | Default after MUSE |

---

## Part IV — Practical checklist

1. Keep scalar-led action (conformal, AQUAL kinetics, scale \(=cH_{\mathrm{bg}}/\mathcal{R}\)).  
2. Treat MOND IF zoo as **targets for the weak-field limit**, not competing ontologies.  
3. Use evolving-\(a_0\) phenomenology as the **observational arena**; R-field proposes the coefficient.  
4. Defer TeVeS-like vectors until lensing/PPN demand them.  
5. Track EFE and cluster data as the hardest MOND-sector challenges any R-field completion must eventually face.

**Bottom line:** Scalar–tensor theory is the natural relativistic scaffold for the R-field; MOND phenomenological models define the galactic targets and, after MUSE-DARK, the evolving-scale arena. The R-field contribution is a **derived scale law** tied to \(\mathcal{R}\), not a new interpolating-function brand.
