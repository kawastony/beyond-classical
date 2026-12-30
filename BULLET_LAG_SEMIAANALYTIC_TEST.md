# Semi-Analytic Bullet Residual-Lag Test (\(\tau_0\approx 0.8\,\mathrm{Gyr}\))

Date: 2026-12-30

Paste suggestion: test whether \(f_{\mathrm{geom}}\approx 0.01\Rightarrow\tau_0\approx 0.8\,\mathrm{Gyr}\) can produce lensing-relevant offsets in a Bullet-like encounter.

**This is not a full hydro + lensing simulation.** It is an order-of-magnitude lag/centroid estimate.

---

## Setup

- Relative velocity \(v_{\mathrm{rel}}\sim 4000\,\mathrm{km\,s^{-1}}\)
- Residual memory: \(w(t)-w_{\mathrm{gas}}\propto e^{-t/\tau_0}\)
- Residual centroid offset from shocked gas \(\sim e^{-t/\tau_0}\times\) (galaxy–gas separation)
- \(\tau_0 = 0.8\,\mathrm{Gyr}\) from \(\tau_{\mathrm{nat}}f_{\mathrm{geom}}\) with \(f_{\mathrm{geom}}=0.01\)

---

## Results

### Time sequence at \(\tau_0=0.8\,\mathrm{Gyr}\)

| \(t\) after pericenter | Memory | Gal–gas sep | Residual–gas offset |
|------------------------|--------|-------------|---------------------|
| 0.1 Gyr | 0.88 | 409 kpc | **361 kpc** |
| 0.2 Gyr | 0.78 | 818 kpc | **637 kpc** |
| 0.5 Gyr | 0.54 | 2045 kpc | **1095 kpc** |
| 1.0 Gyr | 0.29 | 4091 kpc | 1172 kpc |

Observed Bullet-scale galaxy–gas offsets are typically **\(O(100\text{--}300)\,\mathrm{kpc}\)** (geometry and projection dependent).

### \(\tau_0\) scan at fixed \(t=0.3\,\mathrm{Gyr}\)

| \(\tau_0\) | Residual–gas offset |
|-----------|---------------------|
| 0.05 Gyr | 3 kpc (too little memory) |
| 0.10 Gyr | 61 kpc |
| 0.30 Gyr | 451 kpc |
| **0.80 Gyr** | **843 kpc** |
| 1.50 Gyr | 1005 kpc |

### Cassini gate check

At Solar System \(x\sim 5\times 10^7\), \(p=2\):

\[
\tau_{\mathrm{SS}}\sim 10\,\mathrm{s}
\]

— instantaneous for Cassini; lock protected.

---

## Interpretation

| Question | Answer |
|----------|--------|
| Can \(\tau_0\sim 0.8\,\mathrm{Gyr}\) produce **100+ kpc** residual–gas offsets? | **Yes, order-of-magnitude** |
| Does that prove Bullet lensing morphology? | **No** |
| Is Cassini still safe? | **Yes** under the gate |
| What is still required? | Projected \(\kappa\) from residual-weighted baryons + realistic merger orbits |

**Status:** the derived timescale passes the **minimal lag-distance test**. It does **not** close the Bullet gate; it keeps the memory mechanism empirically alive.

---

## Bottom line

With \(\tau_0\approx 0.8\,\mathrm{Gyr}\), residual memory can displace peaks by hundreds of kpc on Bullet-relevant timescales while Solar System relaxation remains negligible. Next real step: synthetic residual \(\kappa\) maps for a Bullet-like baryon geometry, not more order-of-magnitude lag algebra.
