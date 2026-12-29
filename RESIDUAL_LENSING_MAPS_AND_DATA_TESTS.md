# Residual Lensing Maps, Modified Gravity Theories, and Data-Test Status

Date: 2026-12-29

Pastes: **help.** Strengths (auto-lock, preserved galaxies, falsifiers) and gates (exact \(Q_2\), cluster lensing morphology) stand. This note advances residual lensing structure and confronts published data tests.

---

## 1. Residual lensing maps (single-metric theory)

In the residual framework, matter and light couple to the **same** metric. The lensing potential is the same potential that governs dynamics:

\[
\Phi_{\mathrm{lens}} = \Phi_{\mathrm{dyn}} = \Phi_N + \Phi_{\mathrm{res}},
\]

with

\[
\Phi_{\mathrm{res}} = \psi - \psi_a
\]

subject to global \(F\) (auto-lock at high \(g\)) and nested-leakage enhancement \(\chi(L)\) in deep / multi-halo systems.

### Map construction recipe

1. Build baryonic surface density \(\Sigma_b\) (stars + gas + ICM).  
2. Solve residual field equations with global \(F\) + conjugate + \(\chi(L)\) / overlap.  
3. Project \(\Phi_{\mathrm{res}}\) to convergence

\[
\kappa = \frac{\Sigma_{\mathrm{eff}}}{\Sigma_{\mathrm{crit}}},\qquad
\Sigma_{\mathrm{eff}} \leftrightarrow \nabla_\perp^2\Phi_{\mathrm{total}}.
\]

4. Peaks of \(\kappa\) must track **residual-weighted baryons**, not a collisionless fluid offset from gas and stars.

### Contrast with particle DM maps

| Feature | CDM lensing map | Residual map |
|---------|-----------------|--------------|
| Peak location | Collisionless halo (can offset from gas) | Residual-weighted baryons |
| Merger offset | Natural (Bullet) | **Not** natural at large scale |
| Cluster core | NFW-like DM | Enhanced residual + ICM |
| Isolated galaxy | Halo | Deep-MOND residual (simple IF) |

---

## 2. Modified gravity theories (cluster / lensing context)

| Theory | Galaxy success | Cluster residual mass | Lensing / mergers | GW |
|--------|----------------|----------------------|-------------------|-----|
| AQUAL / QUMOND | Strong (SPARC) | Factor \(\sim 2\text{--} few\) shortfall | Phantom can peak near galaxies; residual mass still needed | NR |
| TeVeS | Designed for lensing | Still short in clusters | Disformal; GW-troubled | Problematic |
| BIMOND | Possible | Model-dependent | Two-metric | Careful |
| Emergent / Verlinde | Mixed | Contested | Contested | — |
| **R-field residual** | Simple-IF deep limit | Nested leakage aims for factor \(\sim 2\text{--}3\) | Single metric; peaks track baryons | Prefer restricted Horndeski |

Literature (Famaey et al.; CLASH lensing): MOND residual missing mass in clusters often shows an inner core and a profile that can follow gas with an exponential cutoff \(\sim 400\,\mathrm{kpc}\), with missing-to-gas density ratio \(\sim 10\) in cores. That is the empirical target any residual enhancement (including nested leakage) must meet in both **amplitude and morphology**.

---

## 3. Data-test status (what published results say)

### A. Fossil groups (B discriminator)

CFHT weak-lensing study of four fossils (2024): high M/L relative to general groups, masses consistent with dynamics. Sample small.  
**Implication for B:** fossils being “darker” is compatible with depth-driven enhancement, but not yet decisive. Larger homogeneous fossil vs non-fossil stacks still required.

### B. Galaxy groups (MOND baseline)

Milgrom (groups sample): isolated groups can obey deep-MOND \(M\text{--}\sigma\) with stellar M/L \(\sim 1\), arguing against a universal large-scale MOND breakdown.  
**Implication:** residual theory should not over-boost ordinary groups; enhancement must turn on primarily for rich / deep systems.

### C. Bullet Cluster / mergers (sharp falsifier)

| Result | Content |
|--------|--------|
| Classical reading | Lensing peaks offset from gas, aligned with galaxies \(\Rightarrow\) collisionless mass |
| QUMOND modeling (2026) | Phantom surface density can peak near galaxies; qualitative match to lensing geometry; residual mass factor \(\sim 1.6\) still needed |
| Residual missing mass (2026) | Same order residual mass as other clusters; residual centered on galaxies |
| IGIMF / remnant baryons | Possible baryonic contribution to cores; spatial dynamics of remnants still open |

**For this framework:**  
- Large offsets from **all** baryons (stars+gas+remnants) remain dangerous.  
- Residual nested leakage that tracks **galaxies + bound baryons** (not free-streaming ICM alone) can partially mimic “peaks on galaxies.”  
- It does **not** automatically produce CDM-like free collisionless sheets. Bullet remains a **high-risk gate**, slightly softened by recent QUMOND morphology work but not closed.

### D. SPARC / galaxies

Simple IF remains competitive on SPARC; parameter-free \(a_0 \sim cH_0\) scales are under active test.  
**Implication:** deep limit of global \(F\) stays the correct galactic baseline for the residual program.

---

## 4. What we can and cannot claim from data today

| Claim | Status |
|-------|--------|
| Residual lensing must track baryon-weighted residual | Theory requirement |
| Nested leakage boost \(\sim 2\text{--}3\) in rich systems | Synthetic prediction in needed window |
| Fossils darker than busy groups at fixed mass | **Testable**; current fossil lensing sample too small for verdict |
| Bullet fully explained without residual mass | **Not supported** by literature |
| Bullet morphology impossible for all MG | **Too strong** — QUMOND can approximate peak placement |
| SPARC simple-IF baseline intact | **Supported** |

---

## 5. Next empirical actions (ordered)

1. Stack residual-boost predictions for published fossil vs high-\(N\) groups at matched baryonic mass.  
2. Compare predicted \(\kappa\) morphology (baryon-tracked) to CLASH / JWST Bullet maps with residual mass factor \(\sim 2\text{--}3\).  
3. Full exterior Solar System PDE for \(Q_2\) (still the local numerical seal).  
4. Only if B+C fail amplitude **and** morphology: revisit hybrid last-resort component.

---

## Bottom line

Residual lensing maps are single-metric and baryon-tracked; that is a hard, honest commitment. Modified-gravity cluster literature still requires residual mass of order the baryons, with profiles that often follow gas/galaxies — nested leakage aims at that amplitude. Fossil samples are suggestive but small; Bullet morphology is the sharpest risk, partially mitigated by recent QUMOND modeling but not eliminated. SPARC baseline remains sound. The program is **test-ready**; it is not yet **data-confirmed** on clusters.
