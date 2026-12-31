# CTI Trap Physics Mechanisms and Chandra ACIS Detector History

Date: 2026-12-31

---

## 1. CTI trap physics mechanisms

### What CTI is

**Charge Transfer Inefficiency (CTI)** = fractional charge lost **per pixel transfer** as an electron packet is clocked toward the readout amplifier.

\[
\mathrm{CTI} \equiv \frac{\Delta Q}{Q}\ \text{per transfer}
\]

After \(N\) transfers (\(N \propto\) distance from readout, mainly CHIPY for parallel transfer):

\[
Q_{\mathrm{out}} \approx Q_{\mathrm{in}}\,(1-\mathrm{CTI})^{N}
\]

Effects: **row-dependent gain**, degraded energy resolution (FWHM grows with row), and **grade morphing** (charge redistributed into neighboring pixels of the 3\(\times\)3 island).

### Physical origin of traps

| Source | Mechanism |
|--------|-----------|
| **Displacement damage** | Energetic particles knock Si atoms from lattice sites \(\to\) vacancies, interstitials, complexes that act as **electron traps** in the buried channel |
| **FI vulnerability** | Soft protons (\(\sim 100\,\mathrm{keV}\)) reach the buried channel through the front gate structure |
| **BI protection** | Buried channel is deeper / shielded; manufacturing defects dominate BI CTI instead |

Traps are potential wells that capture electrons on a timescale short compared to the pixel-to-pixel transfer time, then re-emit with characteristic time constants.

### Trap time constants (FI example at \(-120^\circ\mathrm{C}\))

Approximate mix reported for radiation-damaged FI devices:

| Fraction | Emission time |
|----------|----------------|
| \(\sim 4\%\) | \(\sim 60\,\mu\mathrm{s}\) |
| \(\sim 46\%\) | \(\sim 400\,\mu\mathrm{s}\) |
| \(\sim 26\%\) | \(\sim 2\,\mathrm{ms}\) |
| \(\sim 24\%\) | \(\gtrsim 3\,\mathrm{s}\) |

ACIS parallel transfer time is \(\sim 40\,\mu\mathrm{s}\) per pixel. Traps with emission times comparable to the transfer clock **trail** charge into following pixels; slower traps hold charge until the packet has moved on \(\to\) net loss.

### Parallel vs serial

| Direction | Path | Notes |
|-----------|------|--------|
| **Parallel** | Along columns (CHIPY) toward framestore | Dominant for FI imaging-area damage |
| **Serial** | Along rows (CHIPX) in serial register | Important for BI; also present in FI serial register |

BI devices see CTI in **imaging + framestore + serial** (up to \(\sim 2048\) parallel transfers), so modeling must treat parallel and serial independently.

### Sacrificial charge

Particle background and prior X-ray events leave **filled traps**. A following packet then loses less charge (traps already occupied). Measured CTI therefore **decreases** when fluence is high — the characteristic “sawtooth” in CTI vs time when background spikes.

### Temperature dependence

- Trap emission rates are thermally activated.  
- Warmer FP \(\Rightarrow\) generally **higher measured CTI** on FI devices (and more complex behavior on BI as damage accumulates).  
- This is why modern CALDB uses **temperature-binned trap maps** and quadratic \(T\) laws rather than a single cold-FP map.

### Modeling ingredients (correction algorithms)

1. Spatial trap density (trap map)  
2. Energy dependence of capture/loss  
3. De-trapping / trailing into downstream pixels  
4. Intra-island shielding (leading pixels of a 3\(\times\)3 fill traps and protect trailing pixels)  
5. Temperature and sacrificial-charge state  

Forward-modeling each event and restoring PHAS is the basis of the CIAO CTI corrector.

---

## 2. Chandra ACIS detector history

### Instrument

**ACIS** = Advanced CCD Imaging Spectrometer: 10 CCDs (8 FI + 2 BI) in two arrays (ACIS-I imaging 2\(\times\)2, ACIS-S spectroscopy 1\(\times\)6 including the BI chips S1 and S3).

### Timeline of damage and operations

| Epoch | Event |
|-------|--------|
| **1999 Jul** | Chandra launch |
| **Early mission** | FI CCDs exposed to soft protons focused by the mirrors during **radiation-belt passages** |
| **\(\sim\)8 belt transits** | FI parallel CTI jumps from \(<10^{-6}\) to \(\sim 10^{-4}\) — years of damage in weeks |
| **1999 mid-Sep onward** | ACIS **protected** (stowed / door closed) through perigee belt passages |
| **2000 Jan** | Focal plane set to nominal **\(-120^\circ\mathrm{C}\)** (chosen to limit further CTI growth) |
| **Ongoing** | Slow residual CTI increase from solar protons / cosmic rays despite protection |
| **Later years** | FP allowed warmer (up to \(\sim -105^\circ\mathrm{C}\) range) for thermal reasons \(\to\) stronger need for temperature-dependent CTI |

### Pre-launch vs early-flight CTI (order of magnitude)

| Device | Pre-launch | \(\sim\)2000 |
|--------|------------|------------|
| FI parallel | \(< 3\times 10^{-6}\) | \(1\text{--}2\times 10^{-4}\) |
| BI | Manufacturing CTI already present (parallel + serial) | Little additional proton damage |

### Secular growth (after protection)

Typical reported rates (order of magnitude, temperature- and background-detrended):

- FI parallel: few \(\times 10^{-6}\) per year (\(\sim 1.5\text{--}2.5\%\)/yr relative to the post-damage baseline)  
- BI: smaller absolute increase, temperature dependence evolving toward FI-like as damage accumulates

Framestore covers (\(\sim 2.5\,\mathrm{mm}\) Au-coated Al) shielded the framestore from the soft-proton damage, so initial FI damage is concentrated in the **imaging** area.

### Operational radiation policy

- Mandatory ACIS protection through belt passages  
- Fluence budget for solar events (e.g. annual soft-proton fluence targets to keep FWHM growth small)  
- Continuous space-weather monitoring by ACIS ops

### Calibration response evolution

1. Empirical CTI correctors (energy + position + trailing + shielding)  
2. Regular **TGAIN** from ECS as residual gain drifts  
3. **Temperature-dependent** CTI (quadratic \(T\), multi-layer trap maps, \(a=f(T)\)) from \(\sim 2022\) as FP warms  
4. Continued CALDB maintenance (e.g. 4.19 packaging updates)

---

## 3. Why this matters (and when it does not)

| Science need | CTI care level |
|--------------|----------------|
| Precise cluster \(T\), shock jumps, Fe-line work | High — use current CIAO+CALDB reprocessing or published profiles that already did |
| Broad morphology / published surface brightness | Often already corrected in literature products |
| Residual-memory theory tests on Bullet | Prefer **published** ICM/lensing products (per prior guidance) |

---

## Bottom line

**Trap physics:** radiation-induced (and manufacturing) Si defects capture electrons during transfer; emission time constants relative to the clock set loss vs trailing; sacrificial charge and temperature modulate the effective CTI.  
**ACIS history:** early-orbit soft protons permanently raised FI CTI by \(\sim 100\times\); protection + cold FP slowed further damage; secular growth and warmer FP drive ongoing temperature-dependent calibration. Understanding the mechanism explains *why* trap maps and TGAIN exist; for theory work, published corrected profiles remain the efficient input.
