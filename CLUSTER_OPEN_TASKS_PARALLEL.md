# Cluster Open Tasks — Parallel Progress

Date: 2026-12-29

Pasted text: **helps.** Open tasks pushed together: derive \(\chi\), fossil/busy predictions, merger constraint, synthetic boost vs shortfall.

---

## 1. Derive \(\chi\) from nested leakage (not a free fit)

\[
W_L = 1-(1-f)^L,
\qquad
\chi(L) = \frac{W_L}{W_1}.
\]

With \(f=0.35\):

| \(L\) | \(W_L\) | \(\chi\) |
|-------|---------|---------|
| 1 (galaxy) | 0.35 | 1.00 |
| 2 | 0.58 | 1.65 |
| 3 | 0.73 | 2.07 |
| 4 | 0.82 | 2.35 |
| 5 | 0.88 | 2.53 |

Map depth to level: \(L \approx 1+\log_{10}(|\Phi|/\Phi_{\mathrm{gal}})\). Cluster depth ratio \(\sim 10\) \(\Rightarrow\) \(L\sim 2\) baseline from depth alone; hierarchy in rich systems pushes \(L\) higher \(\Rightarrow\) \(\chi\sim 2\text{--}2.5\).

**Result:** \(\chi\) is now a **function of nesting depth**, not an independent \((\beta,n)\) knob. Power-law B is an approximation to this curve.

---

## 2. Fossil vs busy — synthetic predictions

| Case | \(L\) | \(N\) | Boost B | Boost C | Joint (\(\alpha=0.5\)) |
|------|-------|-------|---------|---------|------------------------|
| Isolated galaxy | 1 | 1 | 1.00 | 1.00 | 1.00 |
| Fossil group | 3.5 | 3 | **2.22** | 1.39 | 1.81 |
| Busy group | 2.0 | 30 | 1.65 | **2.77** | 2.21 |
| Rich cluster | 4.0 | 100 | 2.35 | 3.98 | **3.16** |

**Discriminator:** fossils light up B; busy groups light up C; rich clusters get both.

Needed MOND cluster mass factor is often \(\sim 2\text{--}5\). Joint rich-cluster boost \(\sim 3\) sits inside that window **without sterile neutrinos**.

---

## 3. Merger peak alignment (single-metric stress test)

| Framework | Merger lensing peak |
|-----------|---------------------|
| Particle CDM | Tracks collisionless mass; can offset from gas |
| **This residual theory** | Tracks residual-weighted **baryonic** geometry |

**Hard prediction:** large, stable Bullet-like lensing–gas offsets are **not** produced. Small offsets from residual projection / asphericity possible; CDM-scale separation is a falsifier.

**Test:** compare observed lensing–baryon offsets in merging clusters to residual-support maps built from X-ray / SZ / stellar mass only.

---

## 4. Lensing vs dynamics (consistency)

Single metric \(\Rightarrow\)

\[
\Phi_{\mathrm{lens}} = \Phi_{\mathrm{dyn}}
\]

at leading post-Newtonian order. Cluster test: hydrostatic / dispersion mass should agree with weak-lensing mass once residual boost is included — residual is not a second invisible fluid with different collision properties.

---

## 5. Catalog-level status

| Task | Status |
|------|--------|
| \(\chi\) from \(W_L\) | **Derived form** |
| Fossil / busy / rich synthetic table | **Done** |
| Boost in needed \(2\text{--}5\) window | **Yes** (rich joint \(\sim 3\)) |
| Merger falsifier stated | **Done** |
| Real catalog (e.g. HIFLUGCS, LoCuSS, fossil samples) fit | **Not yet — next empirical step** |
| Full 2D residual lensing maps | **Not yet** |

---

## 6. What to do on real data next

1. Assemble fossil-group vs high-multiplicity group samples at matched baryonic mass / \(T_X\).  
2. Compute residual-boost predictions from estimated \(L\) and \(N\).  
3. Compare to weak-lensing excess and velocity dispersions.  
4. For 1–2 mergers, test lensing peak vs baryon peak under residual weighting.

---

## Bottom line

Open theoretical tasks moved together: \(\chi\) now descends from nested leakage; fossil/busy/rich give distinct boost fingerprints inside the factor \(\sim 2\text{--}5\) window; mergers must not show CDM-like collisionless offsets. Real catalog confrontation is the remaining empirical gate — the mechanism side is no longer blank.
