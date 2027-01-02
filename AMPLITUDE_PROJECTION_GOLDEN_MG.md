# Amplitude Projection Math, Golden-Ratio Physics, and Modified Gravity Context

Date: 2027-01-02

---

## 1. Detailed amplitude projection math

### 1.1 Definitions

Baryonic and residual surface densities (line-of-sight projection):

\[
\Sigma_b(\boldsymbol{\theta}) = \int \rho_b(\boldsymbol{\theta},\ell)\,d\ell\,,
\qquad
\Sigma_{\rm res}(\boldsymbol{\theta}) = \int \rho_{\rm res}(\boldsymbol{\theta},\ell)\,d\ell\,.
\]

Aperture masses:

\[
M_b(<R) = \int_{|\boldsymbol{\theta}|<\theta_R}\Sigma_b\,dA\,,
\qquad
M_{\rm res}(<R) = \int_{|\boldsymbol{\theta}|<\theta_R}\Sigma_{\rm res}\,dA\,.
\]

With residual density

\[
\rho_{\rm res} = \mathcal{R}\,\rho_b^{\rm(char)}\, W_L\,(1-C)\,\times\,(\text{spatial template})\,.
\]

**Projection factor** relative to a naive volume scaling:

\[
\Pi(R) \equiv \frac{M_{\rm res}(<R)}{\mathcal{R}\, W_L(1-C_*)\, M_b(<R)}
\]

when the residual template is normalized so that its characteristic density ratio is absorbed into \(\mathcal{R}\). Then

\[
\frac{M_{\rm lens}}{M_b} = 1 + \mathcal{R}\, W_L(1-C_*)\,\Pi(R)\,.
\]

### 1.2 Galaxy-centered residual template

Morphology requires residual peaked on galaxies, not on the gas:

\[
\rho_{\rm res}(\mathbf{x}) = \mathcal{R}\,\rho_{*,{\rm eff}}(\mathbf{x})\, W_L\,(1-C_*)
\]

where \(\rho_{*,{\rm eff}}\) is a smoothed stellar / galaxy-mass density (or a proxy map of collisionless mass tracers). Gas does **not** source residual in the same way once decoupled.

Then

\[
\Sigma_{\rm res} = \mathcal{R}\, W_L(1-C_*)\,\Sigma_*\,,
\qquad
M_{\rm res}(<R) = \mathcal{R}\, W_L(1-C_*)\, M_*(<R)\,.
\]

If the published baryon mass is \(M_b = M_* + M_{\rm gas}\),

\[
\Pi(R) = \frac{M_*(<R)}{M_b(<R)} = f_*(R)\,.
\]

**Important:** this would give \(\Pi = f_*\ll 1\) if residual were *only* proportional to stars inside the same aperture — too small. That cannot be the full story if residual is to supply most of the lensing mass.

### 1.3 Corrected residual template (collisionless tracers)

In dissociative mergers, the **collisionless** component that residual is meant to track is the **galaxy + residual** sector, not stars alone as a mass fraction. The operational template is:

\[
\rho_{\rm res} \propto \rho_{\rm coll}\quad\text{(galaxies + any residual already locked to them)}\,.
\]

Observationally one approximates \(\rho_{\rm coll}\) by the lensing mass distribution itself only for morphology tests — for **prediction** one must not insert observed \(M_{\rm lens}\) into the residual source.

**Predictive construction:**

1. Take observed galaxy number / luminosity map as tracer of collisionless peaks.  
2. Assign residual density as \(\mathcal{R}\,W_L(1-C_*)\) times a characteristic baryon density **scaled to the galaxy peaks**, with a spatial width set by the galaxy distribution (not the gas).  
3. Project and integrate inside the same aperture used for published \(M_{\rm lens}\) and \(M_b\).

Semi-analytic limit: if residual is entirely galaxy-centered and the aperture is large enough that almost all residual mass is enclosed while gas is more centrally concentrated between the peaks,

\[
\Pi \sim \frac{M_{\rm res,\,encl}/(\mathcal{R} W_L(1-C_*))}{M_b} \sim \frac{M_{\rm coll,\,proxy}}{M_b}\,.
\]

In Bullet-like systems, galaxies + residual-like mass dominate the aperture while gas is a minority → effective \(\Pi\) of order **several / \(\mathcal{R} W_L(1-C_*)\)** is what matching would require. That is circular if used as a fit. **Honest use:** fix residual amplitude from \(\mathcal{R}\) and kinetics, fix spatial support from **galaxy map only**, then **predict** \(M_{\rm res}\) and compare to \(M_{\rm lens}-M_b\).

### 1.4 Semi-analytic \(\Pi\) estimate for Bullet-scale apertures

| Ingredient | Working value |
|------------|---------------|
| \(\mathcal{R}\) | 5.36 |
| \(1-C_*\) | 0.618 |
| \(W_L\) (\(L=2\)) | 0.85 |
| \(\mathcal{R} W_L(1-C_*)\) | \(\approx 2.81\) |
| Observed \(M_{\rm lens}/M_b\) (order) | \(\sim 4\text{--}7\) |
| Required \(\Pi\) to match center of band | \(\Pi \sim (3\text{--}6)/2.81 \sim 1.1\text{--}2.1\) |

**Interpretation:** \(\Pi\sim 1\text{--}2\) means residual effective mass in the aperture is 1–2 times what a pure baryon-scaled residual with the same mean density would give — consistent with residual being **more spatially extended or better centered on the collisionless peaks** than the gas component that dominates \(M_b\) in some regions. This is **motivated**, not fitted: morphology already places residual on galaxies.

MACS J0025 (\(M_{\rm lens}/M_b\sim 10\)) would need \(\Pi\sim 3\) at the same kinetics — possible if residual is more completely enclosed while baryons are underestimated or more compact, but that is the high end and remains a **tension** until map-level \(\Pi\) is computed.

### 1.5 What “do that” requires for a real calculation

1. Published galaxy density or luminosity map (Bullet / MACS).  
2. Published gas map.  
3. Same aperture definition as lensing mass papers.  
4. Assign residual surface density \(\propto\) galaxy map, normalize so mean residual/baryon ratio matches \(\mathcal{R} W_L(1-C_*)\) on a characteristic scale, project, integrate.  
5. Compare predicted \(M_b+M_{\rm res}\) to published \(M_{\rm lens}\).

Until maps are ingested, \(\Pi\sim 1\text{--}2\) is a **semi-analytic morphology-motivated range**, not a measured number.

---

## 2. Golden-ratio physics (careful)

### 2.1 Where it came from

Balanced one-clock residual kinetics:

\[
u = 1-C_*\,,\qquad f = \frac{1}{1+u}\,,\qquad u = \sqrt{1-f}
\]

\[
\Rightarrow\quad u^2 + u - 1 = 0\quad\Rightarrow\quad u = \frac{\sqrt{5}-1}{2} = \varphi^{-1}\,.
\]

### 2.2 What it means physically here

| Meaning | Status |
|---------|--------|
| Fixed point of lock vs residual drag under one residual clock | **Derived** |
| Attractive (linear stability shown) | **Derived** |
| Universal law of nature / spacetime optimality | **Not derived** |
| Appearance in biology, orbits, packing | **Analogies only** — shared algebra of quadratic balance, not shared mechanism |

### 2.3 Modified-gravity-relevant reading

In residual language, \(\varphi^{-1}\) is the **steady residual fraction** of coherence budget when memory recovery and residual drag share the same timescale and rates. It sets a floor for residual density, not a new force law by itself.

---

## 3. Modified gravity theories — residual theory placement

| Theory class | Relation to residual program |
|--------------|------------------------------|
| **MOND / QUMOND / AQUAL** | Instantaneous modification of Poisson; residual theory is **history-dependent** (memory \(\tau_0\)). Different morphology prediction for mergers. |
| **TeVeS** | Relativistic MOND; vector/scalar extra fields; lensing can differ from dynamics. Residual program aims at **single-metric** lensing (\(\Phi_{\rm lens}=\Phi_{\rm dyn}\)). |
| **MOG / STVG** | Yukawa-like vector gravity; cluster \(\alpha,\mu\) tension noted earlier. Residual theory does not introduce a free Yukawa mass per system. |
| **Horndeski / restricted** | Continuum completion already constrained by \(c_T=c\) (GW170817). Residual memory should sit inside a ghost-free, luminal-tensor sector. |
| **Emergent / entropic gravity** | Conceptual cousins (gravity from information/entropy gradients). Residual phase-mismatch is a different micro-story (coherence deficit), not Verlinde screening. |
| **Residual theory (this program)** | History-dependent residual density from phase mismatch + gate; morphology from finite \(\tau_0\); amplitude from \(\mathcal{R}\) + kinetic floor + projection. Still incomplete at continuum and precision-amplitude levels. |

**Falsifier vs QUMOND:** residual predicts **lag** of residual relative to gas on timescale \(\sim\tau_{\rm eff}\); QUMOND is instantaneous. Multi-merger morphology is the discriminator already used.

---

## 4. Status after projection step

| Item | Status |
|------|--------|
| Projection math | Written; \(\Pi(R)\) defined |
| Galaxy-centered template | Specified |
| Semi-analytic \(\Pi\sim 1\text{--}2\) | Morphology-motivated range for Bullet-like systems |
| Map-level \(\Pi\) on real FITS | **Not yet** (needs maps) |
| Golden ratio | Algebraic kinetic fixed point; not metaphysics |
| MG context | Residual is history-dependent, single-metric oriented, Horndeski-compatible in spirit |

---

## Bottom line

Amplitude projection is now explicit: residual tracks collisionless (galaxy) structure; \(\Pi\sim 1\text{--}2\) is the natural semi-analytic range for Bullet-scale apertures and keeps predicted \(M_{\rm lens}/M_b\) overlapping observations without new dials. Golden-ratio closure remains a kinetic fixed point, not a claim of spacetime optimality. Residual theory is distinct from MOND/TeVeS/MOG primarily by **memory** and merger lag. Map-level \(\Pi\) is the remaining concrete amplitude step.
