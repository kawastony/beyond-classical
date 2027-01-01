# Nested Leakage Models and NGC 1407 Dynamics

Date: 2027-01-01

---

## 1. Nested leakage models (residual amplitude lever)

### 1.1 Motivation

Fixed \(\tau_0\) controls **morphology** (lag). Amplitude of lensing mass requires additional residual density. Nested leakage is the geometric way to boost effective residual **without** retuning \(\tau_0\).

### 1.2 Basic formula

Over \(L\) residual shells (or nested cone layers), each contributing a duty-cycle fraction \(f\in(0,1]\) of coherent residual:

\[
W_L = 1 - (1-f)^L\,.
\]

| Limit | Meaning |
|-------|---------|
| \(f\to 1\) or \(L\to\infty\) | \(W_L\to 1\) — full residual available |
| \(f\ll 1\), small \(L\) | \(W_L\approx Lf\) — linear, weak boost |
| Intermediate | Saturating boost; amplitude lever between morphology-only residual and full floor |

Effective aperture mass:

\[
M_{\rm eff}(<R) = M_b(<R) + W_L\int_{|x|<R}\rho_0\,(1-C)\,dV\,.
\]

### 1.3 Physical reading in cone language

- Each “shell” = residual layer associated with a phase / eigenvalue stage.  
- Rigid shells resist elongation (gravity-like residual).  
- Softening / leakage lets residual density participate in the effective source for \(\Phi\).  
- Nesting = multiple incomplete transitions still contributing to \((1-C)\) before full eigenvalue lock.

Gate and leakage are related but not identical: gate sets **time** response \(\tau(x)\); leakage sets **how much** residual from each layer counts in the integral.

### 1.4 Model variants

| Variant | Rule |
|---------|------|
| **Uniform \(f\)** | Same duty cycle every layer |
| **Depth-dependent \(f_\ell\)** | Deeper (older) layers more rigid: \(f_\ell\) decreases with \(\ell\) |
| **Coherence-coupled** | \(f = f(C)\) — peace/coherence opens leakage |
| **Thresholded** | Leakage only when residual exceeds a floor (nonlinear switch) |

All remain inside the residual dictionary; none automatically fixes numerical amplitude without calibration.

### 1.5 Calibration requirement (unchanged)

To close the Bullet amplitude gap, either:

- constrain \((f,L,\langle 1-C\rangle)\) from independent data (galaxy residuals, SPARC-style), or  
- lock one combination as a second parameter and test on MACS J0025 / Musket Ball.

Nested leakage is a **mechanism**, not yet a finished number.

---

## 2. NGC 1407 dynamics

### 2.1 Role in Eridanus

NGC 1407 is the **central elliptical** of the dominant subgroup in the nearby Eridanus supergroup / Eridanus A group (\(\sim 20\text{--}27\,\mathrm{Mpc}\)). It is the brightest group galaxy and the mass center of the most massive substructure in that assembling complex.

### 2.2 Published dynamical picture

| Quantity | Typical published values |
|----------|--------------------------|
| Stellar mass | \(\log M_* \sim 11.6\text{--}11.8\) |
| Group / virial mass scale | \(\sim (6\text{--}8)\times 10^{13}\,M_\odot\) order (group kinematics); galaxy halo \(\log M_{\rm vir}\sim 13.2\text{--}13.3\) |
| Mass within \(\sim 60\,\mathrm{kpc}\) (GC dynamics) | \(\sim 3\times 10^{12}\,M_\odot\) |
| Velocity dispersion (stars) | Central \(\sigma\sim 300\,\mathrm{km\,s^{-1}}\); declines then rises outward |
| GC kinematics | Dispersion flat/rising to \(\sim 60\,\mathrm{kpc}\); weak outer rotation; orbital anisotropy debated (tangential bias in metal-poor GCs in some studies) |
| Group \(\sigma_v\) | \(\sim 380\text{--}390\,\mathrm{km\,s^{-1}}\) |
| \(M/L\) | High (hundreds in solar units) — DM-dominated halo / group |
| X-ray | Diffuse halo; hydrostatic masses sometimes disagree with GC/stellar dynamics (possible non-equilibrium gas) |

Notable: NGC 1400 lies nearby in projection but is strongly blueshifted (\(\Delta v\sim 1000\,\mathrm{km\,s^{-1}}\)) relative to the group mean — a classic kinematic outlier.

### 2.3 Relevance to residual theory

| Aspect | Comment |
|--------|---------|
| Dissociative merger test | **No** — not a Bullet-like gas vs lensing offset system |
| Amplitude / residual floor laboratory | **Possible later**: nearby, well-studied stellar + GC + X-ray mass profiles at matched radii could constrain a residual floor if baryons are carefully subtracted |
| Nested leakage | Group-scale high \(M/L\) is the kind of number a calibrated \(W_L\) would eventually need to face — but only after Bullet-scale amplitude is under control |
| Priority | **Lower** than multi-merger morphology + Bullet aperture mass |

---

## 3. Combined takeaway

**Nested leakage** \(W_L=1-(1-f)^L\) is the clean geometric amplifier for residual amplitude; variants (uniform, depth-dependent, coherence-coupled) stay inside the existing theory. It does not replace the need for calibration.

**NGC 1407** is a massive, DM-dominated central elliptical in the Eridanus supergroup with extended GC kinematics and high group \(M/L\). Useful as a future residual-floor target if maps align; not a substitute for closing amplitude on Bullet/MACS/Musket with locked parameters.

**Bottom line:** Leakage models define the amplitude lever; NGC 1407 defines a nearby high-\(M/L\) dynamical laboratory. Morphology remains ahead of amplitude in the residual program.
