# Full 2D Lensing Maps, QUMOND Methods, Detailed Analysis

Date: 2026-12-30

Synthetic 2D residual lensing for a Bullet-like geometry with gated memory, compared to a QUMOND-style phantom construction.

---

## 1. Geometry

| Component | Location (kpc) | Role |
|-----------|----------------|------|
| Shocked gas | \((0,0)\) | Dominant baryonic mass |
| Main galaxies | \((-180,+20)\) | Primary collisionless-like baryons |
| Bullet galaxies | \((+220,-15)\) | Secondary |
| Memory weight | \(m=e^{-t/\tau_0}\) | \(t=0.18\,\mathrm{Gyr}\), \(\tau_0=0.8\,\mathrm{Gyr}\) \(\Rightarrow\) \(m\approx 0.80\) |
| Nested boost | \(2.2\) | Cluster residual amplitude |

Grid: \(160^2\) over \(\pm 600\,\mathrm{kpc}\).

---

## 2. Residual theory map

\[
\Sigma_{\mathrm{res}} = (1-m)\Sigma_b + m\Sigma_{\mathrm{gal}},
\qquad
\Sigma_{\mathrm{tot}} = \Sigma_b + \chi\,\Sigma_{\mathrm{res}}.
\]

### Peak results

| Field | Peak \((x,y)\) [kpc] |
|-------|---------------------|
| Gas | \((-4,-4)\) |
| Baryon total | near gas |
| Residual | \((-177,+19)\) = main galaxies |
| **Total residual theory** | \((-177,+19)\) |

**Offset of total lensing peak from gas:** \(\mathbf{\sim 175\,kpc}\)

### Two-peak structure

| Peak | Location | Ratio |
|------|----------|-------|
| Primary | main galaxies | 1.00 |
| Secondary | near gas | 0.73 |
| Separation | \(\sim 174\,\mathrm{kpc}\) | |

Qualitative Bullet-like feature: **dominant lensing peak on galaxies, secondary near gas**, separation \(O(100\,\mathrm{kpc})\).

---

## 3. QUMOND-style comparison

Method sketch used here:

1. Newtonian potential from baryons (2D FFT Poisson).
2. \(\nu = \tfrac12+\sqrt{\tfrac14+a_0/g_N}\).
3. Phantom surface \(\propto(\nu-1)\Sigma_b\).
4. Total = baryon + phantom.

### QUMOND-like peaks

| Field | Peak |
|-------|------|
| QUMOND-like total | remains near **gas** (offset from gas \(\sim 8\,\mathrm{kpc}\) only) |
| Centroid shift vs baryon | \(\sim 0.1\,\mathrm{kpc}\) |

**Interpretation:** In this simplified phantom construction without additional residual mass on galaxies, QUMOND-like enhancement follows the dominant baryon (gas) and does **not** by itself open a 175 kpc galaxy-centered lensing peak. Literature QUMOND Bullet work adds more careful potential structure and still typically needs residual mass; the contrast here isolates the role of **memory-centered residual support**.

---

## 4. Detailed morphology metrics

| Metric | Residual+\(\tau\) | QUMOND-like toy |
|--------|------------------|-----------------|
| Peak–gas offset | \(\sim 175\,\mathrm{kpc}\) | \(\sim 8\,\mathrm{kpc}\) |
| Centroid shift vs baryon | \(\sim 8\,\mathrm{kpc}\) | \(\sim 0\) |
| Two-peak sep | \(\sim 174\,\mathrm{kpc}\) | weak / gas-dominated |
| Memory dependence | fades as \(e^{-t/\tau_0}\) | instantaneous |

---

## 5. QUMOND methods (field context)

| Step | Content |
|------|--------|
| Newtonian solve | \(\nabla^2\Phi_N = 4\pi G\rho_b\) |
| Algebraic phantom | \(\rho_{\mathrm{ph}}=\nabla\cdot[(\nu-1)\nabla\Phi_N]/(4\pi G)\) |
| Total potential | \(\nabla^2\Phi = 4\pi G(\rho_b+\rho_{\mathrm{ph}})\) |
| EFE | Boundary / external field in \(\nu\) argument |
| Numerics | Often easier than full AQUAL nonlinearity |

Residual+\(\tau\) differs by carrying **explicit time memory** of hierarchy/galaxy support, not only an instantaneous function of \(\nabla\Phi_N\).

---

## 6. Limits of this 2D analysis

| Done | Not done |
|------|----------|
| 2D synthetic \(\kappa\)-proxy maps | Real Bullet mass model from JWST/HST |
| Peak/centroid/two-peak metrics | Full reduced-shear likelihood |
| QUMOND-like control | Production QUMOND code + EFE boundary |
| \(\tau_0\)-driven morphology | Multi-snapshot hydro merger |

---

## Bottom line

In a controlled 2D Bullet-like geometry, residual theory with \(\tau_0=0.8\,\mathrm{Gyr}\) and nested boost produces a **galaxy-centered primary lensing peak \(\sim 175\,\mathrm{kpc}\) from the gas**, with a secondary gas peak — the qualitative morphology the mechanism was built for. A simple instantaneous QUMOND-like phantom on the same baryons stays gas-centered. This strengthens the case that **memory**, not only MOND nonlinearity, is doing essential work — while still stopping short of a fit to published Bullet convergence maps.
