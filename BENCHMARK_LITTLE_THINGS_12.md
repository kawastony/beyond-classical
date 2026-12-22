# Pre-Registered Real-Map Benchmark (LITTLE THINGS n=12)

Date: 2026-12-22

## Protocol (fixed before scoring)

| Parameter | Value |
|-----------|-------|
| Intensity center | flux-weighted centroid inside 5% of P99 mask |
| Downsample | major axis → ~192 px |
| Ridge threshold | 0.55 × P90 of masked flux |
| Radial bins | 20 |
| Arc band | occupancy ∈ (0.08, 0.55) |
| Closure | occupancy > 0.55 |
| Score | peaks + 2·arc + 0.3·sharpness |
| **Shell zone** | score > 3 **and** arc > 0.2 **and** closure < 0.55 |

Percentile vs null: empirical-hole-like synthetic ensemble (n=80, mean score 2.13±0.60).

## Ranked benchmark table

| Galaxy | Score | Arc | Closure | Peaks | pct vs hole-nulls | Zone |
|--------|-------|-----|---------|-------|-------------------|------|
| **IC1613** | 5.52 | 0.50 | 0.25 | 4 | 100 | **True** |
| **DDO70** | 4.19 | 0.35 | 0.35 | 3 | 100 | **True** |
| **DDO50** | 4.06 | 0.30 | 0.40 | 3 | 100 | **True** |
| DDO210 | 3.90 | 0.20 | 0.35 | 3 | 100 | False (arc = 0.20 border) |
| **NGC4214** | 3.17 | 0.35 | 0.40 | 2 | 96 | **True** |
| NGC3738 | 2.90 | 0.15 | 0.15 | 2 | 96 | False |
| DDO43 | 2.83 | 0.15 | 0.35 | 2 | 96 | False |
| **WLM** | 2.29 | 0.40 | 0.25 | 1 | 49 | False (intermediate) |
| DDO155 | 1.86 | 0.15 | 0.30 | 1 | 49 | False |
| DDO154 | 1.26 | 0.35 | 0.25 | 0 | 0 | False |
| NGC2366 | 1.06 | 0.25 | 0.30 | 0 | 0 | False |
| **NGC1569** | 0.90 | 0.10 | 0.15 | 0 | 0 | False (negative anchor) |

## Summary

| Quantity | Value |
|----------|-------|
| n | 12 |
| Shell-zone | **4/12 (33%)** |
| Mean score | 2.83 |
| Positive anchor | NGC4214 (in zone) |
| Negative anchor | NGC1569 (out) |
| Intermediate | WLM (out, high arc) |
| Borderline | DDO210 (arc exactly 0.20) |

## Interpretation

- Zone membership is **selective**, not universal among dwarfs.
- High scorers are reproducible under the fixed protocol.
- Negatives and near-misses exist — required for a credible benchmark.
- Sample is still **dwarf-only**; spiral/ring controls remain the next real-data gap.

## Not claimed

This is **not** a residual-shell detection. It is a disciplined morphological benchmark showing the diagnostic is selective on real LITTLE THINGS mom0 maps under pre-registered cuts.

## Next

1. Add 5–8 real spiral/ringed mom0 maps when FITS available.
2. Position-level hole–ridge overlap for the 4 zone members.
3. Optional kinematic follow-up on zone members.
