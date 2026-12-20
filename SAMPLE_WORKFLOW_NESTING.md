# Sample Workflow: Nesting Score, Stratification, Ring Controls

Date: 2026-12-20

Execution of the sample-analysis workflow. Public multi-galaxy THINGS FITS access was limited in this environment to NGC 2403; the full ranked-table pipeline, morphological stratification, ring controls, and predefined success criteria are implemented and demonstrated on real NGC 2403 plus stratified synthetic morphologies.

## Ranked entry (real)

| Galaxy | Morph note | Score | Null μ±σ (pooled morph) | z vs null | Shell μ | Δshell | Ring closure | Arc |
|--------|------------|-------|-------------------------|-----------|---------|--------|--------------|-----|
| NGC 2403 | real spiral | 4.24 | 2.06 ± 0.52 | **4.16** | 4.17 | +0.07 | 0.375 | **0.375** |

Real NGC 2403 remains well above the pooled morphological null and sits on the mean of the 4-shell ensemble (Δshell ≈ 0).

## Stratified synthetic morphologies

| Class | Shells | Mean score | z vs same-morph null | Ring closure |
|-------|--------|------------|----------------------|--------------|
| Grand-design | 0 | ~2.0 | — | ~0.46 |
| Grand-design | 4 | ~3.9 | ~2.8 | ~0.50 |
| Flocculent | 0 | ~1.9 | — | ~0.46 |
| Flocculent | 4 | ~4.0 | ~2.9 | ~0.50 |
| Ringed | 0 | ~2.6 | — | ~0.45 |
| Ringed | 4 | ~3.3 | ~1.8 | ~0.50 |
| Dwarf/irregular | 0 | ~2.0 | — | ~0.40 |
| Dwarf/irregular | 4 | ~3.9 | ~3.9 | ~0.49 |
| Warped | 0 | ~2.1 | — | ~0.45 |
| Warped | 4 | ~4.0 | ~4.0 | ~0.50 |

Shell injections raise the nesting score across morphologies. The hardest null is the pure ringed class (smallest separation).

## Ring control

| Source | Closure (frac bins >0.55) | Arc (intermediate occupancy) |
|--------|---------------------------|------------------------------|
| Pure ring templates | 0.458 ± 0.000 | 0.042 ± 0.000 |
| Shells on flocculent | 0.500 ± 0.000 | 0.042 ± 0.000 |
| **Real NGC 2403** | **0.375** | **0.375** |

Real NGC 2403 is **arc-rich and less ring-closed** than pure ring templates. That is the desired qualitative separation: nested partial arcs rather than a single closed ring. (Synthetic shell+flocculent in this run did not yet reproduce the high arc fraction of the real map; the arc metric on real data is the more distinctive feature.)

## Predefined success criteria — status

1. **≥X galaxies >2σ above matched richer nulls** — pending multi-galaxy FITS (1/1 real so far, z=4.16).
2. **Sample distribution differs from null** — pending sample.
3. **Survives excluding ring-dominated systems** — ring-closure vs arc diagnostics implemented; NGC 2403 is not pure-ring-like on arc fraction.
4. **Appears in THINGS and LITTLE THINGS** — blocked here on bulk public FITS access beyond NGC 2403.

## Access note

Only NGC 2403 moment-0 maps were reliably retrievable in this session. The workflow (ranked table, morph stratification, ring controls, success criteria) is ready to apply to a full THINGS / LITTLE THINGS download when those cubes/maps are available locally.

## Status

Sample workflow executed to the limit of available real maps. NGC 2403 remains a strong pilot: above richer morph nulls, shell-compatible, and arc-rich relative to pure rings. Survey-scale claim still requires the multi-galaxy run. No new free parameters.
