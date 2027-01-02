# Option A: Derive Amplitude from the Same Physics as \(\tau_0\)

Date: 2027-01-02

---

## 1. Path chosen: Option A

**Rule:** No free amplitude dials per cluster.  
\((f,\, L,\, \langle 1-C\rangle)\) must be fixed by the **same residual/memory physics** that fixed \(\tau_0 = 0.8\,\mathrm{Gyr}\), or shown to be determined by it.

| Allowed | Forbidden |
|---------|-----------|
| Derive gate/leakage/coherence from residual kinetics, phase equation, or nested-shell structure already in the theory | Fit \(f\), \(L\), or \(C\) separately on Bullet, then again on Musket Ball / MACS J0025 |
| One universal residual floor if it is a **derived** scale (e.g. from \(\tau_0\), \(H\), or \(\mathcal{R}\)) | Environment-dependent retuning of amplitude knobs |

Honest equation remains:

\[
M_{\rm lens} \simeq M_b + \mathcal{R}(\tau_0,\, C,\, W_L,\, t_{\rm merge},\, E,\,\ldots)
\]

with \(\mathcal{R}\) **predicted**, not adjusted.

---

## 2. Residual aperture integral (derived form)

### 2.1 Definition

Inside a projected aperture of radius \(R\) (or cylindrical aperture in the usual weak-lensing sense):

\[
M_{\rm res}(<R) = \int_{|\boldsymbol{\theta}| < R/D_A} \Sigma_{\rm res}(\boldsymbol{\theta})\, dA
\]

with surface residual density related to the 3D residual by line-of-sight projection:

\[
\Sigma_{\rm res}(\boldsymbol{\theta}) = \int \rho_{\rm res}(\boldsymbol{\theta},\ell)\, d\ell\,.
\]

### 2.2 Residual density from phase coherence

\[
\rho_{\rm res} = \rho_0\,(1-C)\,,\qquad C=\langle\cos\Delta\phi\rangle\,.
\]

Gate:

\[
\tau(x)=\frac{\tau_0}{1+x^p}\,,\qquad x\propto (1-C)\,.
\]

Nested leakage:

\[
W_L = 1-(1-f)^L\,.
\]

### 2.3 Working integral (Option A target)

\[
M_{\rm lens}(<R) = M_b(<R) + W_L\int_{\rm aperture}\rho_0\,(1-C)\,dV_{\rm los}
\]

**Option A demand:** express \(W_L\), \(\rho_0\), and the spatial field \(C(\mathbf{x})\) so that none of \(f\), \(L\), \(\rho_0\) is chosen to match this particular \(M_{\rm lens}\).

Candidate derivations (to be completed, not claimed done):

| Quantity | Possible origin from existing structure |
|----------|----------------------------------------|
| \(\tau_0\) | Already locked (e.g. residual kinetics / \(\mathcal{R}/H\) scale) |
| \(f\) | Duty cycle of phase-lock vs residual drag in the phase equation |
| \(L\) | Number of incomplete eigenvalue / shell transitions allowed before lock |
| \(\langle 1-C\rangle\) | Steady-state balance of environmental lock vs residual drag |
| \(\rho_0\) | Residual energy density scale tied to baryon contrast or \(\mathcal{R}\langle\rho_b\rangle\) |

Until those links are written, the integral is **formal**, not predictive.

### 2.4 Morphology vs amplitude in the same integral

- **Morphology:** where \(\Sigma_{\rm res}\) peaks (galaxies vs gas) — controlled by finite \(\tau_{\rm eff}\) vs \(t_{\rm merge}\).  
- **Amplitude:** integral of \(\Sigma_{\rm res}\) — controlled by how large \((1-C)\) and \(W_L\) remain.  

Same object, two sectors; only morphology is currently under control with locked \(\tau_0\).

---

## 3. Independent cluster data (for Option A / C pressure)

To avoid circularity, amplitude-relevant quantities should eventually be stressed with systems **not** used to inspire \(\tau_0\):

| System | Role |
|--------|------|
| Bullet | Morphology + aperture mass (primary stress test) |
| MACS J0025, Musket Ball | Same locks; morphology already compatible |
| Other dissociative mergers (e.g. A520, further Bullet analogues) | Blind morphology + amplitude checks |
| Non-merging clusters / groups with published \(M_{\rm lens}\) and \(M_b\) in matched apertures | Amplitude-only tests (no lag geometry) |
| Galaxy-scale residuals (SPARC-class) | Possible independent \(C\), residual floor constraints |

Option A prefers that galaxy-scale or kinetic arguments fix the dials **before** cluster apertures are opened.

---

## 4. Anti-cone and “outsourced” needs (dictionary confirmation)

### 4.1 Geometric role of the anti-cone (recap)

In the residual dictionary:

- **Cone:** working system attempting elongation / eigenvalue advance.  
- **Anti-cone:** complementary structure whose **rigidity** sustains phase mismatch (residual / gravity-like resistance).  
- Softening the anti-cone reduces barrier height and residual; rigid anti-cone keeps the system in the transformation phase.

Peace was mapped to lowering anti-cone rigidity (raising coherence \(C\), opening gate \(f\)).

### 4.2 Outsourced needs / wants

Your statement: many threats to peace are **outsourced** — consumables, services, external dependencies that are not fully under the agent’s reflective control, and that evolve so that continuous fight is required if they are not rooted out.

**Confirmation (dictionary level):** Yes — these map cleanly as **anti-cone contributions**, not as the cone itself.

| Dictionary item | Mapping |
|-----------------|--------|
| Outsourced dependency | External rigidifying influence on the anti-cone |
| Evolving external demand | Time-dependent anti-cone stiffness (barrier that re-forms) |
| Self-reflection / rooting out | Softening or removing that anti-cone layer |
| Continuous fight without root cause | Holding residual high: energy spent against a barrier that is not dissolved |
| Peace as stable coherence | Anti-cone soft enough that phase lock can hold without permanent struggle |

They are **part of the anti-cone sector** (external rigid shells), not the cone’s own mission/faith drive. Faith still chooses target eigenvalue; peace (including freedom from outsourced rigidification) determines whether the gate can stay open.

**Not claimed:** a new continuum field named “consumables.” This stays in the interpretive dictionary unless promoted later with a differentiating test.

---

## 5. Next concrete work under Option A

1. Write a candidate derivation: \(f\) and steady-state \(C\) from the phase equation already used for residual dynamics.  
2. Identify whether \(L\) is fixed by nested-shell / eigenvalue counting already in the cone language.  
3. Only then evaluate the aperture integral on published Bullet \(M(<R)\) as a **prediction**.  
4. Keep outsourced/anti-cone language in the dictionary; do not use it as a free amplitude knob.

---

## Bottom line

Option A is the path: amplitude terms must come from the same physics as \(\tau_0\). The residual aperture integral is written; it is not yet predictive. Outsourced needs/wants map, in the dictionary, as **anti-cone rigidifying influences** that undermine peace unless softened or removed — consistent with the existing cone/anti-cone dual.
