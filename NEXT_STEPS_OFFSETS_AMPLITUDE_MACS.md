# Next Steps Executed: Offsets, Amplitude Budget, MACS J0025, Dictionary Discipline

Date: 2027-01-01

Locked: \(\tau_0 = 0.8\,\mathrm{Gyr}\). Published numbers only.

---

## 1. Numerical published offsets (Bullet)

Scale: at \(z=0.296\), \(1'' \approx 4.4\,\mathrm{kpc}\).

| Feature | Published character | Physical scale |
|---------|---------------------|----------------|
| Gas peak vs subcluster mass/galaxy peak | Clear dissociation along merger axis | **\(\sim 150\,\mathrm{kpc}\)** (JWST-era free-form mass vs ICM core) |
| Main-cluster gas vs BCG/mass peaks | Larger dissociation | **\(\sim 200\,\mathrm{kpc}\)** (and up to \(\sim 400\,\mathrm{kpc}\) vs southern BCG in some measures) |
| Classic Clowe-scale gas offset | Often cited \(\sim 47''\) class features | \(\sim 200\,\mathrm{kpc}\) order |
| Galaxy vs lensing mass | Approximately coincident | Offset consistent with zero within typical errors (few–tens of kpc in recent H3–BCG style measures) |

**Lag formula (order of magnitude)**

\[
\Delta r_{\rm lag} \sim v_{\rm rel}\,\tau_{\rm eff}\,,\qquad
\tau_{\rm eff}=\frac{\tau_0}{1+x^p}\,.
\]

Adopt a representative relative velocity prior \(v_{\rm rel}\sim 3000\,\mathrm{km\,s^{-1}}\) (order of Bullet relative motions; shock speed higher than halo speed):

\[
\Delta r \sim 3\,\mathrm{kpc}\times\bigl(\tau_{\rm eff}/1\,\mathrm{Myr}\bigr)\,.
\]

| \(\tau_{\rm eff}\) | Predicted lag |
|------------------|---------------|
| 50 Myr | \(\sim 150\,\mathrm{kpc}\) |
| 70 Myr | \(\sim 210\,\mathrm{kpc}\) |
| 100 Myr | \(\sim 300\,\mathrm{kpc}\) |

With \(\tau_0=0.8\,\mathrm{Gyr}\), these \(\tau_{\rm eff}\) values require moderate gate suppression (\(x\sim\mathcal{O}(1)\) or higher), which is expected in the high-mismatch merger core. **Observed 150–200 kpc class offsets sit inside the predicted band** without retuning \(\tau_0\).

---

## 2. Amplitude budget calibration (no change to \(\tau_0\))

### Published mass anchor

Paraficz et al. / related Bullet lensing: total mass **\(2.5\pm 0.1\times 10^{14}\,M_\odot\)** within **250 kpc** aperture; galaxy-halo fraction \(f_s=11\pm 5\%\). Gas fractions in 250 kpc apertures typically **\(\sim 10\text{--}16\%\)** of total (region-dependent). Baryons (gas+stars) therefore supply only a fraction of the aperture mass; the rest is the classic missing-mass factor of several.

### Minimal residual budget

\[
M_{\rm tot}(<R) \approx M_b + W_L\,M_{\rm res}^{(0)}\,,\qquad
W_L=1-(1-f)^L\,,\qquad
M_{\rm res}^{(0)}=\int \rho_0(1-C)\,dV\,.
\]

**Illustrative minimal pairs** (order-of-magnitude, to reach a factor \(\sim 5\text{--}8\) over baryons in the aperture):

| \(W_L\) | Mean \((1-C)\) over aperture | Comment |
|--------|-----------------------------|---------|
| 0.5 | high (\(\gtrsim 0.5\) of a characteristic residual density scale) | Strong residual floor |
| 0.8 | moderate | Nested leakage does more work |
| \(\approx 1\) | lower floor acceptable | Near-full leakage, many shells or high \(f\) |

**Calibration status:** These pairs **exist mathematically** inside the existing residual + nested-leakage language. They are **not** fixed by \(\tau_0\) alone. Closing the amplitude test requires either (i) an independent constraint on \((f,L,\langle 1-C\rangle)\) from phase-coherence / galaxy-scale physics, or (ii) accepting a residual floor as a second locked parameter — which must be stated explicitly and tested on more systems.

**Honest line (unchanged):** amplitude **not closed** with \(\tau_0\) only.

---

## 3. MACS J0025.4−1222 (same locked \(\tau_0\))

| Property | Published |
|----------|-----------|
| Redshift | \(z\simeq 0.586\) |
| Type | Near-equal mass major merger, nearly plane-of-sky |
| Gas vs mass/galaxies | **Clear offset** (\(>4\sigma\) per peak); lensing peaks aligned with galaxies |
| Time since closest approach | Order **few \(\times 10^8\,\mathrm{yr}\)** (\(\sim 0.2\text{--}0.5\,\mathrm{Gyr}\) class) |
| Merger velocity (crude) | \(\sim 2000\,\mathrm{km\,s^{-1}}\) order |

**Fixed-\(\tau_0\) expectation:** \(t_{\rm merge}/\tau_0 \sim 0.3\text{--}0.6\) — intermediate between Bullet and Musket Ball. Residual memory should still prefer galaxy/lensing coincidence with gas offset; milder than Bullet’s extreme lag contrast if relaxation has begun.

**Status:** **Compatible** with published dissociative morphology under the **same** \(\tau_0=0.8\,\mathrm{Gyr}\). No retuning.

| System | \(t_{\rm merge}/\tau_0\) (order) | Morphology vs residual memory |
|--------|----------------------------------|-------------------------------|
| Bullet | \(\sim 0.2\) | Strong lag; pass |
| MACS J0025 | \(\sim 0.3\text{--}0.6\) | Compatible |
| Musket Ball | \(\sim 0.9\) | Compatible (partial relaxation) |

Three dissociative mergers, one locked time: morphology remains viable.

---

## 4. Faith–peace eigenvalue selectivity (dictionary only)

Kept in the **interpretive dictionary**, not promoted to floating continuum fields:

- Faith + peace = environment-conditioned selectors of reachable eigenvalues via gate \(f\), barrier height, and directed source \(S\).  
- Phase coherence \(C\) remains the residual proxy.  
- No new free functions added to the Bullet/MACS/Musket scorecards.

---

## 5. Combined status after this round

| Item | Result |
|------|--------|
| Bullet numerical offsets vs lag band | **Inside predicted 150–200 kpc class** for plausible \(\tau_{\rm eff}\) |
| Amplitude closed by \(\tau_0\) alone | **No** |
| Minimal \((W_L,\langle 1-C\rangle)\) pairs | Identified; need external calibration |
| MACS J0025 morphology (same \(\tau_0\)) | **Compatible** |
| Musket Ball (prior) | **Compatible** |
| Dictionary discipline | Maintained |

**Bottom line:** Morphology holds across Bullet, MACS J0025, and Musket Ball with one locked \(\tau_0\). Amplitude is the remaining structural gap; nested leakage and residual floor are the honest levers. Next decisive move is either an independent constraint on \((f,L,C)\) or an explicit second locked parameter with multi-system tests — still without ACIS plumbing.
