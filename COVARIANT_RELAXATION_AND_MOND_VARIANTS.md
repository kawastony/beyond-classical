# Covariant Residual Relaxation Action and MOND Theory Variants

Date: 2026-12-30

Goal: lift the gated NR relaxation law

\[
\partial_t w = -\frac{w-w_{\mathrm{eq}}}{\tau(x)}+\Gamma_{\mathrm{load}}-\Gamma_{\mathrm{heal}}
\]

to a covariant, preferably second-order / ghost-controlled action sector, and place it among MOND variants.

---

## 1. NR target to preserve

\[
\tau(x)=\tau_0\frac{1}{1+x^p},\qquad x=\frac{|\nabla\Phi|}{a_\Psi},\quad p\ge 2,
\]

with auto-lock at high \(x\) (Cassini) and long memory at low \(x\) (merger lag).

---

## 2. Covariant relaxation — candidate constructions

### A. Auxiliary dissipative scalar (minimal covariant sketch)

Introduce residual weight as a scalar \(w\) (or map to \(\psi-\psi_a\)) with an auxiliary clock-compatible friction term. Working effective action density (Einstein-frame metric \(g_{\mu\nu}\)):

\[
\mathcal{L}_w = -\frac{1}{2}Z(x)\,(\partial w)^2 - V(w,\rho_b,\Phi) - \frac{1}{2}\frac{Z(x)}{\tau(x)}\,u^\mu\partial_\mu w\cdot(\cdots)
\]

is **not** standard variational for the friction piece. Dissipation is more cleanly written at the **equation** level:

\[
u^\mu\nabla_\mu w = -\frac{w-w_{\mathrm{eq}}}{\tau(x)} + S_{\mathrm{source}},
\]

with \(u^\mu\) a unit timelike field (fluid 4-velocity of the residual sector, or a khronon-like clock aligned with the Hubble/VEV sector that already defines \(a_\Psi\)).

**Status:** covariant as a first-order transport equation along \(u^\mu\); **not** yet derived from a pure variational principle without doubling variables or influence functionals.

### B. Two-scalar with gradient flow (more variational)

Let \(w\) and an auxiliary \(s\) implement gradient flow toward equilibrium:

\[
\mathcal{L} = \frac{1}{2}K_{ab}(x)\,g^{\mu\nu}\partial_\mu\phi^a\partial_\nu\phi^b - V(\phi,\rho_b)
\]

with \(\phi^a=(w,s)\) and a potential whose critical point is \(w=w_{\mathrm{eq}}\). Overdamped limit of the Euler–Lagrange dynamics recovers

\[
u^\mu\partial_\mu w \propto -\frac{\delta V}{\delta w}
\]

with effective friction set by kinetic coefficients involving \(\tau(x)\).

**Ghost control:** kinetic matrix \(K_{ab}\) must be positive definite (same logic as the earlier residual \(A,B,C\) bound). Gate \(\tau(x)\) enters only through positive coefficients, not wrong-sign kinetics.

### C. Restricted Horndeski embedding of the residual sector

Clock scalar \(\varphi\) (defines \(a_\Psi\propto \dot\varphi\) on FLRW) + residual scalars \((\psi,\psi_a)\):

\[
S = \int\sqrt{-g}\left[
\frac{R}{16\pi G} + G_2(\varphi,X_\varphi) + G_4(\varphi)R
+ \mathcal{L}_{\mathrm{res}}(\psi,\psi_a,X_{\psi},X_a,Z;\varphi)
\right]
+ S_m[g,\psi_m].
\]

Rules:

- no late-time \(G_4(X),G_5\) \(\Rightarrow\) protect \(c_T=c\);
- \(\mathcal{L}_{\mathrm{res}}\) NR limit = global \(F\) + conjugate + gated relaxation;
- matter on one metric only.

Relaxation itself may remain an effective IR description of residual transfer \(\Gamma\), not a new fundamental field.

### Honest verdict on “covariant relaxation action”

| Claim | Status |
|-------|--------|
| Covariant transport form along \(u^\mu\) | **Available** |
| Pure local variational action with dissipation | **Subtle** (friction is non-conservative) |
| Ghost-free kinetic sector for residual weights | **Constrained** by positivity |
| Unique derivation of \(\tau_0\) | **Open** |
| Merger lensing from this action | **Not computed** |

The gated law is **covariantly writable**; it is **not** yet a unique theorem of a minimal healthy action.

---

## 3. MOND theory variants (survey)

| Variant | Core idea | Galaxies | Clusters | SS / GW |
|---------|-----------|----------|----------|--------|
| **Milgrom empirical MOND** | \(a\mu(a/a_0)=g_N\) | Strong | Residual mass needed | EFE / IF dependent |
| **AQUAL** | Nonlinear Poisson for \(\Phi\) | Strong | Same shortfall | EFE quadrupole |
| **QUMOND** | Algebraic phantom density from \(\nu\) | Strong | Same; easier numerics | Similar |
| **TeVeS** | Scalar + vector + disformal metric | Designed OK | Incomplete | **GW170817 trouble** |
| **BIMOND** | Two metrics, relative acceleration | Possible | Model-dependent | Massive spin-2 risks |
| **Generalized TeVeS / AeST** | Tuned vector/scalar relativistic MOND | Active research | Improved aims | Constrained corners |
| **MOG / STVG** | Scalar–tensor–vector with massive vector | Fits claimed | Fits claimed | Different ontology |
| **Emergent / Verlinde** | Entropic / elastic apparent DM | Contested | Contested | — |
| **Superfluid DM** | Phonon-mediated MOND regime | Hybrid | Particle sector for clusters | Particle DM at large scale |
| **R-field residual (this program)** | Global \(F\) + conjugate lock + nested leakage + optional gated \(\tau\) | Simple-IF deep limit | Amplitude via \(W_L\); morphology via \(\tau\) | Auto-lock; single metric; no TeVeS |

**Placement:** the residual program is a **single-metric, AQUAL-class descendant** with (i) Newtonian high-\(g\) asymptotics forcing residual cancellation, (ii) hierarchy leakage for cluster amplitude, (iii) optional gated memory for mergers — not a TeVeS fork.

---

## 4. What a completed derivation would still need

1. Specify \(u^\mu\) (matter fluid vs residual clock vs khronon).  
2. Prove NR limit recovers \(\tau(x)=\tau_0/(1+x^p)\) with derived \(\tau_0\).  
3. Kinetic positivity for all residual scalars on the relevant backgrounds.  
4. Linear stability + \(c_T=c\).  
5. Numerical residual lensing in a Bullet-like setup with gated \(\tau\).

Until (1–5), gated memory remains a **covariantly expressible candidate**, not closed physics.

---

## Bottom line

Covariant residual relaxation is best written as transport along a unit timelike field with gated friction, or as overdamped limit of a two-scalar potential flow with positive kinetic matrix. A full dissipative variational principle is non-trivial; restricted Horndeski + residual sector is the preferred conservative embedding. Among MOND variants, the program stays in the single-metric AQUAL/QUMOND family, extended by nested leakage and optional gated memory — not TeVeS. \(\tau_0\) and merger lensing remain open.
