# Real Bullet Scales, QUMOND, MOND Cosmology, and Unsolved Problems

Date: 2026-12-30

Attempt to confront the paste’s unsolved list with published Bullet numbers and MOND cosmological status.

---

## 1. Published Bullet scales (data, not free geometry)

| Quantity | Approximate published value |
|----------|-----------------------------|
| Redshift | \(z=0.296\) |
| Main / sub lensing mass \(\lesssim 250\,\mathrm{kpc}\) | \(\sim (2.3\text{--}2.8)\times 10^{14}\,M_\odot\) |
| Gas–mass peak offset | Tens of arcsec / \(O(100\,\mathrm{kpc})\) |
| Core lensing / baryon ratio | Often \(\sim 7\text{--}9\) |
| Stars as fraction of total | Small (\(f_s\sim 10\%\) of total in some models includes halo modeling) |

Gas carries most **observable** baryons; lensing peaks track galaxies.

---

## 2. Amplitude budget vs residual theory

If effective surface density is

\[
\Sigma_{\mathrm{eff}} = \Sigma_b + \chi\,\Sigma_{\mathrm{res}},\qquad \Sigma_{\mathrm{res}}\sim\Sigma_b,
\]

then

\[
\frac{\Sigma_{\mathrm{eff}}}{\Sigma_b}\sim 1+\chi.
\]

| \(\chi\) (nested leakage class) | Effective / baryon |
|-------------------------------|--------------------|
| 2 | 3 |
| 3 | 4 |
| **Need for Bullet cores** | **\(\sim 7\text{--}9\)** |

**Honest result:** nested leakage at \(\chi\sim 2\text{--}3\) **underproduces** Bullet core amplitude by a factor \(\sim 2\). Memory improves **where** peaks sit; it does not by itself supply the full factor \(\sim 8\).

### Amplitude options (ordered by program preference)

1. Higher effective residual in mergers (stronger nested / multi-halo boost than static clusters).  
2. Collisionless baryonic remnants (IGIMF / stellar remnants) centered on galaxies.  
3. Last-resort residual missing mass (hybrid).

This matches recent MOND/QUMOND Bullet literature: morphology can improve; **residual mass remains**.

---

## 3. QUMOND on Bullet-like data (status)

| Step | Content |
|------|--------|
| Method | Newtonian baryon potential \(\to\) \(\nu\) \(\to\) phantom density \(\to\) lensing potential |
| Literature | Can bias peaks toward galaxies relative to naive baryon tracing; still needs residual mass factor |
| This program’s synthetic control | Instantaneous QUMOND-like stayed gas-centered; memory moved peaks |
| Real published \(\kappa\) fit | **Not performed here** (requires full shear catalogs / lens tools) |

**Claim limit:** QUMOND alone is not shown to clear Bullet; residual+memory helps morphology; amplitude gap persists.

---

## 4. Parameter degeneracies

| Degeneracy | Content |
|------------|--------|
| \(\tau_0\) \(\leftrightarrow\) time since pericenter | Larger memory or earlier snapshot both raise \(m=e^{-t/\tau}\) |
| \(\chi\) \(\leftrightarrow\) remnant baryon fraction | Amplitude can be traded between residual boost and unseen baryons |
| \(f_{\mathrm{geom}}\) \(\leftrightarrow\) multi-cluster ages | Fixing \(\tau_0\) cosmologically breaks part of the degeneracy |

Multi-epoch lensing and a fixed cosmological \(\tau_0=\mathcal{R}/H\times f_{\mathrm{geom}}\) are the intended breakers.

---

## 5. MOND cosmological situations

| Topic | Status in MOND literature | R-field residual angle |
|-------|---------------------------|------------------------|
| Galaxy RAR at \(z\approx 0\) | Strong success | Preserved (simple IF) |
| Early massive galaxies / clusters | Possible MOND advantage (faster growth) | Compatible in spirit |
| Cluster residual mass | Persistent problem | Nested leakage + memory; amplitude still open |
| CMB acoustic peaks | Hard without non-baryonic or special relativistic MOND | Live \(a_\Psi(z)\) not yet a CMB theory |
| Structure growth simulations (e.g. \(\nu\)HDM) | Can overproduce structure / velocities | Warning against naive large-scale MOND |
| Solar System / Cassini | Gradual IF tension | Auto-lock path |
| Live acceleration scale | Rare in standard MOND | **Distinct prediction** \(a_\Psi=cH(z)/\mathcal{R}\) |

**Cosmology bottom line for this program:** galactic success and a falsifiable redshift-dependent scale are assets; **CMB + full large-scale structure** are not yet under control — same class of open problems as the wider MOND program, plus the residual amplitude gap on Bullet cores.

---

## 6. Paste unsolved list — status after this pass

| Unsolved item | Status |
|---------------|--------|
| Real Bullet data fit | **Not done** — published masses used for budget only |
| Published \(\kappa\) reconstruction | **Not done** |
| Actual merger geometry/history | Parameterized, not unique orbit fit |
| Parameter degeneracies | **Identified** |
| Uncertainty propagation | **Not done** |
| Real masses/shapes | **Amplitude shortfall quantified** |
| Outperform CDM/MOG on data | **Not claimed** |

---

## Bottom line

Applying published Bullet mass ratios shows the residual program can address **morphology** (peaks on galaxies via memory) more convincingly than **amplitude** (still short by \(\sim 2\times\) at \(\chi\sim 2\text{--}3\)). QUMOND literature reaches a similar conclusion: offsets possible, residual mass remains. MOND cosmology offers early-structure opportunities but faces CMB and growth challenges; the R-field adds a live \(a_\Psi(z)\) prediction without yet solving those. The next decisive steps remain real shear-based \(\kappa\) fits and an amplitude mechanism beyond static nested leakage.
