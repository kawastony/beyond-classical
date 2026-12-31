# Chandra ACIS Gain Variations and Fermi-LAT Data Releases

Date: 2026-12-31

---

## 1. Chandra ACIS gain variations

### Physical drivers

ACIS “effective gain” drifts because of:

1. **Radiation damage \(\to\) rising CTI** (charge transfer inefficiency) over the mission.  
2. **Focal-plane temperature** — CTI worsens as FP warms (increasingly common in later years).  
3. **Background rate** — sacrificial charge from particles partially fills traps and reduces effective CTI.  
4. **Position on chip** — more transfers (large CHIPY) \(\Rightarrow\) larger CTI loss.  
5. **Energy dependence** — approximately \(\Delta\mathrm{PHA} \propto E^{1/2}\) phenomenological CTI scaling (refined in modern temperature-dependent models).

Front-illuminated (FI) chips show larger long-term gain drift than back-illuminated (BI) chips.

### Calibration response: TGAIN + CTI

| Era | Practice |
|-----|----------|
| Early mission | CTI algorithm + periodic **time-dependent gain (TGAIN)** from ECS (\(^{55}\mathrm{Fe}\) lines) |
| Pre-2022 | Temperature-**independent** CTI correction + TGAIN epochs |
| **2022 onward** | **Temperature-dependent** CTI (quadratic \(T\), energy index \(a=f(T)\), temperature-specific trap maps) |
| ECS cadence | Quarterly historically; **6-month** epochs after \(\sim 2017\) as ECS fades (half-life \(\sim 2.7\,\mathrm{yr}\)) |
| CALDB 4.19 (Dec 2026) | T_GAIN library size reduction (data-neutral); all-temperature P2_RESP for RMFs |

TGAIN is applied in `acis_process_events` (and thus in `chandra_repro`). Header keywords `TGAINCOR` / `TGAINFIL` confirm application.

### Quantitative uncertainty (CXC status ~2026)

| Period | Typical gain uncertainty |
|--------|--------------------------|
| Pre-2022 | \(\lesssim 0.3\%\) |
| Post-2022 | up to \(\sim 0.5\%\) (warm FP, large CHIPY, FI chips) |

### Impact on science (Bullet / clusters)

| Product | Sensitivity to gain |
|---------|---------------------|
| Line centroids / redshift | Direct |
| Continuum temperature fits | Moderate–high (multi-T plasma, Fe-L, continuum shape) |
| Shock jump \(T\) ratios | Affects Mach-number inference |
| Broad-band flux (0.5–7 keV) | Secondary if ARF/exposure correct; still couple via RMF |

**Practice:** reprocess all deep multi-ObsID stacks with **matched CIAO 4.19 + CALDB 4.19** so TGAIN and temperature-dependent CTI/RMF are consistent across the Bullet campaign.

---

## 2. Fermi-LAT data releases

### Event reconstruction

Current standard analysis uses **Pass 8** event classes and IRFs (improved acceptance, PSF, and energy reconstruction relative to Pass 7).

### Source catalogs (main line)

| Catalog | Exposure | Content |
|---------|----------|--------|
| 4FGL | 8 yr | Baseline fourth catalog |
| 4FGL-DR2 / DR3 | 10 / 12 yr | Incremental updates |
| **4FGL-DR4** | **14 yr** | **7194 sources**; same methods as DR3 with minor improvements; updated spectra, SEDs, light curves, associations |
| **FL16Y** | **16 yr** | Early list toward 5FGL: **7220 sources**; full relocalization (\(\sim 24\%\) tighter positions on average); still uses 4FGL-DR4 diffuse model |

4FGL-DR4 adds hundreds of faint / newly significant sources; a small number of prior sources are deleted or re-localized.

### Specialized releases

| Product | Focus |
|---------|--------|
| 4FHL | High-energy (50 GeV–2 TeV), 16 yr, 673 sources |
| 2FLE | Low-energy (20–200 MeV), 14 yr, 450 sources |
| GBM magnetar / SGR catalogs | Soft gamma / magnetar bursts |

### Data access

- Photon files, spacecraft data, and IRFs via Fermi Science Support Center (FSSC).  
- Catalogs: FSSC, CDS/VizieR (e.g. 4FGL-DR4 as IX/72).  
- Analysis: Fermipy / Fermitools; diffuse models must match the catalog generation for consistency.

### Relevance to residual / cluster program

| Use | Note |
|-----|------|
| Cluster gamma upper limits | Use longest consistent exposure + current diffuse model; 4FGL-DR4 / FL16Y for source subtraction |
| DM annihilation / decay | dSph and GC analyses typically quote Pass 8 + multi-year data; catalog choice affects background |
| Cross-check with CTAO | Fermi covers MeV–GeV; CTAO TeV — joint SED constraints |

Fermi has **not** delivered a robust cluster WIMP detection; residual geometry does not require one.

---

## Bottom line

**ACIS gain** is a slow CTI- and temperature-driven drift, corrected by TGAIN + (since 2022) temperature-dependent CTI; post-2022 uncertainty \(\sim 0.5\%\) in worst cases. Always reprocess with current CALDB/CIAO for multi-epoch cluster temperatures.  
**Fermi-LAT** public baseline is **4FGL-DR4 (14 yr, 7194 sources)** with **FL16Y (16 yr)** as the bridge to 5FGL; Pass 8 remains the event standard. Use matched diffuse models when quoting cluster or DM limits.
