# Chandra CALDB Updates and Fermi-LAT Gamma-Ray Observations

Date: 2026-12-31

---

## 1. Chandra Calibration Database (CALDB)

### Latest release

| Item | Value |
|------|--------|
| Version | **CALDB 4.19.0** |
| Public date | **15 December 2026** |
| Required software | **CIAO 4.19.0 or later** (not compatible with CIAO \(\leq 4.18\)) |

### What changed in 4.19.0

| Component | Update |
|-----------|--------|
| ACIS T_GAIN library | vN0009 — file-size reduction; expected **data-neutral** |
| ACIS P2_RESP (`mkacisrmf`) | vN0010 — single all-temperature file for non-GRADED mode (replaces temperature-split N0009 set) |
| HRC-I QE / QEU | QE N0018 set + new QEU N0003 (from 2026-04-24) correcting recent aimpoint QE loss; high-energy QE revised upward \(\sim 5\text{--}15\%\) for 2019–2025 |
| Cycle 29 PIMMS | Proposal-planning effective areas only |

**Critical warning:** Using CALDB 4.19.0 with CIAO 4.18 or older can **silently disable** T_GAIN in `acis_process_events` and skip temperature-dependent RMF corrections — do not mix versions.

### Why CALDB matters for Bullet / ICM work

- **Gain / CTI:** ACIS gain is time- and temperature-dependent; post-2022 uncertainties up to \(\sim 0.5\%\) (vs \(\sim 0.3\%\) earlier), especially warm FP and large CHIPY.  
- **Temperature maps / shock jumps:** depend on correct gain and RMF.  
- **Exposure maps / fluxes:** HRC-I users need the QE revision; ACIS imaging uses updated ARF/QE chains via reprocessing.  
- **Practice:** always `chandra_repro` with matching CIAO+CALDB before science on multi-ObsID deep fields (e.g. Bullet \(\sim 500\,\mathrm{ks}\)).

---

## 2. Fermi-LAT gamma-ray observations

### Instrument role

Fermi Large Area Telescope: pair-conversion survey instrument, \(\sim 20\,\mathrm{MeV}\) – \(>300\,\mathrm{GeV}\), all-sky monitoring for \(\sim 18\) years of public data. Complements CTAO (higher energy, better PSF at TeV) and Chandra (X-ray).

### Galaxy clusters

| Result class | Status |
|--------------|--------|
| Systematic search (\(\sim 65\) clusters, 16 yr) | Most non-detections; a few (e.g. A2065, A2244) with local \(\sim 5\sigma\) but **not** cleanly DM |
| DM annihilation interpretation of those excesses | Conflict with **dwarf spheroidal** cross-section limits |
| Stacked / line searches (e.g. \(\sim 43\,\mathrm{GeV}\), \(\sim 70\,\mathrm{GeV}\) features) | Contested; recent spatial-spectral analyses favor **broad astrophysical** templates over smooth NFW annihilation |
| Perseus / radio-halo clusters | Ongoing CR-hadronic vs DM debate |

**Takeaway:** Fermi-LAT has not established a robust particle-DM detection in clusters. Morphology and dSph limits are the usual obstacles.

### Galactic Center Excess (GCE)

- Persistent GeV excess toward the GC across many analyses.  
- With \(\sim 18\) yr data and updated catalogs, preferred DM regions for several channels are **excluded or tensioned** by combined dSph limits (and sometimes AMS-02 antiprotons), depending on diffuse model.  
- Astrophysical alternatives (unresolved pulsars, stellar populations) remain competitive.

### Other Fermi science (context)

- Star-cluster driven gamma-ray bubbles (e.g. Westerlund 1 outflow).  
- Blazars, GRBs, pulsars — standard catalog science, backgrounds for cluster/DM searches.

---

## 3. Cross-links for this program

| Data domain | Relevance |
|-------------|-----------|
| Chandra CALDB 4.19 + CIAO 4.19 | Required for correct modern reduction of Bullet ICM maps |
| Fermi-LAT cluster non-detections / weak excesses | Compatible with geometric residual (no WIMP continuum required); does not prove residual |
| CTAO (prior note) | Future TeV tightening of DM parameter space |
| Residual+memory | Morphology/amplitude tests stay in X-ray + lensing; gamma rays are an external consistency check |

---

## Bottom line

**CALDB 4.19.0 (15 Dec 2026)** pairs only with **CIAO 4.19+**; updates T_GAIN packaging, all-temperature P2_RESP, and HRC-I QE — mandatory for current-quality ACIS temperatures and fluxes.  
**Fermi-LAT:** deep cluster and GCE analyses still favor astrophysical or inconclusive interpretations over clean particle DM; dSph limits remain the strongest Fermi-era annihilation bounds. For residual theory, that is supportive background, not a substitute for real Bullet gas+\(\kappa\) tests.
