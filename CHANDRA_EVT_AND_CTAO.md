# Chandra Event-File Processing and CTAO Gamma-Ray Observations

Date: 2026-12-31

---

## 1. Chandra event-file processing (CIAO)

### Product hierarchy

| Level | File | Role |
|-------|------|------|
| L1 | `*evt1.fits` | Raw calibrated events (telemetry \(\to\) detector coords, PHA, time) |
| L1.5 | grating products | Order sorting for gratings |
| **L2** | **`*evt2.fits`** | **Science-ready events**: GTI filtered, status=0, standard grades |

The **level-2 event file** is the starting point for almost all imaging analysis (surface brightness, spectra, temperature maps).

### Recommended user path

```bash
download_chandra_obsid <ObsID>   # primary/ + secondary/
cd <ObsID>
chandra_repro                    # rebuild badpix, evt2, (grating) ARF/RMF
```

`chandra_repro` applies the current CALDB (CTI, gain, bad pixels) so the evt2 matches modern calibrations. Chandra does **not** on-the-fly reprocess at download time; users reprocess locally.

### Typical imaging path after evt2 (Bullet-relevant)

1. **Energy filter** — e.g. 0.5–7 keV continuum for ICM surface brightness.  
2. **Point-source mask** — `wavdetect` / source lists; remove AGN and stars.  
3. **Exposure map** — correct vignetting and chip gaps.  
4. **Background** — blank-sky or local annulus; critical for faint outskirts.  
5. **Flux / surface-brightness image** — counts / exposure \(\to\) projected gas map proxy.  
6. **Spectral extraction** — regions for \(T\), abundance; shock jump conditions (Bullet bow shock).  
7. **Optional** — deprojection (\(\beta\)-model or onion-peel) for 3D density; not unique without assumptions.

### Bullet-specific notes

- Deep campaign \(\sim 500\,\mathrm{ks}\); multiple ObsIDs must be **merged** after consistent reprocessing.  
- Shock front is spatially resolved; density/temperature jumps give Mach \(\sim 3\).  
- Gas map from this pipeline is the baryonic ICM input for residual / MOG / lensing comparisons — **not** interchangeable with press JPEGs or Astropy test FITS.

---

## 2. CTAO (Cherenkov Telescope Array Observatory)

### What it is

World’s next-generation ground-based **very-high-energy (VHE) gamma-ray** observatory:

| Property | Value |
|----------|--------|
| Energy range | \(\sim 20\,\mathrm{GeV}\) – \(300\,\mathrm{TeV}\) |
| Technique | Imaging Atmospheric Cherenkov Telescopes (IACT) |
| Sites | **North:** La Palma (Roque de los Muchachos); **South:** Chile |
| Telescope classes | LST (low energy), MST, SST (highest energies) |

### Status (late 2026)

- **CTAO-North LST sub-array inaugurated** (Oct 2026): four Large-Sized Telescopes (LST-1–4) as a working sub-array.  
- Improved sensitivity, angular resolution, and energy reconstruction vs single LST.  
- CTAO-South expanding LST count; foundations and integration ongoing.  
- Full dual-hemisphere array still under staged deployment; early science and commissioning underway.

### Science themes

1. Origin and role of relativistic cosmic particles.  
2. Extreme environments (AGN, GRBs, PWNe, black-hole jets).  
3. **Frontiers:** dark matter, Lorentz invariance, new physics.

### Dark matter and clusters

| Target / mode | CTAO role |
|---------------|-----------|
| Galactic Centre, dwarf spheroidals | Annihilation / decay continuum and **line** searches |
| Galaxy clusters (e.g. Perseus) | Decay-favorable (large mass, low background in ideal cases); annihilation needs substructure boost |
| Dark photon DM | Spectral attenuation features on VHE sources (Crab, Mrk 421/501) |
| EFT line annihilation | Projected limits on energy scale complementary to direct detection |

Clusters are competitive for **decay**; for annihilation they depend on subhalo boosting. Bullet Cluster itself is primarily an **X-ray + lensing** laboratory; VHE constraints on particle DM would come from longer CTAO exposures on nearby massive clusters and dwarfs, not from Bullet morphology alone.

### Link to this program

| Domain | Connection |
|--------|------------|
| Chandra evt2 pipeline | Real ICM maps for residual vs MOG morphology |
| CTAO | Particle-DM searches; null results tighten the case for geometric residual if amplitude/morphology are solved without particles |
| Residual theory | Does **not** predict VHE continuum from WIMP annihilation; absence of such signals is compatible but not a positive proof |

---

## 3. Practical order for Bullet gas maps

1. `download_chandra_obsid` for deep Bullet ObsIDs.  
2. `chandra_repro` on each.  
3. Merge, energy-filter, point-source clean, exposure-correct.  
4. Lock WCS with optical / lensing products.  
5. Only then run residual+memory vs MOG invariant metrics.

Press images already on disk are for orientation only.

---

## Bottom line

**Chandra:** science starts from **reprocessed evt2** via `chandra_repro` + CALDB; Bullet needs merged deep ObsIDs, cleaned surface-brightness and spectral maps.  
**CTAO:** LST-North sub-array is live (2026); dual-site build continues; DM program targets GC, dwarfs, and clusters with order-of-magnitude sensitivity gains over current IACTs.  
Neither replaces the need for real Bullet \(\kappa\) products for the residual–MOG head-to-head.
