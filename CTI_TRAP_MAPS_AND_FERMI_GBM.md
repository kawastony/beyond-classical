# CTI Trap-Map Details and Fermi GBM Data

Date: 2026-12-31

---

## 1. ACIS CTI trap maps

### What a trap map is

Charge Transfer Inefficiency (CTI) is modeled as a spatial density of charge traps on each CCD. During parallel (and serial) transfer, a fraction of charge is lost to traps; the loss depends on:

- position (number of transfers \(\propto\) CHIPY for parallel CTI),
- energy (roughly \(\Delta\mathrm{PHA}\propto E^{a}\)),
- temperature (trap occupancy / emission times),
- time (radiation damage accumulates).

The **trap map** is a 1024\(\times\)1024 (per chip) array of relative trap density used inside `acis_process_events` to restore PHAS toward the pre-transfer values.

### Parallel vs serial

| Type | Direction | CALDB extension pattern |
|------|-----------|-------------------------|
| Parallel CTI | Along columns (CHIPY) | `AXAF_PCTI_IMAGE{I}` |
| Serial CTI | Along rows (CHIPX) | `AXAF_SCTI_IMAGE{I}` |

Both can be temperature-indexed in modern files.

### Temperature-dependent format (CALDB N0011 / N0012 era onward)

Older files: one 2D trap map per chip, single energy power-law index, linear \(T\) scaling.

**Current style:**

- Trap maps stored as **3D** arrays: `Real4(1024, 1024, N)`  
  - layers \(=\) temperature bins  
  - `TEMP_IND` selects the layer  
- Table rows include `TEMP_LO`, `TEMP_HI` (K); selection:

\[
T_{\mathrm{LO}} \le T_{\mathrm{FP}} < T_{\mathrm{HI}}
\]

with \(T_{\mathrm{FP}}\) from the MTL (mission timeline) per photon epoch.

- Separate **energy power-law index** per temperature bin (\(a = f(T)\)).  
- Quadratic (not only linear) temperature dependence of the CTI amplitude.  
- Typical FP coverage roughly \(-125^\circ\mathrm{C}\) to \(-105^\circ\mathrm{C}\) in discrete bins (exact edges in the file).

Example structure (CALDB notes): ACIS-I chips may have \(N=4\) or \(5\) temperature layers; S2/S3 updated for warm FP; some S chips remain single-layer.

### Operational consequences

| Item | Practice |
|------|----------|
| Application | Automatic in `acis_process_events` / `chandra_repro` when CALDB CTI files match CIAO |
| Warm observations | Need N0011+ style maps; old single-map CTI under-corrects |
| GRADED mode | Limited CTI path (fewer event grades / no full island) |
| Validation | ECS lines + astrophysical lines; residual gain after CTI fed into **TGAIN** |

Trap maps correct the **spatial/energy CTI pattern**; TGAIN then removes residual **time-dependent** gain drift. Both are required for accurate cluster temperatures.

---

## 2. Fermi GBM data

### Instrument

| Component | Energy |
|-----------|--------|
| 12 NaI detectors | \(\sim 8\,\mathrm{keV}\) – \(1\,\mathrm{MeV}\) |
| 2 BGO detectors | \(\sim 200\,\mathrm{keV}\) – \(40\,\mathrm{MeV}\) |

All-sky transient monitor on Fermi; triggers on rate increases over timescales \(\sim 16\,\mathrm{ms}\) to \(\sim 4\,\mathrm{s}\).

### Catalogs

| Catalog | Content |
|---------|--------|
| **Trigger Catalog** | All onboard triggers (GRBs, solar flares, SGRs, TGFs, particles, uncertain) — latency \(\sim 1\) day |
| **Burst Catalog** | Human-vetted GRBs only — latency \(\sim 3\) days; subset of triggers |

Rough scale (through late 2026 public digests): \(>10^{4}\) triggers total; several thousand classified GRBs; large non-GRB populations (SFLARE, TGF, LOCLPAR, …).

### Data products

| Product | Role |
|---------|------|
| **CTTE / TTE** | Continuous time-tagged events (\(\sim 2\,\mu\mathrm{s}\) timing, 128 channels) — continuous since late 2012 |
| CSPEC | Medium spectral resolution continuous spectra |
| CTIME | Coarse time-binned rates |
| **bcat** | Burst catalog basics: duration, peak flux, fluence (often Comptonized / 8-ch) |
| **scat** | Spectral fit parameters (Band, Comptonized, …) on 128-ch CSPEC or TTE |

Archival coherent searches on CTTE improve sensitivity to **sub-threshold short GRBs** beyond the onboard trigger.

### Access

- HEASARC / FSSC Browse tables (`fermigtrig`, `fermigbrst`)  
- Photon and response files via FSSC GBM data archive  
- Daily-updated trigger streams mirrored in community datasets

### Relation to LAT / this program

| GBM | LAT |
|-----|-----|
| keV–MeV transients, GRB prompt | MeV–GeV survey, afterglows, steady sources |
| Localization degrees-scale (NaI triangulation) | Arcmin-scale for bright sources |

GBM is not a Bullet Cluster mapping tool; it is the prompt GRB / transient layer of the Fermi ecosystem. Residual / cluster work continues to depend on Chandra ICM + lensing, with LAT/CTAO for particle-DM consistency checks.

---

## Bottom line

**Trap maps:** 3D (position \(\times\) temperature) densities selecting by \(T_{\mathrm{FP}}\); with per-bin energy indices and quadratic \(T\) scaling — the core of modern warm-FP CTI correction before TGAIN.  
**GBM:** all-sky keV–MeV trigger + continuous TTE engine; Trigger vs Burst catalogs; CTTE enables deep archival short-GRB searches. Complementary to LAT, orthogonal to Bullet X-ray morphology tests.
