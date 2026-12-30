# Do the Pastes Help? MOG Literature Sources and Abell 520

Date: 2026-12-30

---

## 1. Do the pastes help?

**Yes.**

They correct an over-optimistic view of “ready-made Bullet FITS” and replace it with a realistic pipeline:

| Layer | Reality |
|-------|--------|
| X-ray gas | Chandra event files / ObsIDs — not a turnkey 3D density cube |
| Galaxies | HST/MAST + catalogs + M/L priors |
| \(\kappa\) maps | Unevenly archived; often reconstruct from shear or digitize contours |
| MOG baseline | Literature framing (Brownstein & Moffat 2007), not a plug-and-play predicted \(\kappa\) grid |

Practical order they give is right: **lock one WCS first**, score **invariant summaries** (offsets, aperture masses) before pixel residual norms, and log **nuisance controls** (inclination, M/L, projection) even when \(\tau_0\) is fixed.

That is the correct way to run the decisive head-to-head without fake precision.

---

## 2. MOG literature sources (Bullet / lensing)

| Paper | Content |
|-------|--------|
| **Brownstein & Moffat 2007** (MNRAS; arXiv:astro-ph/0702146) | Primary MOG Bullet analysis: King \(\beta\)-model gas, MOG \(\kappa\) without non-baryonic DM; claims excellent 2D \(\kappa\) fits and accounts for \(\Sigma\)–\(\kappa\) offset; gas/galaxy mass fractions |
| **Moffat, Rahvar & Toth 2012** (arXiv:1204.2985) | MOG lensing: Einstein rings, **Abell 520**, and Bullet; claims good agreement with observation |
| Later STVG/MOG cluster / kSZ work | Cluster force law and large-scale \(1/r^2\) behavior after Yukawa transition |

**Benchmark implication:** compare residual+memory against **these published MOG claims** (peak positions, enclosed-mass ratios, morphology), not against an imagined universal MOG FITS product. Re-implementing their kernel on a common WCS is the hard but fair route; literature peak/centroid comparisons are the minimal route.

---

## 3. Abell 520 (“Train Wreck”)

### Why it matters

Abell 520 (\(z\approx 0.2\)) is a multi-component merger often contrasted with the Bullet:

| Feature | Bullet-like | Abell 520–specific |
|---------|-------------|---------------------|
| Gas vs galaxies | Offset (ram pressure) | Present |
| Lensing vs galaxies | Usually co-located | Contested **dark core** near X-ray peak with few galaxies |
| Interpretation | Supports collisionless mass | Possible challenge to collisionless DM **or** reconstruction systematics |

### Observational status (literature tension)

| Claim | Source class |
|-------|----------------|
| Significant dark core (mass near gas, poor in galaxies); high implied DM cross-section | Mahdavi et al. 2007; some HST/CFHT reconstructions |
| Dark core weaker or absent; mass tracks light after gas subtraction | Clowe et al. and independent HST analyses; sparsity-based maps reduce significance |

**Consensus is not settled.** Later work often finds the “dark core” at lower significance or absent depending on catalog and method. A520 is therefore a **stress test with higher systematic risk** than Bullet, not a cleaner second Bullet.

### For residual+memory / MOG

| Theory | Bullet | Abell 520 |
|--------|--------|-----------|
| Residual+memory | Galaxy-centered peaks via \(\tau\) memory | A gas-centered mass peak with **no** galaxy memory channel is harder — would require residual locked to gas or multi-epoch geometry |
| MOG (2012 claim) | Agreement claimed | Agreement claimed |
| CDM | Natural if dark core weak/absent | Tension if dark core real and strong |

**Program stance:** treat A520 as a **secondary falsifier** after Bullet. Do not tune \(\tau_0\) on A520 until Bullet invariant metrics are locked. If a robust dark core (mass on gas, empty of galaxies) survives modern maps, residual memory centered on galaxies is stressed unless a gas-associated residual channel is derived independently.

---

## 4. Updated benchmark posture

1. **Primary:** Bullet invariant summaries (peak–gas offset, galaxy co-location, aperture mass ratios) with fixed \(\tau_0\).  
2. **Literature MOG:** Brownstein & Moffat 2007 / Moffat et al. 2012 as the comparison baseline.  
3. **Secondary:** Abell 520 only after Bullet scores are stable; watch dark-core significance.  
4. **Data reality:** Chandra ObsIDs, HST proposal 10200, published \(\kappa\)/shear products — WCS-locked, not fantasy FITS drops.

---

## Bottom line

Pastes help: they force a professional data path and kill “just download \(\kappa\)” illusions. MOG’s main published Bullet/A520 claims are Brownstein & Moffat 2007 and Moffat et al. 2012. Abell 520 remains a controversial dark-core system and a secondary, higher-risk test for any theory that ties residual mass tightly to galaxies.
