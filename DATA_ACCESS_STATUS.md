# Data Access Status for Survey Sample

Date: 2026-12-20

## Attempted sources

| Source | Result |
|--------|--------|
| NRAO LITTLE THINGS data portal (`science.nrao.edu/.../littlethings/data`) | HTTP 404 from this environment |
| Per-galaxy LITTLE THINGS pages (`.../data/{galaxy}.html`) | HTTP 404 |
| MPIA THINGS Data pages | Connection reset / RemoteDisconnected |
| GitHub third-party cache (NGC 2403 mom0/mom1) | **Success** — only galaxy available |

Bulk automated scrape of official THINGS / LITTLE THINGS Moment-0 FITS maps is **not currently possible** from this sandbox (portal paths return 404 or drop the connection).

## What remains available here

- Full radial-nesting pipeline
- Richer null family + ring controls
- Ranked-table workflow
- NGC 2403 pilot results

## What you should run locally

Download Moment-0 maps on a machine with browser/portal access:

**LITTLE THINGS** (NRAO):
- Portal: https://science.nrao.edu/science/surveys/littlethings/data
- Target names: `[galaxy]_NA_X0_P_R.FITS` or `[galaxy]_R_X0_P_R.FITS`

**THINGS** (MPIA):
- Archive: http://www.mpia.de/THINGS
- Target names: `[GALAXY]_NA_MOM0_THINGS.FITS` or `[GALAXY]_RO_MOM0_THINGS.FITS`

Place files in a directory and point the nesting-score pipeline at them. The analysis code already used for NGC 2403 generalizes: for each FITS, downsample, mask, score, compare to morph-matched nulls, record z_null, Δshell, ring_closure, arc.

## Status

Survey-scale test is **blocked on data access**, not on method. Once a local folder of mom0 maps is available, the sample table can be filled without further methodological invention.
