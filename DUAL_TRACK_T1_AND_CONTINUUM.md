# Dual Track: Subdominant T1 Search + Continuum Residual Tests

Date: 2026-12-24

Both options pursued in parallel.

---

## Track A — Subdominant \(p=+1\) term after plasma + GR subtraction

### Protocol

1. Simultaneous (or near-simultaneous) multi-frequency fractional offsets \(\delta\omega/\omega\) at \(\ge 3\) frequencies.
2. Nested fit:
   - **Reduced:** plasma \(A_{\mathrm{pl}}\omega^{-2} + A_{\mathrm{GR}}\)
   - **Full:** plasma + GR + residual \(A_{\mathrm{res}}\omega^{+1}\)
3. Detection statistic: \(\Delta\chi^2 = \chi^2_{\mathrm{red}}-\chi^2_{\mathrm{full}}\) with positive \(A_{\mathrm{res}}\).
4. Require recovery of injected \(A_{\mathrm{res}}\) in synthetic trials before claiming real detections.

### Synthetic injection–recovery (this run)

Noise \(\sigma = 2\times 10^{-7}\); plasma \(A_{\mathrm{pl}}=4\times 10^{-6}\); GR \(A_{\mathrm{GR}}=1\times 10^{-6}\); six frequency channels.

| \(A_{\mathrm{res}}\) true | Mean fitted | Mean \(\Delta\chi^2\) | Detection rate |
|---------------------------|-------------|----------------------|----------------|
| 0 | \(\sim 10^{-8}\) | 1.2 | 0% |
| \(1\times 10^{-7}\) | \(1.1\times 10^{-7}\) | 1.4 | \(\sim 0\)% |
| \(3\times 10^{-7}\) | \(2.8\times 10^{-7}\) | 4.5 | 14% |
| \(1\times 10^{-6}\) | \(1.0\times 10^{-6}\) | 46 | **100%** |
| \(3\times 10^{-6}\) | \(3.0\times 10^{-6}\) | 399 | **100%** |

**Sensitivity floor (this noise model):** reliable recovery for \(|A_{\mathrm{res}}|\gtrsim 10^{-6}\) fractional; marginal near a few \(\times 10^{-7}\).

### Practical search design

| Item | Choice |
|------|--------|
| Sources | Pulsars / FRBs with wide simultaneous bandwidth; optical multi-line AGN only if plasma control is excellent |
| First step | Fit plasma+GR only; archive residuals |
| Second step | Add \(A_{\mathrm{res}}\omega^{+1}\); demand \(\Delta\chi^2\) calibration from injections |
| Systematics | Chromatic DM, profile evolution, scattering — must be modeled or residual claim fails |
| Relation to continuum theory | Even a null sets an upper bound on frequency coupling \(\alpha\); does not refute fixed-\(\mathcal{R}\) continuum residual |

### Track A status

**Protocol ready.** No real residual detection. Public radio data remain plasma-dominated; this track is a **constrained search + upper-limit machine**, not a current positive claim.

---

## Track B — Continuum residual / kinematics (frequency coupling not required)

### Fixed-\(\mathcal{R}\) continuum model

\[
v_{\mathrm{model}}^2(r) = v_b^2(r) + \mathcal{R}\,\langle v_b^2\rangle_{\mathrm{cum}}(r),
\qquad \mathcal{R}=5.36\ \mathrm{(fixed)}.
\]

No per-galaxy halo concentration. Rival: baryons + NFW with free \((v_0, r_s)\).

### Synthetic pilot (residual form as truth)

| Model | Free halo params | Mean \(\chi^2\) |
|-------|------------------|----------------|
| Fixed-\(\mathcal{R}\) residual | **0** | 38.3 |
| Best NFW grid | **2** | 45.0 |

When the residual cumulative form is the true generator of the mock data, fixed-\(\mathcal{R}\) competes with (and here beats average) a 2-parameter NFW **without** halo freedom.

### Empirical path (real data)

1. **SPARC** public mass models: apply fixed-\(\mathcal{R}\) residual; report sample \(\chi^2\), bias in outer slope, vs NFW/MOND baselines.  
2. **Tight morphology class** (DDO50, DDO70, NGC4214): kinematic residual-on-ridge test when real mom1 is available (still frozen pending authentic XMOM1).  
3. **LITTLE THINGS / THINGS** continuum mom0 already scored; morphology is input, not the residual-density claim itself.

### Track B status

**Higher leverage for the core theory.** Continuum residual density does not need spectral coupling. Synthetic pilot shows fixed-\(\mathcal{R}\) is falsifiable and competitive when its functional form is correct. Next real step: SPARC fixed-\(\mathcal{R}\) run on public Table 2 files.

---

## How the tracks interact

| Outcome | Interpretation |
|---------|----------------|
| T1 null + SPARC fixed-\(\mathcal{R}\) success | Continuum residual viable; frequency coupling weak |
| T1 detection + SPARC failure | Spectral coupling odd; continuum form wrong |
| Both null | Tighten or retire residual-density gravity reading |
| Both positive | Strongest joint support (still need kinematics) |

---

## Immediate priorities

1. **Track B:** implement SPARC fixed-\(\mathcal{R}\) likelihood on public mass models (no frequency physics required).  
2. **Track A:** publish injection-calibrated upper limits on \(A_{\mathrm{res}}\) for any simultaneous multi-frequency set used; do not claim detection without \(\Delta\chi^2\) calibration.  
3. **Kinematics:** still gated on real LITTLE THINGS XMOM1 for tight dwarfs.

**Bottom line:** Both tracks are active. Track A is a sensitivity-limited search protocol with a clear noise floor in simulation. Track B is the main empirical spine for residual density and is ready for SPARC-scale execution.
