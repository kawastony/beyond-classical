# What Available Data Say — Where the Theory Is Forced

Date: 2026-12-26

---

## 1. Local Universe (\(z\approx 0\))

| Result | Value |
|--------|--------|
| SPARC RAR scale | \(a_0 \approx (1.1\text{--}1.2)\times 10^{-10}\,\mathrm{m\,s^{-2}}\) |
| Intrinsic scatter | very small (\(\sim 0.03\text{--}0.05\) dex in careful fits) |
| Theory impact | Any R-field scale must land near this locally |

Our candidate \(a_\Psi = c H_0/\mathcal{R}\approx 1.27\times 10^{-10}\) matches this within \(\sim 6\%\) at \(H_0=70\).

---

## 2. Intermediate redshift (\(0.3 \lesssim z \lesssim 1.5\)) — decisive newer data

### MUSE-DARK III (2026)

- Sample: 79 star-forming disks, \(0.33 < z < 1.44\) (MUSE HUDF).
- Finds RAR **offset** from local relation:
  \[
  a_0\big|_{z\sim 1} = 2.38^{+0.12}_{-0.10}\times 10^{-10}\,\mathrm{m\,s^{-2}}
  \]
  (about **\(2\times\)** the local value), larger scatter (\(\sim 0.17\) dex).
- Linear parametrization:
  \[
  a_0(z) = a_0(0) + a_1 z,
  \qquad a_1 = 1.59^{+0.11}_{-0.10}\times 10^{-10}\,\mathrm{m\,s^{-2}}.
  \]
- Result holds under several halo models **and** under MOND-style modelling in their 3D forward fits.

### Alcock (2026) re-analysis of the same binned measurements

Fits the continuous family \(a_0(z)=A(1+z)^\gamma\):

| Model | Result |
|-------|--------|
| Constant scale (\(\gamma=0\)) | **Excluded at \(5.3\sigma\)** |
| Matter-density scaling (\(\gamma=3/2\)) | Excluded at \(4.8\sigma\) |
| **Hubble tracking** \(a_0\propto H(z)\) (effective \(\gamma\simeq 1.1\)) | **Consistent within \(2.1\sigma\)**; IC-preferred one-parameter description |
| Measured exponent | \(\gamma = 0.78\pm 0.15\) |

Amplitude under Hubble tracking: \(A=(1.40\pm 0.03)\times 10^{-10}\,\mathrm{m\,s^{-2}}\) (\(\sim 17\%\) above canonical SPARC; within systematics).

**Conclusion from this pair of papers:** intermediate-\(z\) kinematics favor an **increasing** RAR scale with redshift, and specifically favor **tracking the expansion rate** over a constant \(a_0\).

### Earlier high-\(z\) hints (context)

- Genzel et al. high-\(z\) RC sample: Milgrom (2017) argued against **very large** evolution (e.g. \(4\times a_0\) at \(z\sim 2\)), but did not rule out mild evolution.
- Magneticum \(\Lambda\)CDM simulation: effective \(a_0\) **decreases** toward \(z=0\) (same qualitative direction as data: larger characteristic scale at higher \(z\)), for different physical reasons (halo assembly).

---

## 3. Where the data force the R-field theory

| Hypothesis | Status after MUSE-DARK + Alcock |
|------------|----------------------------------|
| **H2: constant \(a_0\)** | **Strongly disfavored** (\(5.3\sigma\) against constant in Alcock nested test) |
| **H1: live clock** \(a_\Psi = c H(z)/\mathcal{R}\) | **Preferred direction** — Hubble tracking is IC-best and within \(\sim 2\sigma\) of measured \(\gamma\) |
| **H3: frozen at preferred epoch** | Viable only if the freeze is recent enough to still allow growth from \(z\sim 1\) to \(z=0\) in the data; pure high-\(z\) freeze (constant since equality) conflicts with the observed rise |

### Quantitative check of H1 vs MUSE-DARK

Under H1 with \(\mathcal{R}=5.36\), \(H_0=70\):

| \(z\) | H1 prediction \(a_\Psi\) | MUSE-DARK rough level |
|------|-------------------------|------------------------|
| 0 | \(1.27\times 10^{-10}\) | SPARC \(\sim 1.2\times 10^{-10}\) |
| \(\sim 1\) | \(\sim 2.2\times 10^{-10}\) | measured \(\sim 2.4\times 10^{-10}\) |

**Order-of-magnitude and trend match.** Amplitude under pure Alcock Hubble-track fit is slightly higher than SPARC; systematics in stellar \(M/L\) at intermediate \(z\) remain a caveat (MUSE-DARK authors note that reconciling with fixed local \(a_0\) would require large stellar-mass offsets).

---

## 4. Forced theoretical stance

1. **Drop pure constant-\(a_0\) R-field** as the primary hypothesis.  
2. **Promote live equal-phase clock:**
   \[
   a_\Psi(z) = \frac{c\, H(z)}{\mathcal{R}}
   \]
   as the working law — same formula that matched local \(a_0\), now also aligned with intermediate-\(z\) evolution preference.  
3. **Keep coefficient \(\mathcal{N}=\mathcal{R}\)** unless future RAR amplitudes demand \(\mathcal{N}=1+\mathcal{R}\) or an O(1) geometric factor.  
4. **Systematics watch:** intermediate-\(z\) \(M/L\), selection toward massive SF disks, and beam smearing can mimic evolution; the Alcock claim that exponent conclusions are robust to common-mode mass rescaling is important and should be stress-tested independently.  
5. **Next theory task:** embed \(a_\Psi \propto H(z)\) in the action so the scale is not put in by hand each epoch (dynamical clock, not a fixed parameter).

---

## 5. Bottom line

Available data (especially MUSE-DARK III + Alcock 2026) **force the theory toward a live Hubble-tracking RAR scale**, not a frozen constant \(a_0\). That is the same direction already suggested by
\[
a_\Psi = c H/\mathcal{R}
\]
from the six-law residual matching. The local match and the intermediate-\(z\) rise are then two faces of one relation. Remaining work is action-level derivation of the coefficient and independent confirmation of the MUSE-DARK evolution against stellar-mass systematics.
