# Derivation of \(a_\Psi\) from \(\mathcal{R}\) and the Six Laws

Date: 2026-12-26

Goal: predict the R-field acceleration scale \(a_\Psi\) **without** inserting MOND's \(a_0\) by hand.

---

## 1. Inputs from the locked framework

| Symbol | Meaning |
|--------|--------|
| \(\mathcal{R}\approx 5.36\) | Dimensionless occupancy / residual ratio (Laws 3, 6 + calibration) |
| \(\tau\) | Equal-phase clock period (Law 2) |
| \(\Sigma_0\) | Characteristic baryonic surface density (nesting / disk scale, Law 6) |
| Fixed-volume + flux continuity | Link local clocks to global expansion (Laws 1, 4) |

Homogeneous tracking already requires the R-field to know about the **cosmic expansion rate** once flux continuity is imposed across nested shells that participate in Hubble flow.

---

## 2. Cosmological acceleration scale

The only acceleration constructible from \((c, H_0)\) is

\[
a_{\mathrm{cos}} := c H_0.
\]

With \(H_0 \approx 70\,\mathrm{km\,s^{-1}\,Mpc^{-1}}\):

\[
a_{\mathrm{cos}} \approx 6.8\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]

Empirically, MOND's \(a_0\) satisfies the long-known coincidence

\[
a_0 \sim c H_0 / 2\pi \approx 1.1\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]

The R-field program must either **derive** that factor or replace it with a factor built from \(\mathcal{R}\).

---

## 3. Candidate derivations

### Candidate A — Residual dilution of cosmic acceleration

If the R-field's geometric response is diluted by the occupancy ratio when mapping cosmic expansion into a local acceleration scale,

\[
\boxed{a_\Psi^{(A)} = \frac{c H_0}{\mathcal{R}}.}
\]

Numerically:

\[
a_\Psi^{(A)} \approx \frac{6.8\times 10^{-10}}{5.36} \approx 1.27\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]

**Comparison:** MOND \(a_0 = 1.2\times 10^{-10}\,\mathrm{m\,s^{-2}}\).  
**Relative offset:** \(\sim 6\%\) — within typical \(H_0\) and \(\mathcal{R}\) calibration uncertainty.

**Law content:** Law 4 (flux continuity from nested shells into Hubble flow) + Law 3/6 (\(\mathcal{R}\) as continuum-to-baryon occupancy). No free galactic parameter.

### Candidate B — Clock factor \(2\pi\)

Equal-phase clock (Law 2) introduces a radian full-cycle factor. If the geometric response averages over a full active+pause cycle,

\[
a_\Psi^{(B)} = \frac{c H_0}{2\pi} \approx 1.08\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]

This matches \(a_0\) closely but **does not use \(\mathcal{R}\)** — so it is not an R-field prediction unless \(2\pi\) is later identified with a derived function of \(\mathcal{R}\) (e.g. if calibration forced \(\mathcal{R}\sim 2\pi\), which it does not: \(5.36\neq 6.28\)).

### Candidate C — Surface-density route

\[
a_\Psi^{(C)} = \frac{2\pi G\Sigma_0}{\mathcal{R}}.
\]

For \(\Sigma_0 = 10\,M_\odot/\mathrm{pc}^2\): \(\sim 1.6\times 10^{-12}\) (too small).  
For \(\Sigma_0 = 100\,M_\odot/\mathrm{pc}^2\): \(\sim 1.6\times 10^{-11}\) (still low).  
Requires a universal \(\Sigma_0\) near a few \(\times 10^2\,M_\odot/\mathrm{pc}^2\) to approach \(a_0\), which is not preferred as a first-principles input.

### Candidate D — Mixed geometric mean

\[
a_\Psi^{(D)} = \sqrt{\frac{(2\pi G\Sigma_0)\,c H_0}{\mathcal{R}}}.
\]

Gives \(\sim (0.3\text{--}1.1)\times 10^{-10}\) across plausible \(\Sigma_0\), but reintroduces a free surface-density choice.

---

## 4. Preferred expression

**Adopt Candidate A as the working derivation:**

\[
\boxed{a_\Psi = \frac{c H_0}{\mathcal{R}} \approx 1.27\times 10^{-10}\,\mathrm{m\,s^{-2}}
\quad(\mathcal{R}=5.36,\ H_0=70)}.
\]

### Why this is the cleanest

1. Uses **only** \((c, H_0, \mathcal{R})\) — no galactic \(\Sigma_0\) fit.  
2. \(\mathcal{R}\) enters exactly as the dilution of cosmic acceleration into the local geometric response scale.  
3. Numerical match to \(a_0\) is nontrivial (not forced by construction of \(\mathcal{R}\) from SPARC kinematics — \(\mathcal{R}\) was locked from residual bookkeeping / cosmology-oriented calibration).  
4. Law 2 can still refine the prefactor (e.g. \(c H_0/\mathcal{R}\) vs \(c H_0/(2\pi)\) vs \(c H_0/(\mathcal{R}/\eta)\)) once the active/pause averaging is derived more carefully.

### Sensitivity

| \(H_0\) | \(\mathcal{R}\) | \(a_\Psi\) |
|--------|---------------|-----------|
| 67.4 | 5.36 | \(1.22\times 10^{-10}\) |
| 70 | 5.36 | \(1.27\times 10^{-10}\) |
| 73 | 5.36 | \(1.32\times 10^{-10}\) |
| 70 | 5.0 | \(1.36\times 10^{-10}\) |
| 70 | 6.0 | \(1.13\times 10^{-10}\) |

All remain inside the observational band used for MOND \(a_0\).

---

## 5. Consequences for the weak-field IF

With

\[
g = g_b\,\nu\!\left(\frac{g_b}{a_\Psi}\right),
\qquad
\nu(y)=\tfrac12+\sqrt{\tfrac14+\frac1y},
\qquad
a_\Psi = \frac{c H_0}{\mathcal{R}},
\]

the galactic kinematics become **MOND simple IF with a predicted scale**.  
On SPARC this will perform essentially as MOND (already competitive), with a sharp, falsifiable claim:

> If future consensus \((H_0,\mathcal{R})\) move so that \(c H_0/\mathcal{R}\) departs from the RAR scale by \(\gg 20\%\), the R-field scale derivation fails.

---

## 6. What is still not derived

| Item | Status |
|------|--------|
| Why the IF shape is exactly the simple \(\nu\) | Assumed from AQUAL kinetics; not forced by cone algebra alone |
| Active/pause factor \(\eta\) replacing 1 in \(c H_0/(\eta\mathcal{R})\) | Open (Law 2) |
| Full relativistic action with GW constraints | Open |
| Cluster-scale residual without extra mass | Open (shared with MOND/TeVeS) |

---

## 7. Bottom line

**Derived working scale:**

\[
a_\Psi = \frac{c H_0}{\mathcal{R}} \simeq 1.27\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]

This is the first place in the program where **galactic acceleration scale**, **cosmic expansion**, and **locked \(\mathcal{R}\)** meet in one formula. It elevates the R-field from “MOND with a story” to **MOND-shaped response with a predicted scale** fixed by \((c,H_0,\mathcal{R})\).

Next empirical check: treat \(a_\Psi = c H_0/\mathcal{R}\) as frozen and re-score SPARC against free-\(a_0\) MOND; expect near-equivalence today, divergence only if \(H_0\) or \(\mathcal{R}\) are revised substantially.
