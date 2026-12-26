# Scalar–Tensor PPN Derivations and Horndeski Constraints

Date: 2026-12-27

Relevance: place the minimal R-field scalar action in the standard scalar–tensor / Horndeski landscape and identify which PPN and GW constraints bite.

---

## Part I — Scalar–tensor PPN derivations (standard route)

### 1. Jordan-frame starting point

Typical action:

\[
S=\frac{1}{16\pi G}\int d^4x\sqrt{-g}\Bigl[
F(\phi)R - Z(\phi)(\partial\phi)^2 - 2U(\phi)
\Bigr]
+S_{\mathrm{m}}[A^2(\phi)g_{\mu\nu},\psi_{\mathrm{m}}].
\]

Weak-field expansion about a cosmological background value \(\phi_0\):

\[
\phi=\phi_0+\delta\phi,
\qquad
g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu}.
\]

### 2. Classic massless Brans–Dicke result

For \(F=\phi\), \(Z=\omega(\phi)/\phi\), \(U=0\):

\[
\gamma=\frac{1+\omega_0}{2+\omega_0},
\qquad
\beta=1+\frac{\phi_0\omega_1}{(2\omega_0+3)(2\omega_0+4)^2}.
\]

Cassini demands \(|\gamma-1|\lesssim 2\times 10^{-5}\Rightarrow \omega_0\gtrsim 4\times 10^4\) (massless case).

### 3. General formulas (schematic)

For general \(F,W\) (kinetic) with vanishing potential:

\[
\gamma=1-\frac{F'^2}{2F'^2+FW}\Big|_{\phi_0},
\qquad
\beta=1+\frac{FF'^2\bigl(F'(FW)'-2F''FW\bigr)}{4(2F'^2+FW)^2(3F'^2+2FW)}\Big|_{\phi_0}.
\]

Preferred-frame and conservation-law parameters typically remain at GR values for pure scalar–tensor without vectors.

### 4. Massive / potential case

A scalar mass \(m_s\) introduces **range dependence**:

\[
\gamma(r)=\frac{2\omega_0+3-e^{-m_s r}}{2\omega_0+3+e^{-m_s r}}
\quad\text{(BD-like illustration)}.
\]

On scales \(r\ll m_s^{-1}\) one recovers the massless limit; on scales \(r\gg m_s^{-1}\) the scalar is Yukawa-suppressed and \(\gamma\to 1\).

### 5. Implication for R-field minimal action

Our minimal R-field model is **not** standard linear Brans–Dicke:

- Kinetics are **nonlinear** (AQUAL-type \(F(X/a_\Psi^2)\)).
- Matter couples to the Einstein-frame metric (no Jordan conformal slip at baseline).
- The scale \(a_\Psi\) is an external clock parameter in the EFT, not a light massless Brans–Dicke field mediating a long-range fifth force in the usual sense.

**PPN reading:**

| Sector | Expected behavior |
|--------|-------------------|
| High-\(g\) Solar System (\(\mu\to 1\)) | Standard GR PPN point \((\gamma,\beta)=(1,1)\) |
| Light massless ST slip | **Absent** by metric-matter coupling choice |
| Residual risk | EFE quadrupole (AQUAL literature), not classic \(\gamma-1\propto 1/\omega\) |

Linear ST PPN formulas do **not** apply directly; the relevant Solar System gate remains the **MOND EFE quadrupole**, not Brans–Dicke \(\omega\).

---

## Part II — Horndeski theory and post-GW170817 constraints

### 1. What Horndeski is

Most general scalar–tensor theory in 4D with second-order equations of motion. Lagrangian built from free functions \(G_2,G_3,G_4,G_5\) of \((\phi,X)\).

Includes: quintessence, k-essence, Galileons, nonminimal \(G_4(\phi)R\), and more.

### 2. Tensor speed

On cosmological backgrounds:

\[
c_T^2=1+\alpha_T,
\]

with \(\alpha_T\) fixed by \(G_4,G_5\) and their \(X\)-derivatives. GW170817 + GRB170817A require

\[
|c_T/c-1|\lesssim 10^{-15}
\]

at late times (\(z\lesssim 0.01\)).

### 3. What survives

| Sector | Status after GW170817 |
|--------|------------------------|
| \(G_4=G_4(\phi)\) only (no \(X\) dependence) | Generally keeps \(c_T=c\) |
| \(G_4(X)\), \(G_5\neq 0\) | Largely **eliminated** for late-time cosmology unless fine-tuned / screened away from the event |
| Cubic Galileon-type \(G_3\) | Can remain; structure-growth constraints apply |
| Beyond-Horndeski | Some models still allow self-tuning with \(c_T=c\) in restricted corners |

### 4. Additional Horndeski constraints (surviving sector)

Even with \(c_T=c\):

- Planck + BAO + RSD bound the present Hubble-friction coefficient in the tensor equation (GR value 2; upper bounds \(\sim 2.4\) at 95% in published analyses).
- Nonminimal \(G_4(\phi)R\) models face screened-coupling and ISW–galaxy cross-correlation tests.
- Vainshtein or other screening needed for Solar System if scalar is light and coupled.

### 5. R-field vs Horndeski

| Feature | Horndeski (post-GW) | Minimal R-field action |
|---------|---------------------|-------------------------|
| Second-order EOM | Yes by construction | AQUAL-type kinetics are nonrelativistic; relativistic embedding may sit inside or outside pure Horndeski |
| \(c_T=c\) | Forced by data | Built-in (Einstein–Hilbert + no \(G_4(X)/G_5\)) |
| MOND-like weak field | Not generic | Targeted via nonlinear \(F(X/a_\Psi^2)\) |
| Scale \(a_\Psi\propto H\) | Not automatic | Imposed by clock identification |

**Caution:** Fully relativistic nonlinear MOND kinetics are **not automatically Horndeski**. AQUAL is a nonrelativistic limit; a covariantization might require beyond-Horndeski terms or an effective description valid only in the quasi-static galactic regime. That must be tracked when claiming second-order healthy EOM at all scales.

---

## Part III — Combined implications for the program

1. **Do not lean on Brans–Dicke \(\omega\) formulas** for the R-field PPN claim; the model is metric-coupled nonlinear-kinetic, not classic ST slip.
2. **Honor GW170817:** any future relativistic upgrade must keep \(\alpha_T=0\) at late times — no \(G_4(X)\) or \(G_5\) without a demonstrated loophole.
3. **Horndeski is a constraint filter**, not a construction recipe for MOND: surviving Horndeski pieces rarely yield a RAR by themselves.
4. **Binding local test remains EFE/Cassini quadrupole** for the AQUAL-like sector; classic PPN \(\gamma\) is the secondary check once a full weak-field expansion exists.
5. **Disformal / vector extensions** exit the safe Horndeski+
metric-matter corner and re-import TeVeS-type risks already flagged.

---

## Bottom line

Scalar–tensor PPN derivations explain why massless Jordan-frame scalars need large \(\omega\) or a mass; the minimal R-field action **sidesteps** that channel by metric coupling and high-\(g\) recovery, but inherits the **MOND EFE quadrupole problem**. Horndeski after GW170817 forbids most tensor-speed-modifying kinetics; the R-field baseline already respects \(c_T=c\). A healthy relativistic completion must stay inside the post-GW170817 allowed set while still producing the derived simple IF and live scale \(a_\Psi=cH/\mathcal{R}\).
