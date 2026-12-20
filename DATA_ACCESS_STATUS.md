# Data Access Status for Survey Sample

Date: 2026-12-20

## Attempted sources

| Source | Result |
|--------|--------|
| MPIA THINGS direct FITS (`.../NGC_2403/..._RO_MOM0_THINGS.FITS` and NA variants) | **RemoteDisconnected** |
| MPIA THINGS Data.html | **RemoteDisconnected** |
| NRAO LITTLE THINGS data portal | HTTP 404 |
| Per-galaxy LITTLE THINGS pages | HTTP 404 |
| Lowell LITTLE THINGS pages | 403 / 404 / DNS failure |
| GitHub third-party cache (NGC 2403 mom0/mom1) | **Success** — only galaxy available |

Bulk download of the stratified THINGS pilot batch is **not possible from this sandbox**. Failure mode is archive/network access, not missing analysis code.

## What remains available here

- Full radial-nesting pipeline
- Richer null family + ring controls
- Ranked-table workflow
- NGC 2403 pilot results

## What to run outside this sandbox

```bash
mkdir -p fits/things && cd fits/things
BASE="https://www.mpia.de/THINGS/Data"
for g in NGC_2403 NGC_5194 NGC_3184 NGC_2841 NGC_5055 NGC_6946 NGC_7793 IC_2574; do
  curl -L -O "${BASE}/${g}/${g}_RO_MOM0_THINGS.FITS"
done
```

Upload the resulting FITS (or a zip) into this workspace to fill the sample table: score, matched nulls, z_null, Δshell, ring_closure, arc.

## Status

Method ready. Multi-galaxy FITS not obtainable here. NGC 2403 remains the only real-map result.
