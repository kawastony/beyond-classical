# Non-Local Leakage Models and Emergent Gravity

Date: 2026-12-29

Paste: **helps.** Static nested leakage is cleaner; **merger morphology / residual memory** is the knife-edge. This note develops non-local options and compares emergent gravity.

---

## 1. Why non-locality enters

Strictly local residual:

\[
\rho_{\mathrm{res}}(\mathbf{x},t) = \mathcal{F}\bigl[\rho_b(\mathbf{x},t),\Phi(\mathbf{x},t)\bigr]
\]

tracks instantaneous baryons \(\Rightarrow\) merger lensing peaks struggle to offset from gas.

To allow temporary galaxy-centered residual after gas is stripped, the residual must depend on **history** or **non-local structure**:

\[
\rho_{\mathrm{res}}(\mathbf{x},t) = \mathcal{F}\bigl[\rho_b(\cdot,t'\le t),\,\Phi(\cdot,t'\le t),\,L\bigr].
\]

---

## 2. Non-local leakage models (ordered by invasiveness)

### Model N1 — Local relaxation (minimal)

Keep spatial locality; add finite response time:

\[
\partial_t w = -\frac{w-w_{\mathrm{eq}}(\rho_b,\Phi)}{\tau} + \Gamma_{\mathrm{load}}-\Gamma_{\mathrm{heal}}.
\]

Equilibrium \(w_{\mathrm{eq}}\) is the instantaneous nested-leakage weight; \(\tau\) is a residual relaxation time.

| Feature | Content |
|---------|--------|
| Bullet help | Residual lags gas for time \(\sim\tau\) |
| Need | \(\tau\) comparable to merger crossing time (\(\sim\mathrm{Gyr}\) scale fraction) |
| Risk | Too large \(\tau\) freezes galactic residual; too small \(\tau\) erases offsets |
| Ghosts | Same kinetic matrix if spatial operator unchanged |

**Preferred first attempt:** already compatible with existing energy-transfer equations.

### Model N2 — Hierarchy memory

Nesting level \(L\) (or cumulative \(W_L\)) is set by long-lived structure and updates slowly:

\[
\partial_t L = -\frac{L-L_{\mathrm{eq}}[\mathrm{hierarchy}]}{\tau_L}.
\]

During a merger, galactic substructure keeps high \(L\) near galaxy concentrations while ICM is displaced \(\Rightarrow\) residual peaks can remain galaxy-centered.

| Feature | Content |
|---------|--------|
| Bullet help | Directly targets galaxy-centered residual |
| Fits program language | Nested cones / anti-cones as durable hierarchy |
| Risk | Must define \(L_{\mathrm{eq}}\) without per-cluster tuning |

### Model N3 — Spatial non-local kernel

\[
\rho_{\mathrm{res}}(\mathbf{x}) = \int d^3y\, K(|\mathbf{x}-\mathbf{y}|;\ell)\,\rho_b(\mathbf{y})\,w(\mathbf{y}),
\]

with influence length \(\ell\) (e.g. related to \(a_\Psi\) or nesting scale).

| Feature | Content |
|---------|--------|
| Bullet help | Smoothes residual across displaced components |
| Risk | Easy to over-smooth galaxies; relativistic completion harder |

### Model N4 — Emergent-style elastic memory

Residual as strain in an informational / elastic medium that remembers displacement (Verlinde-like). Offsets become medium defects.

| Feature | Content |
|---------|--------|
| Bullet help | Conceptual |
| Risk | Different ontology; not derived from current residual action |

**Program preference:** N1 → N2 before N3/N4.

---

## 3. Decision tree (Bullet memory)

```
Static nested leakage OK?
  no  → hybrid or fail clusters
  yes → Merger morphology
           |
           +-- residual lag/memory works (N1/N2)
           |     → single-metric program continues
           +-- strictly local only
                 → Option D: galactic+SS effective theory
                 → or last-resort hybrid mass
                 → not TeVeS disformal
```

---

## 4. Emergent gravity theories (comparison)

| Program | Mechanism | Apparent DM | Merger behavior |
|---------|-----------|-------------|-----------------|
| Jacobson 1995 | Horizon thermo \(\to\) Einstein | No MOND | GR |
| Verlinde 2011 | Entropic force | Possible inertia views | Unclear |
| Verlinde 2016 | Elastic response to entropy displacement | RAR-like claims | Medium can carry defects / memory |
| Entanglement equilibrium | GR from entanglement | GR | GR |
| **R-field residual** | Phase mismatch + nested PE leakage | Yes (galaxies) | Needs N1/N2 for mergers |

**Shared theme with residual memory:** both can treat apparent gravity as a medium response with inertia.  
**Difference:** residual program keeps an explicit field action and positivity bounds; emergent gravity often stays thermodynamic / elastic without the same kinetic-matrix control.

Emergent gravity does **not** replace the need to write \(\tau\) or \(L\)-memory equations inside the residual sector. It is parallel motivation that memory is physically natural in medium-based pictures.

---

## 5. Minimal equations to write next (N1)

\[
\partial_t w = -\frac{w - \chi(L)\,w_{\mathrm{inst}}(\rho_b,\Phi)}{\tau(g/a_\Psi)}
+ \Gamma_{\mathrm{load}}-\Gamma_{\mathrm{heal}},
\]

with

\[
\tau(x) = \tau_0\,\frac{1}{1+x^p}
\]

so high-\(g\) (SS) relaxes fast (protect auto-lock) and deep residual relaxes slower (merger memory window).

That single structure aims to preserve:

- SPARC (slow deep residual),
- Cassini (fast high-\(g\) lock),
- possible Bullet lag.

---

## Bottom line

Non-locality needed for Bullet is **not** automatically TeVeS. The minimal path is residual **relaxation time** (N1) and/or **hierarchy memory** (N2), gated so Solar System stays locked. Emergent gravity supplies analogy (medium with memory), not a substitute derivation. Static \(W_L\) stands; merger memory is the decisive remaining theoretical hinge.
