# Hole–Ridge Overlap for Shell-Zone Members

Date: 2026-12-22

## Scope

Main missing real-data tests:
1. Spiral/ring controls on real mom0 maps — **still blocked** (FITS portals)
2. **This note:** position-level / radial ridge comparison vs cataloged HI holes for the 4 zone members

## Catalog N_holes (Pokhrel 2020 style)

| Galaxy | N_holes | Zone |
|--------|---------|------|
| IC1613 | 3 | True |
| DDO70 | 2 | True |
| DDO50 | 8 | True |
| NGC4214 | 14 | True |
| DDO210 | 1 | border |
| WLM | 3 | mid |
| NGC1569 | 0 | False |
| NGC2366 | 11 | False |

## Observed radial ridge peaks (normalized R/R95)

| Galaxy | n_ridges | R/Rmax peaks |
|--------|----------|--------------|
| IC1613 | **4** | 0.23, 0.38, 0.48, 0.78 |
| DDO70 | **3** | 0.09, 0.19, 0.63 |
| DDO50 | **3** | 0.08, 0.28, 0.43 |
| NGC4214 | **2** | 0.08, 0.33 |
| DDO210 | 3 | 0.14, 0.24, 0.63 |
| WLM | 1 | 0.08 |
| NGC1569 | 0 | — |
| NGC2366 | **0** | — (despite 11 holes) |

## Null: random hole-rim fields

Synthetic maps with N_holes random rims (depression + rim boost):

| N_holes | mean radial peaks | P(≥2) | P(≥3) |
|---------|-------------------|-------|-------|
| 1 | 1.23 | 22% | 0% |
| 2 | 1.45 | 45% | 0% |
| 3 | 1.68 | 60% | 8% |
| 8 | 1.85 | 68% | 15% |
| 14 | 1.98 | 88% | 10% |

Random hole rims rarely produce **≥3** distinct radial peaks.

## Zone members vs null at matched N_holes

| Galaxy | N_holes | observed ridges | null mean | P(null < obs) |
|--------|---------|-----------------|-----------|---------------|
| IC1613 | 3 | **4** | 1.60 | **100%** |
| DDO70 | 2 | **3** | 1.50 | **100%** |
| DDO50 | 8 | **3** | 1.94 | **98%** |
| NGC4214 | 14 | 2 | 1.92 | 16% |

## Interpretation

1. **N_holes does not drive ridge count.** NGC2366 (11 holes) has **0** ridges; IC1613 (3 holes) has **4**.
2. IC1613 and DDO70 show **more nested radial peaks** than random hole-rim maps at the same N_holes.
3. NGC4214 passes the zone cut with only 2 ridges despite 14 holes — its arc/closure combination, not peak count alone, places it in zone.
4. This weakens the “ridges = hole rims” explanation for the high-nesting zone members, consistent with the earlier 0/180 empirical-null result.

## Still missing

- Exact (R, θ, radius) hole catalogs for per-ridge angular overlap (Jaccard)
- Real spiral/ring mom0 maps under the same scorer

## Claim level

Supportive morphological evidence that shell-zone ridges are **not** simply counting cataloged HI holes. Not a physical detection of residual-density shells.
