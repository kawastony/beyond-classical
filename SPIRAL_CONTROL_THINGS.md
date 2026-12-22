# THINGS Spiral Control Sample (Real Scorer)

Date: 2026-12-23

## Access

MPIA THINGS `Data_files` URLs succeeded (NRAO littlethings paths for spirals 404).

| Galaxy | File size | Shape |
|--------|-----------|-------|
| NGC 2403 | 16.8 MB | 2048×2048 |
| NGC 3198 | 4.3 MB | 1024×1024 |
| NGC 4736 | 4.3 MB | 1024×1024 |
| NGC 5055 | 4.3 MB | 1024×1024 |

## Pre-registered cut (unchanged)

`score > 3` **and** `arc > 0.2` **and** `closure < 0.55`

## Results (repository radial-nesting scorer)

| Galaxy | Type | Score | Arc | Closure | Zone |
|--------|------|-------|-----|---------|------|
| **NGC 2403** | late-type spiral | 4.19 | 0.35 | 0.40 | **True** |
| **NGC 3198** | unbarred spiral | 3.43 | 0.50 | 0.25 | **True** |
| **NGC 4736** | early-type / ringed | 4.85 | 0.65 | 0.30 | **True** |
| **NGC 5055** | flocculent spiral | 4.65 | 0.50 | 0.25 | **True** |

**Spiral zone rate: 4/4 (100%)**

## Comparison to dwarf benchmark

| Sample | n | Zone rate |
|--------|---|-----------|
| LITTLE THINGS dwarfs | 12 | **33% (4/12)** |
| THINGS spirals | 4 | **100% (4/4)** |

## Critical interpretation

This is **not** a success for the residual-shell reading of the zone.

1. Ordinary spirals (including ringed NGC 4736 and arm-bearing systems) enter the shell zone at high rate.
2. The current morphological diagnostic is **not selective against spiral/ring structure** on real maps.
3. Earlier synthetic *closed-ring* nulls stayed out of zone; real spiral maps do not. Real spiral morphology (partial arms, multi-ridge intensity, beam-smoothed structure) is richer than the synthetic closed annuli.
4. Dwarf zone members remain interesting, but the zone **cannot yet be claimed as dwarf-shell-specific**.

## Colab correction

Prior Colab run:
- Used **mock** formulas (`score = 3 + std/100`)
- Treated **NGC3738** as spiral (it is a LITTLE THINGS **dwarf**, real score 2.90, zone=False)
- NGC2403 failed to download on that path

Those results are invalid for spiral control claims.

## Implications for the program

| Status | Item |
|--------|------|
| Weakened | “Zone = residual shells unique to some dwarfs” |
| Intact | Hole nulls still fail; N_holes ≠ ridges |
| Required next | Tighten diagnostic (e.g. stronger closure veto, arm-filtered ridges, kinematic coherence) **or** accept zone as generic multi-ridge morphology |

## Claim level

Honest negative control result: under the pre-registered cut, real THINGS spirals pass. The classifier is not yet a residual-shell selector.
