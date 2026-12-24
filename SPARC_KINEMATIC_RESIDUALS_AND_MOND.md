# SPARC Kinematic Residuals and MOND Predictions

Date: 2026-12-24

Data: SPARC `Rotmod_LTG` mass models (Lelli, McGaugh & Schombert 2016), 144 galaxies with usable tables.  
Stellar disk/bulge contributions use the published SPARC Newtonian decomposition (standard \(\Upsilon_{[3.6]}\approx 0.5\) convention in the public files).

---

## Models compared

### 1. Baryons only
\[
v_b^2 = V_{\mathrm{gas}}^2 + V_{\mathrm{disk}}^2 + V_{\mathrm{bul}}^2
\]

### 2. Fixed-\(\mathcal{R}\) residual (naive operational form)
\[
v_{\mathrm{model}}^2(r) = v_b^2(r) + \mathcal{R}\,\langle v_b^2\rangle_{\mathrm{cum}}(r),
\qquad \mathcal{R}=5.36\ \mathrm{fixed}.
\]
Cumulative average taken along the radial sequence in the table. **Zero free halo parameters.**

### 3. MOND (simple interpolating function)
\[
g_b = \frac{v_b^2}{r},\qquad
\nu(y)=\tfrac12+\sqrt{\tfrac14+\frac{1}{y}},\quad y=g_b/a_0,
\]
\[
g_{\mathrm{obs}} = g_b\,\nu(g_b/a_0),\qquad a_0=1.2\times 10^{-10}\,\mathrm{m\,s^{-2}}.
\]
**One universal constant; no per-galaxy halo.**

---

## Sample results (144 galaxies)

| Model | Median reduced \(\chi^2\) | Mean rms residual (km/s) |
|-------|--------------------------|---------------------------|
| Baryons only | 57 | — |
| Fixed-\(\mathcal{R}=5.36\) naive | **224** | **146** |
| MOND simple | **40** | **33** |

Head-to-head \(\chi^2\): MOND better in **126** galaxies; fixed-\(\mathcal{R}\) better in **18**.

Mean bias \(\langle V_{\mathrm{obs}}-V_{\mathcal{R}}\rangle \approx -142\,\mathrm{km/s}\): the naive residual form **systematically overpredicts** rotation speed.

### Where fixed-\(\mathcal{R}\) is competitive (best reduced \(\chi^2\))
Mostly lower-mass / LSB systems, e.g. UGC05918, F568-V1, DDO064, UGC05829, F563-V2, F568-1, UGC01281, NGC6789 — several with red\(\chi^2_{\mathcal{R}}\lesssim 2\) and sometimes better than MOND.

### Where fixed-\(\mathcal{R}\) fails badly
High-mass, high-surface-brightness systems (NGC5055, UGC03546, UGC02953, NGC2903, NGC0891, …): red\(\chi^2\) in the thousands to tens of thousands; rms residuals hundreds of km/s. MOND also struggles in some of these but far less severely under this simple IF.

---

## Interpretation (honest)

1. **The naive cumulative-\(v_b^2\) implementation of residual density is not viable as a universal fixed-\(\mathcal{R}\) rotation-curve model across SPARC.** It over-boosts velocities, especially where baryons are already nearly maximal.
2. This does **not** automatically kill residual density as a continuum concept, but it **falsifies this particular operational map**
   \[
   v^2 \mapsto v_b^2 + \mathcal{R}\langle v_b^2\rangle_{\mathrm{cum}}
   \]
   as a drop-in replacement for halo/MOND formulas on the full sample.
3. Possible repairs (to be tested, not assumed):
   - Apply \(\mathcal{R}\) to **density** then solve Poisson/Jeans, not to \(v^2\) directly.
   - Use a residual that vanishes in the high-acceleration / maximal-disk regime (acceleration-dependent weight), recovering something MOND-like at high \(g\).
   - Recalibrate \(\mathcal{R}\) only in the low-acceleration subset (abandons universality).
   - Cumulative window different from the simple radial average.
4. Until a repaired operator matches SPARC at fixed universal \(\mathcal{R}\), **continuum residual density remains a theoretical structure, not an established kinematic law.**

---

## MOND theoretical predictions (summary)

| Prediction | Status on SPARC-class data |
|------------|----------------------------|
| Deep-MOND \(g\approx\sqrt{a_0 g_b}\) | Supported in low-acceleration regime |
| Newtonian recovery \(g\approx g_b\) at high acceleration | Supported in HSB inner disks |
| Radial acceleration relation (RAR) tight scatter | Observed; \(a_0\sim 1.2\times 10^{-10}\,\mathrm{m\,s^{-2}}\) |
| Baryonic Tully–Fisher slope \(\approx 4\) | Approximately observed |
| Universal \(a_0\) galaxy-by-galaxy | Population RAR tight; individual preferred \(a_0\) still scatters (known tension in recent full-sample MCMC) |
| Failures | Massive bulge-dominated / HSB systems; external field effect tests ongoing |

MOND remains the stronger **empirical** descriptor of SPARC kinematics under standard simple implementations. Recent full-sample work finds MOND vs free NFW roughly split by BIC, with NFW losing on dwarfs and MOND losing on some massive HSB galaxies.

---

## Relation to the dual-track program

| Track | Update |
|-------|--------|
| **B continuum residual** | Naive fixed-\(\mathcal{R}\) on SPARC **fails** sample-wide. Next: density-based or acceleration-gated residual operator. |
| **A spectral T1** | Unchanged; still a subdominant-search protocol. |
| Theory locks on \(\mathcal{R}\) | Cosmological / bookkeeping meaning can survive; **kinematic map must be rewritten**. |

---

## Bottom line

SPARC kinematic residual analysis with the current fixed-\(\mathcal{R}\) formula produces large systematic overprediction (median red\(\chi^2\sim 220\) vs MOND \(\sim 40\)). MOND’s theoretical predictions remain the better empirical match on this sample. The residual-density program needs a **revised kinematic operator**, not a claim of success from the naive cumulative form.
