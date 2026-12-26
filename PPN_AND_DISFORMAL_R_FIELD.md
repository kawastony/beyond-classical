# PPN Parameters for Minimal R-Field and Disformal Coupling Effects

Date: 2026-12-27

Model under test: minimal scalar-only R-field action with AQUAL-type kinetics, scale \(a_\Psi=c H_{\mathrm{bg}}/\mathcal{R}\), matter on the Einstein-frame metric (no disformal term at baseline).

---

## Part I — PPN structure of the minimal (conformal / metric-matter) model

### 1. Standard PPN dictionary (relevant subset)

| Parameter | GR value | Meaning |
|-----------|----------|--------|
| \(\gamma\) | 1 | Spatial curvature per unit mass; light deflection, Shapiro delay |
| \(\beta\) | 1 | Nonlinearity of superposition of gravity |
| \(\alpha_{1,2,3}\) | 0 | Preferred-frame effects |
| \(\xi\) | 0 | Preferred-location effects |
| \(\zeta_{1,2,3,4}\) | 0 | Conservation-law violations |

Cassini bound (Shapiro): \(\gamma-1=(2.1\pm 2.3)\times 10^{-5}\).

### 2. High-acceleration Solar System regime

Inside the planets’ orbits, accelerations \(\gg a_\Psi\) (\(a_\Psi\sim 10^{-10}\,\mathrm{m\,s^{-2}}\); Earth orbit \(g_\odot\sim 6\times 10^{-3}\,\mathrm{m\,s^{-2}}\)). In that regime:

\[
\mu\!\left(\frac{|\nabla\Phi|}{a_\Psi}\right)\to 1,
\]

so the field equation collapses to

\[
\nabla^2\Phi = 4\pi G\rho_b
\]

**plus** possible residual corrections from:

1. the approach of \(\mu\) to 1 (transition tail),
2. the **External Field Effect** (Galactic field \(g_{\mathrm{ext}}\sim 2\times 10^{-10}\,\mathrm{m\,s^{-2}}\sim O(a_\Psi)\)).

### 3. Leading PPN expectations (minimal model)

| Parameter | Expected value | Reasoning |
|-----------|----------------|----------|
| \(\gamma\) | \(=1\) to leading order | Matter and light couple to the same metric \(g_{\mu\nu}\); no Jordan-frame conformal slip at baseline |
| \(\beta\) | \(=1\) to leading order in pure Newtonian recovery | Nonlinear AQUAL corrections are suppressed when \(\mu\to 1\) |
| \(\alpha_i\), \(\xi\) | \(=0\) | No unit vector / no preferred-frame field in minimal action |
| \(\zeta_i\) | \(=0\) | Standard conservation structure assumed |

**Conclusion (local PPN numbers):** the minimal model is **designed** to sit at the GR point \((\gamma,\beta)=(1,1)\) in the deep Newtonian Solar System, up to EFE-induced multipoles that are **not** standard PPN monopole parameters.

### 4. EFE quadrupole — the real Solar System test for this class

AQUAL/QUMOND with an external Galactic field generate an anomalous **quadrupole** in the Solar System potential, constrained by Cassini Saturn ranging:

\[
|Q_2| \lesssim 3\times 10^{-27}\,\mathrm{s^{-2}}
\quad\text{(order of published bounds)}.
\]

That forces the interpolating function to be **sharp** (transition index \(n\gtrsim 6\)–\(20\) in common parametrizations) so the inner Solar System is shielded from the EFE.

**Tension with galaxies:** sharp transitions that satisfy Cassini tend to fit the SPARC RAR **worse** than gradual “simple” functions (documented \(\sim 8\sigma\)-class tension in recent joint RAR+SS analyses under fiducial assumptions).

**R-field impact:** our working IF is the **simple** function — good for SPARC, **vulnerable** to the same Cassini quadrupole bound unless:

- the live scale \(a_\Psi(z)\) or local environment alters the effective transition, or
- an additional screening channel is added, or
- the EFE is suppressed by the R-field’s phase-coherence structure (not yet shown).

**Honest status:** standard PPN monopoles are compatible at leading order; **EFE quadrupole is the binding Solar System constraint** and is not yet demonstrated to pass for the simple IF.

### 5. What was not a full numerical PPN pipeline

A complete Will–Nordtvedt PPN expansion of the relativistic action order by order in \(v/c\) has **not** been recomputed from scratch here. The table above is the standard reduction for metric-coupled AQUAL-type theories in the Newtonian-recovery regime, plus the known EFE literature. A dedicated weak-field expansion remains a formal next step if the model is advanced.

---

## Part II — Disformal coupling effects

### 1. Definition

Disformal relation between matter metric \(\tilde g_{\mu\nu}\) and gravitational metric \(g_{\mu\nu}\):

\[
\tilde g_{\mu\nu} = A(\phi,X)\, g_{\mu\nu} + B(\phi,X)\,\partial_\mu\phi\,\partial_\nu\phi.
\]

TeVeS uses a disformal structure involving the unit vector and scalar. Conformal coupling is the special case \(B=0\).

### 2. What disformal can buy

| Possible benefit | Mechanism |
|------------------|----------|
| Enhanced / independent lensing | Light and matter can see different effective geometries |
| TeVeS-like MOND limit with relativistic completion | Vector + scalar + disformal matter metric |
| Extra control of weak-field phenomenology | Additional free functions \(A,B\) |

### 3. What disformal costs

| Risk | Detail |
|------|--------|
| **GW speed / light cone mismatch** | Tensors may propagate on \(g\) while photons on \(\tilde g\) \(\Rightarrow\) \(|c_T/c-1|\) bounds from GW170817 can exclude regions |
| **Extra polarizations** | Vector–tensor sectors in TeVeS-like theories yield additional GW modes |
| **PPN preferred-frame parameters** | Unit vector generically sources \(\alpha_1,\alpha_2\neq 0\); must be tuned small |
| **Cassini / light deflection** | Conformal slip and disformal terms can shift effective \(\gamma\); some disformal setups evade Shapiro bounds but still affect perihelion |
| **Causality / hyperbolicity** | Disformal transformations can change principal null directions; nonlinear pathologies possible |

### 4. Implications for the R-field program

| Strategy | Effect on PPN / GW |
|----------|---------------------|
| **Stay metric-coupled (current minimal action)** | Best GW/PPN posture; lensing tied to dynamics; clusters still hard |
| **Add mild conformal factor only** | Jordan-frame slip \(\Rightarrow\) \(\gamma\neq 1\) unless screened; Cassini pressure |
| **Add disformal / TeVeS-like vector** | Lensing flexibility; **re-opens** GW speed, extra modes, \(\alpha_i\) problems |

**Recommendation:** do **not** introduce disformal coupling until scalar-only lensing is proven insufficient for a defined observable set. Disformal is a **mid-term extension with high consistency cost**, not a free upgrade.

### 5. If disformal becomes necessary (minimal checklist)

1. Restrict to parameter regions with \(c_T=c\) on cosmological backgrounds after GW170817.  
2. Compute \(\gamma,\beta,\alpha_1,\alpha_2\) explicitly; demand solar-system compliance.  
3. Re-test RAR and EFE quadrupole — disformal can change the effective IF.  
4. Only then revisit clusters.

---

## Part III — Scorecard update

| Gate | Minimal R-field (no disformal) | With disformal / TeVeS-like |
|------|--------------------------------|----------------------------|
| \(\gamma,\beta\approx 1\) | Expected in Newtonian recovery | Must be recomputed; often threatened |
| Preferred-frame \(\alpha_i\) | Absent by construction | Generic risk |
| \(c_T=c\) | Yes | Often no, unless tuned |
| EFE / Cassini quadrupole | **Open tension** with simple IF | Still present / modified |
| Lensing vs dynamics | Locked together | Can split |

---

## Bottom line

- **PPN monopoles** for the minimal model sit at the GR point in the high-\(g\) limit by design; the **binding Solar System test is the EFE quadrupole (Cassini)**, which pressures gradual IFs used for SPARC.
- **Disformal coupling** can help lensing but endangers GW speed, extra polarizations, and preferred-frame PPN. It should remain gated behind a demonstrated failure of scalar-only lensing, not adopted early.
- Next concrete calculation: quantify the Cassini quadrupole for \(a_\Psi=cH_0/\mathcal{R}\) with the simple IF and the local Galactic external field — that is the true PPN-adjacent pass/fail for this model.
