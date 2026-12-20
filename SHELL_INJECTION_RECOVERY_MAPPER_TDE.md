# Shell Injection–Recovery, Mapper Topology, and Tidal Disruption Events

Date: 2026-12-20

## 1. Realistic nulls + radial-nesting injection–recovery

### Null content
Synthetic galaxies include exponential disk, spiral arms, flocculent patchiness, feedback holes, mild lopsidedness/warp, beam smearing, and noise. Optional concentric residual shells are injected on top.

### Shell-specific statistic
A radial-nesting score combines:
- number of peaks in the radial profile of ridge occupancy (recurrence at quasi-discrete radii),
- fraction of radial bins with intermediate angular occupancy (arc-like, not empty and not fully filled),
- relative edge sharpness on ridges.

This targets nested arc structure rather than generic topological fragmentation.

### Results (12 trials per configuration)

| Shells | Spiral | Patch | Mean score | Peaks | Components |
|--------|--------|-------|------------|-------|------------|
| 0 | 0.00–0.45 | 0.1–0.3 | ~1.9–2.1 | ~1.2–1.4 | ~9–12 |
| 4 | 0.00–0.45 | 0.1–0.3 | ~2.9–3.5 | ~2.4–2.9 | ~13–31 |

Separation of 4-shell vs 0-shell scores under contamination:

| Spiral | Patch | Δscore | Separation |
|--------|-------|--------|------------|
| 0.00 | 0.10 | 0.90 | 1.8σ |
| 0.00 | 0.30 | 1.54 | 2.9σ |
| 0.25 | 0.10 | 1.26 | 2.8σ |
| 0.25 | 0.30 | 1.50 | 3.2σ |
| 0.45 | 0.10 | 1.35 | 2.8σ |
| 0.45 | 0.30 | 1.35 | 2.4σ |

**Finding:** The radial-nesting score recovers 4-shell injections at ~2–3σ even under strong spirals and patchiness. Generic component counts remain high for both classes and are less discriminative. Two-shell injections are **not** cleanly recovered (score stays near the no-shell baseline).

**Detection boundary (current setup):** shells are recoverable when number ≳ 4 and contrast is moderate; 2-shell configurations fall below the separation threshold against realistic contamination.

## 2. Mapper network topology

Mapper graphs (radial lens, overlapping intervals, local clustering) were built on density-weighted point clouds from residual fields.

| Shells | Nodes | Edges | Components | Cyclomatic | Mean degree |
|--------|-------|-------|------------|------------|-------------|
| 0 | ~15 | ~13 | ~1.3 | ~0.1 | ~1.8 |
| 2–6 | ~14–16 | ~12–15 | ~1.3–2.5 | ~0.1 | ~1.7 |

Mapper topology does **not** provide a strong shell discriminator under this lens. Graphs remain path-like with few cycles. Mapper remains a secondary descriptor, not a primary shell detector.

## 3. Tidal disruption events (exploratory)

Tidal disruption events (TDEs) occur when a star is disrupted by a supermassive black hole. In the residual-density / phase-coherence language:

- The disruption radius and debris stream geometry are set by the black-hole potential (continuum residual gravity), not by galactic residual shells.
- A schematic link exists only at the level of effective mass: residual density augments \(M_{\mathrm{eff}}\) and therefore the tidal radius \(r_t \sim R_\star (M_{\mathrm{eff}}/M_\star)^{1/3}\).
- No quantitative TDE rate, light-curve, or flare prediction has been derived from \(\mathcal{R}=5.36\).
- Claiming residual shells as a driver of TDE demographics would be unsupported; TDEs probe nuclear dynamics, not galactic residual nesting.

**Status:** TDE connection is noted as speculative and non-diagnostic for the shell program. No free parameters added.

## Overall status

Realistic null injection–recovery with a radial-nesting statistic is in place and shows ~2–3σ separation for 4-shell injections under spiral/patchy contamination. Mapper topology is weak for this task. TDEs are not a useful near-term probe of residual shells. Next: apply the radial-nesting score to real THINGS / LITTLE THINGS intensity maps with the same null calibration.
