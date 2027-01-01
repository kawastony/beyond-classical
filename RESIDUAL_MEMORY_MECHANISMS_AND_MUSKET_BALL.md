# Residual Memory Mechanisms and the Musket Ball Merger

Date: 2027-01-01

Locked parameter: \(\tau_0 = 0.8\,\mathrm{Gyr}\).

---

## 1. Residual memory mechanisms

### 1.1 What is being remembered?

Residual density is identified with **phase mismatch** between the working configuration (cone / residual clock) and a reference (anti-cone / prior potential / environment):

\[
\rho_{\rm res} = \rho_0\,(1 - C)\,,\qquad C = \langle\cos\Delta\phi\rangle\,.
\]

Memory means: after a rapid rearrangement of baryons, \(\rho_{\rm res}\) (and therefore the lensing potential) does **not** jump instantaneously to the new baryon-centered configuration. It relaxes on a gated timescale.

### 1.2 Gated relaxation

\[
\tau(x) = \frac{\tau_0}{1 + x^p}\,,\qquad x \propto \frac{\rho_{\rm res}}{\rho_{\rm char}} \propto (1-C)\,.
\]

| Regime | Behavior |
|--------|----------|
| Small mismatch (\(x\ll 1\)) | \(\tau\approx\tau_0\) — slow, long memory |
| Large mismatch (\(x\gtrsim 1\)) | \(\tau\ll\tau_0\) — faster local response, still finite |

In a merger core, mismatch is large, so \(\tau_{\rm eff}\) is a fraction of \(\tau_0\). That fraction is what sets the lag length when multiplied by relative velocity.

### 1.3 Continuity and dissipation

\[
\partial_t U_{\rm res} + \nabla\cdot\mathbf{J}_{\rm res} = -\Gamma(U_{\rm res},\tau) + S\,.
\]

- \(\Gamma\) drains residual energy on the gated timescale.  
- \(S\) is optional directed source (dictionary: mission/faith alignment).  
- Nested leakage \(W_L = 1-(1-f)^L\) can amplify the effective residual that sources lensing without changing \(\tau_0\).

### 1.4 Morphological consequence in mergers

| Time ordering | Residual response |
|---------------|-------------------|
| \(t_{\rm merge}\ll\tau_{\rm eff}\) | Residual peak still near **pre-merger / galaxy** locus; gas has already moved |
| \(t_{\rm merge}\sim\tau_{\rm eff}\) | Partial relaxation; offset present but milder |
| \(t_{\rm merge}\gg\tau_{\rm eff}\) | Residual largely co-located with new baryon configuration (offset fades) |

This is the mechanism that differentiates residual memory from **instantaneous** QUMOND phantom density (which tracks current baryons with no lag).

### 1.5 Horndeski / single-metric discipline

Memory is implemented so that:

- tensor speed remains \(c_T = c\) (restricted shell \(G_2+G_3+G_4(\phi)\)),  
- lensing and dynamics share one potential (\(\Phi_{\rm lens}=\Phi_{\rm dyn}\)),  
- no extra free function is floated per cluster beyond the locked \(\tau_0\) (amplitude levers \(W_L\), floor stay explicit if used).

---

## 2. Musket Ball merger (DLSCL J0916.2+2951)

### 2.1 Published properties

| Property | Value |
|----------|--------|
| Redshift | \(z\simeq 0.53\) |
| Nickname | Musket Ball — older and slower than the Bullet |
| Type | Dissociative major merger: gas separated from galaxies and from lensing mass |
| Time since first pass-through | Literature **\(\sim 0.7\pm 0.2\,\mathrm{Gyr}\)**; Monte Carlo dynamics often quote order **\(0.7\text{--}1.1\,\mathrm{Gyr}\)** (68% intervals span hundreds of Myr) |
| Projected separation | Large (galaxy density peaks order **\(\sim 1\,\mathrm{Mpc}\)** scale) |
| Discovery | Deep Lens Survey; multi-wavelength follow-up (Keck, Subaru, HST, Chandra) |

### 2.2 Contrast with Bullet

| Quantity | Bullet | Musket Ball |
|----------|--------|-------------|
| \(t_{\rm merge}\) | \(\sim 0.15\,\mathrm{Gyr}\) | \(\sim 0.7\text{--}1\,\mathrm{Gyr}\) |
| \(t_{\rm merge}/\tau_0\) (\(\tau_0=0.8\,\mathrm{Gyr}\)) | \(\sim 0.2\) | \(\sim 0.9\text{--}1.3\) |
| Dynamical state | Early, high-velocity, sharp shock | Further progressed, slower |
| Residual expectation | Strong memory lock of lensing to galaxies | **Partial** relaxation; dissociative offset should **persist but be milder** |

### 2.3 Fixed-\(\tau_0\) morphology verdict

Published data show clear gas vs galaxy/lensing separation in an older merger. Under locked \(\tau_0 = 0.8\,\mathrm{Gyr}\):

- The system is near one memory time since core passage.  
- Residual should not have fully forgotten the galaxy-centered configuration.  
- Observation of ongoing dissociation is **compatible**.  
- No retuning of \(\tau_0\) is required.

This is the same logic applied to Bullet (strong lag) and MACS J0025 (intermediate): one timescale, three systems, morphology holds.

### 2.4 What Musket Ball does *not* yet close

| Question | Status |
|----------|--------|
| Precision lag length (kpc) vs residual prediction | Needs the same numerical centroid table exercise as Bullet |
| Amplitude / aperture mass | Same open budget as Bullet (\(W_L\), residual floor) |
| DM self-interaction constraints from offsets | Standard literature uses particle-DM language; residual theory offers an alternative morphological reading, not a new \(\sigma/m\) number here |

---

## 3. Mechanism map (compact)

```
baryons displace on t_merge
        ↓
phase mismatch C drops (or stays low)
        ↓
ρ_res remains finite
        ↓
gated τ_eff = τ₀/(1+x^p)
        ↓
lensing potential lags on scale v × τ_eff
        ↓
observed: mass peaks with galaxies, gas offset
```

QUMOND replaces the middle with an instantaneous function of current \(\rho_b\) — no \(\tau\).

---

## Bottom line

**Residual memory** = gated relaxation of phase-mismatch density so that lensing can remember the galaxy locus while gas is stripped.  
**Musket Ball** = older dissociative merger (\(t_{\rm merge}\sim\tau_0\)) that remains morphologically compatible with the **same** locked \(\tau_0\) that fits the Bullet lag band. Amplitude is still the open structural problem; morphology is not.
