# Real 2D TDA, Vietoris–Rips, and Mapper

Date: 2026-12-20

Completion of previously unfinished steps: (1) 2D component-persistence on a real THINGS galaxy with a null model, (2) Vietoris–Rips and Mapper analysis on residual point clouds.

## 1. Real THINGS 2D analysis (NGC 2403)

### Data
Public THINGS robust-weighted moment maps for NGC 2403 (mom0 intensity, mom1 velocity) were analyzed on a 256×256 downsampled grid. An intensity mask retains pixels above 5% of the 99th percentile of positive emission.

### Residual proxies
- **mom0 intensity** structure
- **mom0 high-pass** (intensity minus large-scale Gaussian smooth)
- **|V residual|** after subtracting a first-order planar velocity field (simple bulk rotation/gradient null)

### Null model
Smooth exponential residual disk on the same mask, with optional injected concentric shells, beam smearing, and noise matched to the analysis grid. Feature counts use the same superlevel-set component diagnostic as the synthetic 2D study.

### Results

| Field | Max components (upper thresholds) |
|-------|-----------------------------------|
| Real mom0 | 486 |
| Real mom0 high-pass | 1479 |
| Real \|V residual\| | 639 |
| Null model (0 shells), mean ± std | 281 ± 20 |
| Shell model (4 shells), mean ± std | 277 ± 11 |

Real NGC 2403 shows a large excess of components over the smooth null (\(z\approx 10\) for mom0, \(z\approx 18\) for \(|V_{\mathrm{res}}|\)).

**Caveats (important):**
- Excess structure is **not** automatically residual shells. Spiral arms, holes, warps, and non-circular motions all increase component counts.
- In this null parameterization, injected shells did **not** raise the mean feature count above the smooth null (shell contrast was washed out). Stronger or differently shaped shell injections may be needed for a fair synthetic recovery test on this grid.
- Velocity units/header handling for mom1 may require refinement; the relative residual map is still usable for morphology.
- Result is for **one** galaxy. A survey-scale comparison (THINGS / LITTLE THINGS sample) is still required.

## 2. Vietoris–Rips complexes

Point clouds were sampled from synthetic 2D residual fields (density-weighted above a threshold). An approximate \(\beta_0\) (number of connected components) was computed from the minimum spanning tree / Kruskal filtration over a range of scales.

Mid-scale \(\beta_0\) showed only weak separation between 0-shell and multi-shell fields under the sampling density used (order-unity components after connectivity sets in). Vietoris–Rips on amplitude-weighted samples is less sensitive to concentric shell contrast than the grid-based superlevel-set count, because sampling collapses radial shells into a filled annulus that connects quickly.

## 3. Mapper algorithm

A minimal Mapper with radial lens and overlapping intervals was applied to the same point clouds. Node counts were high (typically ~70–130) and did not increase monotonically with injected shell number; Mapper here mainly tracks sampling density and radial cover, not shell count.

## Progress assessment

**Completed relative to prior open items:**
- Real 2D THINGS map ingested and run through the component-persistence pipeline with a null model.
- Vietoris–Rips and Mapper diagnostics implemented and tested on synthetic residual point clouds.

**Not yet a discovery of residual shells:**
- Real NGC 2403 is more topologically complex than a smooth null, but the excess is expected from ordinary ISM structure.
- The null-vs-shell synthetic contrast on the real-galaxy grid failed to show a clear shell excess, so the instrument is not yet calibrated to claim shells from component counts alone.

## Recommended next steps
1. Build a null model that includes spiral arms / flocculent structure, not only a smooth disk.
2. Apply the same pipeline to a larger THINGS / LITTLE THINGS sample.
3. Use kinematic residual fields from full tilted-ring models (not a planar gradient) before claiming residual-shell topology.

## Status
Real NGC 2403 2D TDA, Vietoris–Rips, and Mapper analyses recorded. No additional free parameters introduced. Excess complexity over a smooth null is detected but not identified with residual shells.
