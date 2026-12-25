# Derivation of \(a_\Psi\) from \(\mathcal{R}\) and the Six Laws

Date: 2026-12-26

Goal: predict the R-field acceleration scale \(a_\Psi\) **without** inserting the empirical MOND \(a_0\) by hand.

---

## 1. Available scales from the six laws

| Law | Scale it can supply |
|-----|---------------------|
| **2 Equal-phase clock** | Base period \(\tau\) or frequency \(\omega_0=2\pi/\tau\). Cosmological realization: Hubble time \(H_0^{-1}\) as the longest coherent pause/active calendar. |
| **6 Nesting + fixed circumference** | Characteristic surface density \(\Sigma_\star\) of a nested baryonic sheet, or critical \(\Sigma\) where occupation switches. |
| **1 Fixed volume** | Relates length and opening angle; does not by itself give an acceleration. |
| **4 Flux continuity** | Conserves radial structure; converts density to surface density via geometry. |
| **\(\mathcal{R}\)** | Dimensionless occupancy ratio (locked). |

Acceleration has dimensions \(L/T^2\). Combinations that yield acceleration:

\[
a \sim \frac{L}{T^2},\quad
a \sim G\Sigma,\quad
a \sim \frac{c}{T},\quad
a \sim c H.
\]

---

## 2. Candidate formulae

### C1 — Surface-density family

\[
a_\Psi^{(1)} = \chi\,\mathcal{R}\, G\Sigma_0
\qquad\text{or}\qquad
a_\Psi^{(1')} = \chi\,\frac{G\Sigma_0}{\mathcal{R}}.
\]

For \(\Sigma_0 = 100\,M_\odot/\mathrm{pc}^2\) (MW-like):
\[
\mathcal{R} G\Sigma_0 \approx 0.62\,a_0,\quad
G\Sigma_0/\mathcal{R} \approx 0.02\,a_0.
\]
For MOND critical surface density \(\Sigma_{\mathrm{crit}}=a_0/G \approx 861\,M_\odot/\mathrm{pc}^2\):
\[
G\Sigma_{\mathrm{crit}} = a_0
\]
by definition — using that \(\Sigma\) **inserts** \(a_0\), so it is not a prediction.

**Verdict on C1:** Galaxy-dependent unless a universal \(\Sigma_0\) is derived from nesting. Not yet predictive of a single \(a_0\).

### C2 — Cosmological clock family (Law 2)

Identify the equal-phase cosmic calendar with the Hubble time:

\[
\tau_{\mathrm{cos}} \sim H_0^{-1}.
\]

Then

\[
a_\Psi^{(2)} = \chi\, c H_0
\qquad\text{or}\qquad
a_\Psi^{(2\mathcal{R})} = \chi\,\frac{c H_0}{\mathcal{R}}
\qquad\text{or}\qquad
a_\Psi^{(2\mathcal{R}+)} = \chi\,\mathcal{R}\, c H_0.
\]

**Numerical values** (\(H_0 = 70\,\mathrm{km\,s^{-1}\,Mpc^{-1}}\)):

| Formula | Value (m/s\(^2\)) | Ratio to \(a_0=1.2\times 10^{-10}\) |
|---------|------------------|-------------------------------------|
| \(c H_0\) | \(6.8\times 10^{-10}\) | \(5.7\) |
| \(c H_0 / 2\pi\) | \(1.08\times 10^{-10}\) | \(0.90\) |
| \(\boldsymbol{c H_0 / \mathcal{R}}\) | \(\boldsymbol{1.27\times 10^{-10}}\) | \(\boldsymbol{1.06}\) |
| \(\mathcal{R}\, c H_0\) | \(3.6\times 10^{-9}\) | \(30\) |

**Leading candidate:**

\[
\boxed{a_\Psi = \frac{c H_0}{\mathcal{R}}}
\]

with \(\mathcal{R}=5.36\). This lands **within \(\sim 6\%\) of the empirical MOND \(a_0\)** for standard \(H_0\), with **no free galactic parameter**.

### C3 — Mixed clock × surface

\[
a_\Psi^{(3)} = \sqrt{(c H_0)\,(G\Sigma_0)}
\]

varies with galaxy and is not universal. Discarded as primary scale.

---

## 3. Theoretical reading of \(a_\Psi = c H_0 / \mathcal{R}\)

1. **Law 2:** the cosmic equal-phase clock supplies \(H_0\) (or \(c H_0\) as the only acceleration built from \(c\) and \(H_0\)).
2. **\(\mathcal{R}\):** divides that cosmic acceleration by the occupancy ratio so the **local geometric response scale** is the cosmic scale diluted by the continuum-to-baryon bookkeeping factor.
3. **Milgrom coincidence** (\(a_0 \sim c H_0\)) is refined to
   \[
   a_0 \simeq \frac{c H_0}{\mathcal{R}},
   \]
   which is a **sharper** statement: the observed galactic acceleration scale is the Hubble acceleration reduced by the same residual ratio that governs cosmological density bookkeeping.
4. **No insertion of \(a_0\):** input is \((c, H_0, \mathcal{R})\); output is \(a_\Psi\).

### Caveats (must stay explicit)

- Uses present-day \(H_0\). A deeper derivation should replace \(H_0\) by a clock fixed at a preferred epoch (e.g. equality, or a Law-2 invariant), or accept slow drift of \(a_\Psi\).
- \(\chi=1\) is the simplest choice; O(1) factors from \(2\pi\), nesting multiplicity, or Jacobian conventions remain open.
- Agreement at the \(6\%\) level with one choice of \(H_0\) is **encouraging numerology until** the same formula is forced by the action, not selected after looking at \(a_0\).

---

## 4. Operational IF with derived scale

\[
g = g_b\,\nu\!\left(\frac{g_b}{a_\Psi}\right),
\qquad
\nu(y)=\tfrac12+\sqrt{\tfrac14+\frac{1}{y}},
\qquad
a_\Psi = \frac{c H_0}{\mathcal{R}}.
\]

With \(\mathcal{R}=5.36\) and \(H_0=70\):

\[
a_\Psi \approx 1.27\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]

This is numerically interchangeable with standard MOND simple IF on SPARC **for this \(H_0\)**. The predictive content is the **link**

\[
a_\Psi(\mathcal{R}, H_0) = c H_0 / \mathcal{R},
\]

not a new curve shape.

---

## 5. Falsification routes

| Test | Failure mode |
|------|----------------|
| Independent \(H_0\) and RAR \(a_0\) | If \(a_0 \cdot \mathcal{R} / (c H_0)\) drifts far from 1 as measurements tighten |
| Redshift evolution | If galactic RAR scale is constant while \(H(z)\) changes and no preferred-epoch clock is defined |
| Action-level derivation | If no consistent \(\mathcal{L}_\Psi\) produces \(a_\Psi \propto c H/\mathcal{R}\) |
| SPARC with forced \(a_\Psi(H_0,\mathcal{R})\) | Same as MOND for current numbers; distinguishes only when \(H_0\) or \(\mathcal{R}\) changes |

---

## 6. Status

| Item | State |
|------|--------|
| Candidate formula | \(a_\Psi = c H_0 / \mathcal{R}\) |
| Numerical match to \(a_0\) | \(\sim 6\%\) for \(H_0=70\), \(\mathcal{R}=5.36\) |
| Six-law motivation | Law 2 cosmic clock + locked \(\mathcal{R}\) |
| Derived from action | **Not yet** — kinematic/dimensional derivation |
| SPARC shape | Same as MOND simple IF at this \(a_\Psi\) |

**Bottom line:** The proposed derivation gives a concrete, nearly \(a_0\)-matching scale
\[
a_\Psi = \frac{c H_0}{\mathcal{R}}
\]
from the cosmic equal-phase clock and the residual ratio. It elevates the Milgrom coincidence to a relation involving \(\mathcal{R}\). The remaining gap is an action-level reason why the coefficient is exactly \(1/\mathcal{R}\) rather than another O(1) factor.
