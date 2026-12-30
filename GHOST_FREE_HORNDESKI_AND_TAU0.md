# Ghost-Free Covariant Implementations, Restricted Horndeski, and Deriving \(\tau_0\)

Date: 2026-12-30

---

## 1. Restricted Horndeski (post–GW170817 safe corner)

General Horndeski Lagrangian density (schematic):

\[
\mathcal{L}_H = G_2(\phi,X) + G_3(\phi,X)\Box\phi + G_4(\phi,X)R + G_{4X}\text{(2nd deriv terms)} + G_5(\phi,X)G^{\mu\nu}\nabla_\mu\nabla_\nu\phi + \cdots
\]

**GW170817 constraint:** tensor speed \(c_T = c\) on cosmological backgrounds essentially requires

\[
G_{4X}\approx 0,\qquad G_5\approx 0
\]

at late times (more precisely, the combination that shifts \(c_T\) must vanish).

**Restricted (safe) subclass used here:**

\[
\mathcal{L}_{\mathrm{safe}} = G_2(\phi,X) + G_3(\phi,X)\Box\phi + G_4(\phi)\,R.
\]

- Second-order equations (no Ostrogradsky ghost from higher derivatives).  
- \(c_T = c\) when \(G_4=G_4(\phi)\) only.  
- Clock / Hubble sector: identify background \(\dot\phi\) with the scale that sets

\[
a_\Psi = \frac{cH}{\mathcal{R}}\quad\text{(on FLRW)}.
\]

---

## 2. Ghost-free residual sector implementation

### Field content

| Field | Role |
|-------|------|
| \(g_{\mu\nu}\) | Single physical metric (matter minimal) |
| \(\phi\) | Clock / VEV sector (restricted Horndeski) |
| \(\psi,\psi_a\) | Primary + conjugate residual |
| optional \(w\) | Residual weight / occupancy (or algebraic in \(\psi-\psi_a\)) |

### Kinetic positivity (covariant analog of NR matrix \(K\))

NR longitudinal matrix required

\[
A>0,\quad B>0,\quad AB>C^2.
\]

Covariantly, the residual kinetic form

\[
\mathcal{L}_{\mathrm{kin}} = -\frac12 K_{IJ}(X,\phi)\,g^{\mu\nu}\partial_\mu\chi^I\partial_\nu\chi^J
\]

with \(\chi^I\in\{\psi,\psi_a,w\}\) must have **positive definite** \(K_{IJ}\) on the backgrounds of interest (FLRW, static weak field, slow residual evolution).

Mixed residual term (NR \(C=\lambda\sigma\)) lifts to off-diagonal \(K_{\psi a}\); the same inequality

\[
\det K > 0
\]

bars ghosts in the residual multiplet.

### No extra spin-2 / disformal matter map

- Matter couples only to \(g_{\mu\nu}\).  
- No TeVeS-style physical metric \(\tilde g_{\mu\nu}\).  
- No independent massive graviton kinetic term (avoids BIMOND spin-2 ghosts unless separately cured).

### Dissipation / relaxation without new ghosts

Friction is non-conservative. Ghost-safe implementations:

1. **Effective IR equation** along clock flow:

\[
n^\mu\nabla_\mu w = -\frac{w-w_{\mathrm{eq}}}{\tau(x)}+S,
\]

where \(n^\mu = \nabla^\mu\phi/\sqrt{2X}\) is the clock normal (defined by restricted Horndeski scalar). No new kinetic term \(\Rightarrow\) no new ghost from \(\tau\) itself.

2. **Overdamped potential flow** of auxiliary fields with positive \(K_{IJ}\) and a potential \(V\) minimized at \(w_{\mathrm{eq}}\). Relaxation rate read off from eigenvalues of \(K^{-1}V''\).

3. **Open-system / influence functional** (advanced): integrates environmental residual channels; can generate \(\tau\) but is beyond local EFT bookkeeping.

**Preferred for this program:** (1) or (2) with residual kinetics already constrained by NR positivity.

---

## 3. Attempt to derive \(\tau_0\) from the action

### What \(\tau_0\) is dimensionally

\[
[\tau_0] = \mathrm{time}.
\]

Available timescales already in the theory:

| Scale | Value |
|-------|--------|
| Hubble time \(H_0^{-1}\) | \(\sim 1.4\times 10^{10}\,\mathrm{yr}\) |
| Residual dynamical time \(c/a_\Psi\) | \(\sim c\mathcal{R}/(cH)=\mathcal{R}/H \sim 5.4\,H^{-1}\) |
| Microscopic / UV cutoff of residual EFT | unknown |
| Cluster crossing time | \(\sim 0.1\text{--}1\,\mathrm{Gyr}\) (phenomenological target) |

### Candidate identifications

**Proposal T1 — Hubble-tied residual memory**

\[
\tau_0 = \xi\,H^{-1},
\]

with \(\xi = O(0.01\text{--}0.1)\) so that deep residual memory is a fraction of a Hubble time (merger-relevant) while the gate \(\tau\sim\tau_0 x^{-p}\) still annihilates SS lag.

**Status:** dimensionally natural (only cosmological clock in the action), but \(\xi\) is **not fixed** by a symmetry argument yet — it is a reduced parameter, not a pure derivation.

**Proposal T2 — Residual gradient-flow eigenvalue**

If

\[
\mathcal{L} \supset -\frac12 K(x)(\partial w)^2 - \frac12 m^2(x)\bigl(w-w_{\mathrm{eq}}\bigr)^2,
\]

overdamped relaxation gives

\[
\tau \sim \frac{K(x)}{m^2(x)}.
\]

Matching the gate requires

\[
\frac{K(x)}{m^2(x)} = \tau_0\frac{1}{1+x^p}.
\]

Then \(\tau_0 = K_0/m_0^2\) is fixed **once** residual kinetic and mass scales are fixed by the same action that produces global \(F\) and conjugate lock.

**Status:** this is the **cleanest derivation path**. It reduces \(\tau_0\) to residual EFT coefficients already needed for kinetics — but those coefficients are not yet numerically pinned by galaxy/SS data alone.

**Proposal T3 — Light-crossing of residual correlation length**

\[
\tau_0 \sim \frac{\ell_{\mathrm{res}}}{c},\qquad \ell_{\mathrm{res}}\sim \frac{c^2}{a_\Psi}\sim \frac{c}{H}\mathcal{R}.
\]

Gives \(\tau_0\sim \mathcal{R}/H\sim\) few Hubble times — **too long** unless a prefactor \(\ll 1\) appears from geometry (nesting solid angle, leakage duty cycle).

**Status:** natural upper bound; needs a geometric efficiency factor from nested leakage to enter the Gyr window.

### Verdict on deriving \(\tau_0\)

| Level | Result |
|-------|--------|
| Dimensional naturalness | \(\tau_0\) must be built from \(H^{-1}\) and/or residual EFT scales |
| Unique coefficient from minimal action | **Not yet** |
| Best structural reduction | T2: \(\tau_0=K_0/m_0^2\) from residual kinetic/mass terms |
| Phenomenological window | \(\tau_0\sim 0.1\text{--}1\,\mathrm{Gyr}\) for mergers; gate protects SS |

**Honest sentence for papers:**  
> Gated residual relaxation is compatible with a restricted Horndeski clock and ghost-free residual kinetics; the absolute scale \(\tau_0\) is fixed only once residual kinetic and curvature-of-potential coefficients are specified, and is not uniquely determined by the present minimal data set.

---

## 4. Assembly: ghost-free package

\[
S = \int d^4x\sqrt{-g}\Bigg[
\frac{R}{16\pi G}
+ G_2(\phi,X)+G_3(\phi,X)\Box\phi + G_4(\phi)R
+ \mathcal{L}_{\mathrm{res}}[\psi,\psi_a;\phi]
\Bigg]
+ S_m[g,\psi_m]
\]

with

- NR limit of \(\mathcal{L}_{\mathrm{res}}\) = global \(F\) + conjugate + optional overdamped \(w\) sector,
- \(K_{IJ}\succ 0\),
- \(\tau \sim K/m^2\) gated by acceleration through dimensionless arguments of \(K,m^2\),
- matter on \(g_{\mu\nu}\) only.

This is the **maximal honest claim** for a ghost-free covariant implementation today.

---

## Bottom line

Restricted Horndeski (\(G_4(\phi)\) only) plus a positive-definite residual multiplet gives a GW-safe, ghost-controlled covariant shell. Relaxation is implemented as clock-flow friction or overdamped potential flow without new ghosts. \(\tau_0\) is **structurally** tied to residual kinetic/mass ratios or a Hubble fraction, but **not uniquely derived** as a pure number from the minimal action alone — that remains the open coefficient problem.
