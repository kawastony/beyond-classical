# Kinematic Metrics, THINGS Methodology, and Next Gate

Date: 2026-12-23

## Goal of this step

Rung 8: test whether **tight morphology class** (DDO50, DDO70, NGC4214) differs kinematically from spiral/ring flow.

## THINGS / LITTLE THINGS data products (methodology)

### THINGS (Walter et al. 2008)
- VLA B+C+D; ~6″ natural / ~10″ robust
- Products: cubes, mom0, **mom1 (velocity field)**, mom2 (dispersion)
- Public: historically MPIA `Data_files` (mom0/mom1 retrieved here for NGC2403, NGC4736, etc.)

### LITTLE THINGS (Hunter et al. 2012; Oh et al. 2015)
- VLA HI for nearby dwarfs; multi-scale CLEAN
- Documented products (NRAO):
  - cubes: `[gal]_NA_ICL001.FITS`, `[gal]_R_ICL001.FITS`
  - mom0: `[gal]_NA_X0_P_R.FITS`, `[gal]_R_X0_P_R.FITS`
  - **mom1:** `[gal]_NA_XMOM1.FITS`, `[gal]_R_XMOM1.FITS`
  - mom2: `[gal]_NA_XMOM2.FITS`, `[gal]_R_XMOM2.FITS`
- Portal: https://science.nrao.edu/science/surveys/littlethings/data

### Acquisition status (this environment)

| Product | Status |
|---------|--------|
| LITTLE THINGS mom0 (12 maps) | previously downloaded; local copies retained |
| THINGS spiral mom0 + mom1 | MPIA links worked (NGC2403, NGC4736, …) |
| LITTLE THINGS mom1 (DDO50/70/NGC4214) | **404 on all tested URL patterns** (server paths changed or restricted) |

**Action needed:** download mom1 from the NRAO LITTLE THINGS data portal in a browser and upload:
- `DDO50_*XMOM1*.FITS`
- `DDO70_*XMOM1*.FITS`
- `NGC4214_*XMOM1*.FITS`

## Kinematic metric set (pre-registered)

| Metric | Definition | Spiral expectation | Shell-like expectation |
|--------|------------|--------------------|------------------------|
| **midRMS** | residual std after linear Vsys+gradient model, mid-disk | moderate (arms, warps) | moderate |
| **ridgeRMS** | residual std on intensity ridges | often elevated | elevated if expansion |
| **rad_corr** | corr(R, V_residual) on ridges | ~0 (no radial expansion) | systematic if expanding shells |
| **az_amp** | std of azimuthally binned ridge residuals | **high** if arm streaming | **lower / fragmented** |
| (future) **ridge velocity continuity** | spatial coherence of residual sign along ridge | high along arms | low / patchy |
| (future) **local σ_v** | mom2 on ridges vs off | feedback rims high | depends |

Simple linear residual is a **pilot** model only; full tilted-ring residuals (GIPSY/3D-Barolo style) are preferred when cubes exist.

## Spiral control pilot (available mom1)

Units: km/s (THINGS BUNIT=METR/SEC ÷ 1000).

| Galaxy | Vsys | midRMS | ridgeRMS | rad_corr | az_amp |
|--------|------|--------|----------|----------|--------|
| NGC2403 | 136.7 | 21.4 | 30.6 | −0.13 | **22.8** |
| NGC4736 | 308.6 | 29.1 | 40.7 | +0.20 | **29.1** |

Spirals show **substantial azimuthal residual amplitude** on ridges (arm-streaming consistent). No strong radial residual correlation.

## What to do when tight-class mom1 arrives

1. Run the **same** residual pipeline on DDO50, DDO70, NGC4214.
2. Compare **az_amp** and **rad_corr** to spiral controls.
3. Decision rule (honest):
   - **A (supportive):** lower az_amp + higher |rad_corr| or patchy ridge continuity vs spirals
   - **B (negative completion):** residual structure consistent with spiral controls → ordinary disk flow

## Survey context for kinematics

- Oh et al. (2015) published LITTLE THINGS rotation curves / mass models for 26 dwarfs — tilted-ring work already exists; residual maps can build on those geometries.
- de Blok et al. (2008) did the same for THINGS spirals.
- Using published PA/inc from those papers improves on the linear residual pilot.

## Status

| Item | State |
|------|-------|
| Metric specification | defined |
| Spiral mom1 pilot | done |
| Tight-class mom1 | **blocked — needs upload** |
| Rung 8 completion | pending data |

Upload the three LITTLE THINGS mom1 maps and the comparison can run immediately under the metrics above.
