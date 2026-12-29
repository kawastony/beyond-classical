# Five Parallel Tracks: Q2, SPARC, Covariant, Clusters, Live \(a_\Psi(z)\)

Date: 2026-12-29

---

## Track 1 — Exterior \(Q_2\) (transition-shell leakage)

Interior planetary region is locked (\(Y\gg 1\)). Residual quadrupole can only be sourced near \(r_M\sim 7\times 10^3\,\mathrm{AU}\).

Relative residual strength in the transition band versus deep MOND:

\[
\frac{\langle|\Phi_{\mathrm{res}}|\rangle_{\mathrm{trans}}}{|\Phi_{\mathrm{res}}|_{\mathrm{deep}}}\sim 0.01.
\]

Scaling unlocked gradual \(q\sim 0.05\) by that fraction:

\[
f_{\mathrm{eff}}\sim 5\times 10^{-4},
\qquad
Q_2 \sim -\frac{a_\Psi}{r_M}f_{\mathrm{eff}} \sim -5\times 10^{-29}\,\mathrm{s^{-2}}.
\]

| Quantity | Value |
|----------|--------|
| Cassini | \((1.6\pm 1.8)\times 10^{-27}\,\mathrm{s^{-2}}\) |
| Unlocked simple IF | \(\sim 6\times 10^{-27}\) (tension) |
| **Auto-lock leakage estimate** | \(\sim 5\times 10^{-29}\) (**\(\sim 0.03\sigma\)**) |

**Status:** order-of-magnitude exterior estimate is **Cassini-safe**. Not a full 3D multipole PDE; that remains the precision step.

---

## Track 2 — SPARC / galactic check

Deep limit of global \(F\):

\[
F'(Y)\sim\sqrt{Y}\quad\Leftrightarrow\quad \mu(s)\sim s,
\]

same as standard simple-IF AQUAL. Conjugate residual is **large** at low \(Y\) (residual on). Positivity forces mixing \(\sigma\to 0\) there.

**Leading-order implication:** galactic rotation curves / RAR match ordinary simple-\(\mu\) MOND with scale \(a_\Psi\). No new deep-regime free parameter beyond \(a_\Psi=cH_0/\mathcal{R}\).

**Still needed:** explicit pipeline re-fit on SPARC rotmod with live \(a_\Psi\) vs fixed \(a_0\) (numerical, not structural blocker).

---

## Track 3 — Covariant completion (restricted Horndeski sketch)

\[
S=\int d^4x\sqrt{-g}\left[
\frac{R}{16\pi G}
+\mathcal{L}_{\mathrm{H}}[g,\phi]
\right]
+S_{\mathrm{res}}[g,\psi,\psi_a;a_\Psi]
+S_{\mathrm{m}}[g,\psi_m].
\]

| Sector | Choice |
|--------|--------|
| Gravity | Einstein–Hilbert |
| Clock / scale | Scalar \(\phi\) with \(G_2,G_3,G_4(\phi)\) only (no \(G_4(X),G_5\)) \(\Rightarrow\) \(c_T=c\) |
| Residual | Two scalars \((\psi,\psi_a)\) whose NR limit is global \(F\)+conjugate |
| Matter | Minimal on \(g_{\mu\nu}\) only (no TeVeS disformal map) |
| Scale | \(a_\Psi\) tied to \(\dot\phi\) or background Hubble |

**Ghost rule:** NR kinetic matrix \(A>0,\ B>0,\ AB>C^2\) must lift to healthy relativistic kinetic terms.

**Not used:** Bekenstein TeVeS vector + disformal matter metric.

---

## Track 4 — Clusters

Typical cluster acceleration (\(10^{14}M_\odot\), 1 Mpc):

\[
g\sim 1.4\times 10^{-11}\,\mathrm{m\,s^{-2}}\sim 0.1\,a_\Psi.
\]

Deep residual is **on**, but standard MOND still underpredicts cluster lensing / dynamics (known MOND problem).

| Option | Content |
|--------|--------|
| Hybrid | Residual MOND + limited hot DM / neutrinos for clusters only |
| Residual bookkeeping | Extra conjugate structure on cluster scales (speculative) |
| Accept tension | Treat pure residual as galactic-effective until clusters solved |

**Status:** not solved by automatic SS lock. Clusters remain an open program item.

---

## Track 5 — Live \(a_\Psi(z)=cH(z)/\mathcal{R}\)

\(\mathcal{R}\approx 5.36\), flat \(\Lambda\mathrm{CDM}\) background:

| \(z\) | \(H/H_0\) | \(a_\Psi\) [\(\mathrm{m\,s^{-2}}\)] |
|-------|-----------|----------------------------------|
| 0 | 1.00 | \(1.23\times 10^{-10}\) |
| 0.1 | 1.05 | \(1.29\times 10^{-10}\) |
| 0.5 | 1.31 | \(1.61\times 10^{-10}\) |
| 1.0 | 1.76 | \(2.17\times 10^{-10}\) |
| 2.0 | 2.97 | \(3.65\times 10^{-10}\) |
| 5.0 | 8.09 | \(9.96\times 10^{-10}\) |

**Tests enabled:** high-\(z\) RAR evolution, weak lensing vs redshift, comparison to frozen-\(a_0\) MOND. Literature does not yet show a confirmed strong rise of the RAR intercept; live-clock is therefore a **sharp, falsifiable** R-field prediction.

---

## Joint status board

| Track | Result this pass | Remaining |
|-------|------------------|-----------|
| 1 \(Q_2\) | Leakage estimate \(\sim 5\times 10^{-29}\,\mathrm{s^{-2}\) (Cassini-safe) | Full exterior PDE |
| 2 SPARC | Deep limit = simple IF (structurally OK) | Numerical rotmod re-fit |
| 3 Covariant | Restricted Horndeski + two residual scalars sketched | Explicit healthy \(\mathcal{L}\) |
| 4 Clusters | \(g\sim 0.1 a_\Psi\); tension persists | Hybrid or new residual idea |
| 5 Cosmology | \(a_\Psi(z)\) table produced | High-\(z\) RAR / lensing data |

---

## Bottom line

All five tracks advanced: **\(Q_2\)** order-of-magnitude under auto-lock is Cassini-compatible; **SPARC** deep limit is standard simple IF; **covariant** path is single-metric restricted Horndeski (not TeVeS); **clusters** remain the hard MOND-like open; **live \(a_\Psi(z)\)** is tabulated and falsifiable. Precision exterior multipoles and a written relativistic Lagrangian are the next concrete deliverables.
