# Nested Cone Leakage, PE-Depth Efficiency, Multi-Halo Anti-Cone (Cluster Options B & C)

Date: 2026-12-29

Pasted six-laws verdict: **yes, it helps.** Prefer **B / C**; reject E; hold A as last resort; reject D under universality.

---

## 1. Scale contrast

| System | \(g\) | \(g/a_\Psi\) | \(|\Phi|/c^2\) |
|--------|-------|-------------|---------------|
| Galaxy (\(10^{11}M_\odot\), 10 kpc) | \(1.4\times 10^{-10}\) | \(\sim 1.1\) | \(\sim 5\times 10^{-7}\) |
| Cluster (\(10^{14}M_\odot\), 1 Mpc) | \(1.4\times 10^{-11}\) | \(\sim 0.11\) | \(\sim 5\times 10^{-6}\) (\(\sim 10\times\) deeper) |

Both sit in residual-**on** territory; clusters are deeper and composite.

---

## 2. Option B — PE-depth efficiency

Unrealized PE converts to residual gravity with depth-dependent efficiency:

\[
\rho_{\mathrm{res,eff}} = \mathcal{R}\,\langle\rho_b\, w\rangle\,\chi(|\Phi|),
\qquad
\chi = 1 + \beta\left(\frac{|\Phi|}{\Phi_0}\right)^n.
\]

With \(\Phi_0\) fixed at galactic depth:

| \(n\) | \(\beta\) | \(\chi_{\mathrm{cluster}}\) |
|-------|----------|----------------------------|
| 0.5 | 0.5 | \(\sim 2.6\) |
| 0.5 | 1.0 | \(\sim 4.2\) |
| 1.0 | 0.5 | \(\sim 6\) |

Needed extra factor for many clusters is often **\(\sim 2\text{--}5\)** — reachable with mild \((n,\beta)\) without extreme exponents.

**Six-laws fit:** no new field; nonlinear response of existing residual to deeper PE.  
**Burden:** derive \(\chi\) from the action (nesting / leakage), do not fit freely per cluster.

---

## 3. Option C — Multi-halo anti-cone superposition

A cluster is \(N\sim 10^2\) overlapping galactic cones, not one scaled-up disk.

| Correlation | Boost of conjugate leakage |
|-------------|----------------------------|
| Incoherent | \(\sim\sqrt{N}\sim 10\) |
| Partial (\(N^{0.3}\)) | \(\sim 4\) |
| Coherent | \(\sim N\sim 100\) |

Needed boost \(\sim 2\text{--}5\) sits naturally in the **partially correlated** window.

**Operator sketch:**

\[
\rho_{\mathrm{res,cl}} = \mathcal{R}\left\langle\rho_b\, w\left(1+\gamma\sum_{i\neq j}K_{ij}\right)\right\rangle,
\]

with kernel \(K_{ij}\) measuring overlap of residual supports of subhalos \(i,j\). Isolated galaxy: sum vanishes \(\Rightarrow\) standard residual.

**Six-laws fit:** collective field, local synchronization, no new particle species.

---

## 4. Nested cone leakage mechanism

Each nesting level \(\ell\) (Law of nesting) carries a residual transmission / leakage fraction \(f_\ell\):

\[
W_L = 1 - \prod_{\ell=1}^{L}(1-f_\ell)
\quad\text{or}\quad
W_L = 1-(1-f)^L\ \text{(equal levels)}.
\]

| Levels \(L\) | \(f=0.4\) | Cumulative weight |
|--------------|-----------|-------------------|
| 1 (galaxy-like) | | 0.40 |
| 2 | | 0.64 |
| 3 | | 0.78 |
| 5 (rich cluster hierarchy) | | 0.92 |

**Reading:** deeper hierarchy \(\Rightarrow\) more cumulative unrealized-PE leakage \(\Rightarrow\) stronger effective residual gravity — without changing the single-level galactic law.

This is the concrete bridge between your “unrealized PE + anti-cone leakage = gravity” language and Options B/C:

- **B** = depth enters \(\chi(|\Phi|)\)
- **C** = multiplicity enters overlap kernels
- **Nested leakage** = both depth and multiplicity as level count \(L\)

---

## 5. Sterile neutrino cluster mass (Option A comparison only)

| Item | Content |
|------|--------|
| Role | keV-scale sterile / warm component can add cluster mass |
| Tension | Free-streaming vs small-scale structure; dwarf constraints |
| Six-laws status | **Last resort** — introduces a non-geometric species and breaks pure universality of the residual action |
| Use | Benchmark only: if B/C cannot reach factor \(\sim 2\text{--}5\), hybrid becomes the honest fallback |

---

## 6. Parallel next derivations

1. **B:** Obtain \(\chi(|\Phi|)\) from energy-transfer / leakage term \(\Gamma\) in deep wells (not a free β-fit).  
2. **C:** Define overlap kernel \(K_{ij}\) from residual support geometry; estimate boost for a realistic subhalo population.  
3. **Nested:** Tie \(L\) to measurable hierarchy (galaxy \to group \to cluster) and predict a continuous residual-efficiency curve.  
4. **Falsify:** Systems with deep \(\Phi\) but low multiplicity (fossil groups) vs high multiplicity at similar depth — B and C split.

---

## Bottom line

Under the six laws, cluster tension should be solved by **nonlinear residual response to depth (B)** and/or **collective anti-cone overlap (C)**, realized concretely as **nested cone leakage**. Mild parameters already produce the factor \(\sim 2\text{--}5\) often needed. Sterile neutrinos remain a last-resort hybrid benchmark, not the preferred geometric path. TeVeS disformal stays rejected.
