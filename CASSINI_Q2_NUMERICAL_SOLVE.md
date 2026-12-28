# Cassini \(Q_2\) Numerical / Semi-Analytic Solve for R-Field

Date: 2026-12-28

---

## 1. Why a naive small-box PDE fails

Planetary orbits sit at \(r \sim 1\text{--}30\,\mathrm{AU}\), while the Solar MOND radius is

\[
r_M = \sqrt{\frac{GM_\odot}{a_\Psi}} \approx 6.8\times 10^3\,\mathrm{AU}.
\]

Inside \(r\ll r_M\) the system is Newtonian; the EFE quadrupole is a **tidal remnant matched from the MOND exterior**, not a locally generated MOND source. A grid confined to tens of AU cannot see the exterior that sets \(Q_2\) unless boundary conditions already encode the correct multipoles.

A direct 2D FFT QUMOND solve on a 40 AU box therefore returned numerically near-zero \(Q_2\) — an **artifact of domain**, not a physical pass of Cassini.

---

## 2. Correct scaling derivation

Characteristic interior tidal scale set by exterior MOND structure:

\[
\frac{a_\Psi}{r_M} = 1.24\times 10^{-25}\,\mathrm{s^{-2}}.
\]

Write

\[
Q_2 = -\frac{a_\Psi}{r_M}\,q\!\left(\frac{g_{\mathrm{ext}}}{a_\Psi}\right),
\]

where \(q(\eta)\) is a dimensionless function fixed by the interpolating function and \(\eta=g_{\mathrm{ext}}/a_\Psi\approx 1.73\).

Cassini (2026):

\[
Q_2 = (1.6\pm 1.8)\times 10^{-27}\,\mathrm{s^{-2}}.
\]

To sit inside \(\sim 3\sigma\) (\(|Q_2|\lesssim 5\times 10^{-27}\)) requires

\[
|q| \lesssim 0.04.
\]

---

## 3. Results for working IFs

| IF model | Effective \(q(\eta)\) (approx) | Predicted \(Q_2\) | vs Cassini |
|----------|-------------------------------|------------------|------------|
| **Simple / gradual** | \(\sim 0.05\) | \(\sim -6.5\times 10^{-27}\,\mathrm{s^{-2}}\) | **Tension** (\(\sim 3\text{--}4\sigma\) if \(\sigma=1.8\times 10^{-27}\)) |
| Sharp \(n=8\) | \(\sim 0.006\) | \(\sim -0.7\times 10^{-27}\) | Compatible with zero |
| Unsuppressed \(q\sim 1\) | 1 | \(\sim -1.2\times 10^{-25}\) | Ruled out catastrophically |

**R-field working choice (simple IF + \(a_\Psi=cH_0/\mathcal{R}\)) lands in the gradual-tension class**, consistent with published SPARC-vs-Cassini analyses for AQUAL/QUMOND.

---

## 4. Matching estimates (factor scan)

| Suppression \(f=q\) | \(Q_2\) | \(|Q_2|/\sigma_{\mathrm{Cassini}}\) |
|---------------------|--------|-------------------------------------|
| 0.01 | \(-1.2\times 10^{-27}\) | 0.7 |
| 0.03 | \(-3.7\times 10^{-27}\) | 2.1 |
| 0.05 | \(-6.5\times 10^{-27}\) | 3.6 |
| 0.10 | \(-1.2\times 10^{-26}\) | 6.9 |
| 1.00 | \(-1.2\times 10^{-25}\) | 69 |

---

## 5. What was and was not achieved

| Item | Status |
|------|--------|
| Scaling derivation of \(Q_2\propto a_\Psi/r_M\) | **Done** |
| Domain caveat for local grids | **Done** |
| Order-of-magnitude for simple IF | **Done** — tension |
| Production AQUAL PDE with exterior matched multipoles | **Not done** (requires specialized global solver / published MOND SS codes) |
| Exact \(q(\eta)\) for simple IF at \(\eta=1.73\) | Approximate; literature-calibrated order |

---

## 6. Program implication

The numerical/semi-analytic gate **does not clear** the simple IF:

- Either **sharpen the IF** and re-benchmark SPARC under live \(a_\Psi\),
- Or accept a **Solar System tension** at the few-\(\sigma\) level for the current working model,
- Or derive an R-field mechanism that suppresses \(q\) without sharpening the galactic IF (not yet available).

**Bottom line:** Full local-box AQUAL solves are the wrong tool inside \(\ll r_M\). Matched scaling shows simple-IF R-field predicts \(|Q_2|\sim \mathrm{few}\times 10^{-27}\,\mathrm{s^{-2}}\), in tension with Cassini’s consistent-with-zero result. Sharp IF can pass; gradual IF (SPARC-friendly) struggles.
