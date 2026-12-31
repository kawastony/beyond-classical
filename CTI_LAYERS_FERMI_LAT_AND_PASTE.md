# ACIS CTI Correction Layers, Fermi-LAT Gamma Rays, and Paste Guidance

Date: 2026-12-31

---

## 1. Does the paste help?

**Yes.**

| Point | Assessment |
|-------|------------|
| Who does CTI/TGAIN work | Calibration teams + observers + grad students — accurate |
| Difficulty | High in software/dependency friction, low in fundamental theory — accurate |
| Theorist time cost | Full evt2 reprocessing is usually the wrong bottleneck for a residual-memory paper |
| Better options | **Published gas/\(T\) profiles** and/or **observer collaboration** — correct strategy |

**Adopted posture for this program:** use literature-derived ICM maps and lensing constraints for morphology/amplitude tests; only invest in raw CIAO reduction if a collaborator or a specific unpublished product demands it.

---

## 2. ACIS CTI correction layers (explained)

Think of CTI correction as a **stack of maps and scalings**, not a single number.

### Layer A — Spatial trap density (the trap map)

- Per CCD: 1024\(\times\)1024 array of relative trap density.  
- Parallel (CHIPY transfers) and serial (CHIPX) maps.  
- Tells the algorithm *where* charge is lost as the cloud is clocked to the readout.

### Layer B — Temperature index

- Modern CALDB: trap maps are **3D** — `1024 × 1024 × N`.  
- Each layer \(N\) is valid for a focal-plane temperature window `[TEMP_LO, TEMP_HI)`.  
- Event’s \(T_{\mathrm{FP}}\) (from MTL) selects the layer.  
- Warm observations use different trap structure than cold ones.

### Layer C — Energy dependence

- Fractional charge loss depends on energy: roughly \(\Delta\mathrm{PHA} \propto E^{a}\).  
- Modern files: **\(a = f(T)\)** — separate power-law index per temperature bin.  
- Older files: one global index for all temperatures.

### Layer D — Temperature amplitude law

- How overall CTI strength scales with FP temperature.  
- Old: linear in \(T\).  
- New (\(\sim\)2022+): **quadratic** in \(T\), calibrated on ECS and warm data.

### Layer E — Time-dependent residual gain (TGAIN)

- After spatial CTI correction, a residual **time-dependent gain** drift remains (damage evolution, electronics).  
- Corrected by **TGAIN** files (ECS line centroids vs epoch), applied in `acis_process_events`.  
- This is *after* the trap-map layers, not a substitute for them.

### Pipeline order (conceptual)

```
raw islands (PHAS)
  → apply trap maps (Layers A–D: space, T, E)
  → apply TGAIN (Layer E: epoch)
  → grade / filter → evt2
  → spectra / images with matching RMF/ARF
```

Mismatching any layer (wrong CALDB, wrong CIAO, missing MTL temperature) yields silent spectral bias — exactly the “bureaucratic nightmare” the paste describes.

---

## 3. Fermi-LAT gamma rays (compact)

| Aspect | Content |
|--------|--------|
| Band | \(\sim 20\,\mathrm{MeV}\) – \(>300\,\mathrm{GeV}\) (survey) |
| Reconstruction | Pass 8 |
| Catalogs | 4FGL-DR4 (14 yr, \(\sim 7194\) sources); FL16Y (16 yr list toward 5FGL) |
| Clusters | Mostly upper limits; rare excesses rarely survive as clean DM |
| GCE | Persistent; DM preferred regions often tensioned by dSph limits |
| Role vs residual theory | External consistency (no required WIMP signal); not a Bullet morphology tool |

GBM (prior note) covers keV–MeV transients; LAT covers the steady / long-lived GeV sky; CTAO extends to TeV.

---

## 4. What to do for Bullet tests (aligned with paste)

1. Prefer **published** gas density / temperature / surface-brightness profiles from Markevitch, Clowe, Bradač, and recent JWST-era mass papers.  
2. Prefer **published** lensing peak positions and aperture masses over DIY \(\kappa\) from scratch.  
3. Keep \(\tau_0\) fixed; score invariant morphology metrics.  
4. Treat MOG via Brownstein & Moffat / Moffat et al. **published** claims, not a fictional FITS grid.  
5. Only open the CIAO trap-map stack if an observer collaborator needs a custom reduction.

---

## Bottom line

CTI correction is a **layered** system: spatial traps → temperature slice → energy index → \(T\)-amplitude → residual TGAIN. The paste is right that owning that stack is observer/calibration work. For residual+memory, published Bullet profiles plus fixed-\(\tau_0\) morphology tests remain the efficient path; Fermi-LAT supplies particle-DM context, not the primary lensing battlefield.
