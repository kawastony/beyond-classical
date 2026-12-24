# Frequency Coupling in the Residual Operator

Date: 2026-12-24

Derivation of how carrier frequency enters the phase-mismatch residual operator, starting from Laws 2 and 5 and the existing operator definition.

---

## 0. Starting objects (already locked)

- Equal-phase clock (Law 2): base period \(\tau\), base frequency

\[
\omega_0 := \frac{2\pi}{\tau}.
\]

- Coherent reference phase on occupied eigenvalues:

\[
\psi_{\mathrm{coh}}(r,t) = \omega_0 t - k_0 r + \psi_0
\]

(with \(k_0 = \omega_0/c\) on the in-phase lightlike channel, Law 5).

- Phase mismatch:

\[
\Delta\phi(r,t) = \psi(r,t) - \psi_{\mathrm{coh}}(r,t).
\]

- Frequency-blind residual operator (previous form):

\[
\rho_{\mathrm{res}}(r) = \mathcal{R}\,\langle\rho_b\rangle_{\mathrm{cum}}(r)
\quad\text{(uniform mismatch weight)}.
\]

Goal: put **frequency** into this structure without violating the lightlike bound or the locked meaning of \(\mathcal{R}\).

---

## 1. Modal decomposition of the carrier

Expand the carrier phase field in frequency modes about the clock:

\[
\psi(r,t) = \int_0^{\infty}\!d\omega\;\Bigl[\,a(\omega,r)\,e^{-i\omega t}+\mathrm{c.c.}\Bigr].
\]

Each mode has its own local wave number \(k(\omega,r)\) fixed by the propagation rule on the cone. Define the **modal mismatch**

\[
\Delta\phi_\omega(r) := \arg\,a(\omega,r) - \bigl(\omega/\omega_0\bigr)\,\psi_{\mathrm{coh}}^{(0)}(r),
\]

i.e. the phase of mode \(\omega\) relative to the coherent reference **scaled by frequency** so that a pure clock harmonic \(\omega = n\omega_0\) in phase has \(\Delta\phi_\omega = 0\).

**Assumption A1 (clock scaling):** mismatch is measured in units of the Law-2 clock, so different frequencies are compared after scaling by \(\omega/\omega_0\).

---

## 2. Where frequency enters: three consistent channels

Frequency can couple in three places. Only channels that preserve (i) dimensionless \(\mathcal{R}\) and (ii) \(c\) as in-phase bound are kept.

### Channel F1 — Accumulation rate of mismatch

Along a radial path of elongation, phase mismatch for mode \(\omega\) accumulates as

\[
\frac{d\Delta\phi_\omega}{dr} = k(\omega,r) - \frac{\omega}{c_{\mathrm{coh}}(r)},
\]

where \(c_{\mathrm{coh}} = c\) on the matched lightlike channel and \(c_{\mathrm{coh}} < c\) effectively when the mode is driven through residual (out-of-phase sector). Equivalently, define a residual refractive factor \(n_{\mathrm{res}}(r)\ge 1\):

\[
k(\omega,r) = \frac{\omega}{c}\,n_{\mathrm{res}}(r).
\]

Then

\[
\frac{d\Delta\phi_\omega}{dr} = \frac{\omega}{c}\bigl(n_{\mathrm{res}}(r)-1\bigr).
\]

**Consequence:** mismatch **accumulates faster at higher \(\omega\)** for the same residual refractive excess. This is ordinary: optical path difference \(\propto\omega\).

Integrated mismatch from emission point \(r_e\) to observer \(r_o\):

\[
\Delta\phi_\omega(r_o;r_e) = \frac{\omega}{c}\int_{r_e}^{r_o}\bigl(n_{\mathrm{res}}-1\bigr)\,dr.
\]

### Channel F2 — Weight in the residual operator

Promote the mismatch weight to a frequency-dependent kernel:

\[
w_\omega(\Delta\phi_\omega) = 1 - e^{-(\Delta\phi_\omega/\phi_c)^2},
\]

with coherence threshold \(\phi_c\) set by the equal-phase tolerance (fraction of \(2\pi\)). Then the **modal residual density** is

\[
\rho_{\mathrm{res}}(\omega,r)
  = \mathcal{R}\,\frac{1}{V_{\mathrm{cum}}(r)}
    \int_0^r \rho_b(r')\,w_\omega\bigl(\Delta\phi_\omega(r';r')\bigr)\,dV(r').
\]

**Broadband residual** (observable continuum stress) is the mode-weighted integral

\[
\rho_{\mathrm{res}}(r)
  = \int_0^{\infty}\!d\omega\; S(\omega)\,\rho_{\mathrm{res}}(\omega,r),
\]

where \(S(\omega)\) is the source spectrum normalized to \(\int S = 1\). When \(S\) is narrow about \(\omega_0\) and \(w\approx 1\) on the continuum, this collapses to the locked form \(\rho_{\mathrm{res}} = \mathcal{R}\langle\rho_b\rangle_{\mathrm{cum}}\).

### Channel F3 — Observed frequency shift (healing limit)

Define the **coherent reference frequency** at emission as \(\omega_{\mathrm{coh}}\) (clock harmonic or source proper frequency on a matched locus). Along a mismatched path the accumulated phase implies an effective arrival frequency

\[
\omega_{\mathrm{obs}}
  = \omega_{\mathrm{coh}}\left(1 - \alpha\,\overline{\Delta\phi}_\omega\right)
\]

to linear order in a small mismatch parameter \(\alpha\) fixed by the residual operator normalization (dimensions: inverse radians). More invariantly, write

\[
\frac{\omega_{\mathrm{obs}}}{\omega_{\mathrm{coh}}}
  = \frac{d\psi_{\mathrm{coh}}/dt}{d\psi/dt}\Big\vert_{\mathrm{path}}
\]

evaluated along the ray. When residual is **healed** (\(n_{\mathrm{res}}\to 1\), \(\Delta\phi_\omega\to 0\)):

\[
\omega_{\mathrm{obs}} \to \omega_{\mathrm{coh}}.
\]

If during elongation the mode sat at \(\omega_{\mathrm{obs}} < \omega_{\mathrm{coh}}\) (mismatched, residual-loaded), healing produces an **upshift toward \(\omega_{\mathrm{coh}}\)** — this is the precise content of Conjecture H1, now tied to the operator.

**Sign convention (fixed here):** residual loading depresses observed frequency relative to the coherent reference; healing restores it. (Opposite sign would be a different theory choice and must be stated explicitly.)

---

## 3. Assembled frequency-dependent residual operator

\[
\boxed{
\begin{aligned}
\Delta\phi_\omega(r;r_e)
  &= \frac{\omega}{c}\int_{r_e}^{r}(n_{\mathrm{res}}-1)\,ds,\\
\rho_{\mathrm{res}}(\omega,r)
  &= \mathcal{R}\,\langle\rho_b\,w_\omega(\Delta\phi_\omega)\rangle_{\mathrm{cum}}(r),\\
\rho_{\mathrm{res}}(r)
  &= \int d\omega\, S(\omega)\,\rho_{\mathrm{res}}(\omega,r),\\
\frac{\omega_{\mathrm{obs}}}{\omega_{\mathrm{coh}}}
  &= f(\Delta\phi_\omega)\;\xrightarrow{\Delta\phi\to 0}\; 1.
\end{aligned}}
\]

with \(w_\omega\in[0,1]\), \(n_{\mathrm{res}}\ge 1\), and \(f\) monotonic in mismatch with \(f(0)=1\).

**Reduction theorems**
1. **Monochromatic matched:** \(\omega=\omega_0\), \(n_{\mathrm{res}}=1\) \(\Rightarrow\) \(\rho_{\mathrm{res}}=0\) on occupied loci; lightlike Law-5 channel.
2. **Broadband continuum limit:** \(w_\omega\approx 1\) on unoccupied shells \(\Rightarrow\) locked \(\rho_{\mathrm{res}}=\mathcal{R}\langle\rho_b\rangle_{\mathrm{cum}}\).
3. **Healing limit:** \(n_{\mathrm{res}}\to 1\) \(\Rightarrow\) \(\omega_{\mathrm{obs}}\to\omega_{\mathrm{coh}}\) (H1).

---

## 4. Lightlike bound

Signal speed on any channel satisfies

\[
v_{\mathrm{sig}}(\omega,r) = \frac{\omega}{k(\omega,r)} = \frac{c}{n_{\mathrm{res}}(r)} \le c.
\]

Healing increases \(v_{\mathrm{sig}}\) toward \(c\); it never exceeds \(c\). Frequency upshift is a change in the **observed phase rate**, not superluminal propagation.

---

## 5. PE / KE matching (optional energy face)

Identify residual potential energy density with residual stress,

\[
U_{\mathrm{res}} \sim \rho_{\mathrm{res}} c^2,
\]

and ordered kinetic / phase energy of the mode with

\[
K_\omega \sim \hbar\omega\,|a(\omega)|^2
\]

(in a quantum-normalized reading) or the classical wave energy \(\propto\omega^2|a|^2\). Healing converts \(U_{\mathrm{res}}\) into ordered mode energy only if flux continuity (Law 4) and fixed volume (Law 1) allow a transfer term

\[
\partial_t K_\omega = -\partial_t U_{\mathrm{res}} + \nabla\cdot\mathbf{J}_{\mathrm{flux}}.
\]

Then PE\(\to\)KE matching is the statement that the integrated transfer has completed: residual exhausted and mode energy restored to the coherent-frequency budget. This is **consistent** with the operator but is an extra dynamical postulate (energy transfer equation), not forced by kinematics alone.

---

## 6. Differentiating tests

| Prediction | Rival to beat |
|------------|----------------|
| Differential shift \(\delta\omega/\omega \propto \int(n_{\mathrm{res}}-1)ds\) across frequencies from same source | Ordinary dispersion, plasma, standard GR redshift |
| Shift freezes in pause, evolves in active healing | Bulk Doppler alone |
| \(\mathcal{R}\) remains fixed while spectral residuals vary with \(S(\omega)\) | Per-galaxy halo retuning |
| Healing \(\Rightarrow\) upshift toward \(\omega_{\mathrm{coh}}\), never \(v_{\mathrm{sig}}>c\) | Ad hoc blueshift models |

---

## 7. Status

| Item | State |
|------|--------|
| Frequency in mismatch accumulation | Derived (Channel F1) |
| Frequency-dependent residual weight | Defined (Channel F2) |
| Healing \(\Rightarrow\) frequency recovery | Derived as limit of F3; is H1 |
| Full energy-transfer equation PE\(\leftrightarrow\)KE | Optional next layer |
| Observational claim | Not made — derivation only |

**Bottom line:** Frequency couples to residual density by (1) accumulating phase mismatch proportional to \(\omega\), (2) weighting the residual operator with a mismatch kernel \(w_\omega\), and (3) shifting observed frequency relative to the Law-2 coherent reference, recovering that reference when residual is healed. The locked broadband form is the continuum limit of this structure.
