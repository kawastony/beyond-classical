# THINGS Nesting Score and Mapper Cycle Detection

Date: 2026-12-20

## Radial-nesting score on THINGS NGC 2403

THINGS robust-weighted mom0 for NGC 2403 was downsampled to 256×256 and scored with the radial-nesting statistic (radial recurrence of ridge occupancy + arc-like angular coverage + edge sharpness).

### Real galaxy

| Quantity | Value |
|----------|-------|
| Score | 4.24 |
| Radial peaks | 3 |
| Arc fraction | 0.375 |
| Edge sharpness | 1.64 |

### Calibration on same mask

| Model | Mean score ± std |
|-------|------------------|
| Realistic null (spiral + patch, 0 shells) | 1.54 ± 0.03 |
| Injected 4 shells + spiral + patch | 3.50 ± 0.22 |
| Real NGC 2403 | 4.24 |

Real NGC 2403 lies **above** the 4-shell injection mean (\(+3.4\sigma\) relative to the shell ensemble scatter) and far above the smooth-spiral null.

### Interpretation (cautious)

- The null standard deviation is artificially small because the synthetic spiral/patch model is still more homogeneous than a real multi-arm, star-forming disk. The extreme \(z\) vs null should not be over-read.
- The comparison to the 4-shell ensemble is more meaningful: NGC 2403’s radial-nesting score is consistent with (or slightly stronger than) moderate multi-shell injections under the current generator.
- This is **still one galaxy**. Spiral arms and rings in HI can produce radial peaks without residual-density shells. The result is a positive pilot, not a detection claim.

## Mapper graph cycle detection methods

Four cycle-related diagnostics were implemented on Mapper graphs (radial lens, overlapping intervals):

1. **Cyclomatic number** \(E - V + C\) (dimension of the cycle space).
2. **Triangle count** (3-cycles).
3. **Girth** (shortest cycle length via BFS).
4. **Component count** of the Mapper graph.

### Results

| Source | Nodes | Edges | Cyclomatic | Triangles | Girth |
|--------|-------|-------|------------|-----------|-------|
| Real NGC 2403 | 18 | 17 | 0 | 0 | none |
| Null ensemble | ~path | ~path | 0.00 ± 0.00 | 0 | — |
| 4-shell ensemble | ~path | ~path | 0.20 ± 0.40 | 0 | — |

Mapper graphs remain essentially trees. Cycle-based topology does **not** separate shells from nulls under this lens. Radial-lens Mapper is a poor shell detector; cycle metrics add little beyond the nesting score.

## Status

Radial-nesting score applied to real THINGS NGC 2403 with null and shell calibration. Score is high and shell-consistent, but sample size is one and astrophysical confounders remain. Mapper cycle detection methods implemented; they do not discriminate shells. No new free parameters. Next: expand to a THINGS / LITTLE THINGS sample and tighten nulls with multi-arm / ring templates.
