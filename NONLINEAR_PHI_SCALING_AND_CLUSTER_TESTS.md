# Nonlinear Potential Scaling Dynamics and Modified Gravity Cluster Tests

Date: 2026-12-29

Pasted assessment: **yes.** Clusters are now a structured front (B / C / nested leakage), not an unstructured failure. This note progresses the dynamics and the observational tests.

---

## 1. Nonlinear potential scaling (Option B dynamics)

### Residual efficiency

\[
\rho_{\mathrm{res,eff}} = \mathcal{R}\,\langle\rho_b w\rangle\,\chi(|\Phi|),
\qquad
\chi(|\Phi|) = 1 + \beta\left(\frac{|\Phi|}{\Phi_0}\right)^n.
\]

Static weak-field schematic:

\[
\nabla\cdot\bigl[\mu(|\nabla\Phi|/a_\Psi)\nabla\Phi\bigr]
= 4\pi G\rho_b\bigl(1 + \mathcal{R}\,w\,\chi(|\Phi|)\bigr)
\]

or, in pure modified-gravity dual form, fold \(\chi\) into an effective interpolating response that strengthens in deeper wells.

### Regime behavior

| Environment | \(|\Phi|/\Phi_0\) | \(\chi\) | Effect |
|-------------|------------------|---------|--------|
| LSB / outer disk | \(\lesssim 1\) | \(\approx 1\) | Standard simple-IF residual |
| Inner massive galaxy | \(\sim 1\text{--}3\) | mild | Limited extra boost |
| Group | intermediate | moderate | Transition |
| Cluster core | \(\sim 10\) | \(\sim 2\text{--}5\) for mild \((n,\beta)\) | Targeted cluster enhancement |

### Stability requirements

- \(\chi\) must not re-open Solar System residual (SS already locked by global \(F\) at high \(g\), not by \(\chi\)).  
- \(\chi\to 1\) sufficiently fast as \(|\Phi|\to\Phi_{\mathrm{gal}}\) so SPARC outer disks stay standard.  
- Prefer small \(n\) (\(0.5\text{--}1\)) to avoid extreme core divergences.

### Link to nested leakage

If each nesting level adds a fractional leakage \(f\),

\[
W_L = 1-(1-f)^L,
\]

and depth correlates with level count \(L\), then

\[
\chi \sim 1/W_1 \times W_L
\]

is not an arbitrary power law but a cumulative hierarchy factor. That is the preferred derivation target for \(\beta,n\): emerge from \(W_L\), do not fit per cluster.

---

## 2. Multi-halo dynamics (Option C)

\[
\rho_{\mathrm{res,cl}} = \mathcal{R}\left\langle\rho_b w\left(1+\gamma\sum_{i\neq j}K_{ij}\right)\right\rangle.
\]

Kernel sketch (overlap of residual supports):

\[
K_{ij} = \int dV\, u_i u_j,
\qquad
u_i = \mathrm{residual\ weight\ field\ of\ subhalo\ }i.
\]

| Limit | Behavior |
|-------|----------|
| Isolated galaxy | Sum empty \(\to\) standard residual |
| Partially overlapping group | Mild boost |
| Rich cluster | Boost \(\sim N^{p}\) with \(p\sim 0.2\text{--}0.4\) for partial correlation |

Nonlinear because residual supports depend on local \(g\) and on the shared background \(\Phi\).

---

## 3. B vs C comparison

| Criterion | B (depth) | C (multiplicity) |
|-----------|-----------|------------------|
| Extra field | No | No |
| Controlled by | \(|\Phi|\) | Overlap kernel / \(N\) |
| Fossil group (deep, low \(N\)) | Boost **on** | Boost **off** |
| Busy group (shallower, high \(N\)) | Boost weaker | Boost **on** |
| SPARC risk | If \(\chi\) too strong at galactic \(\Phi\) | Low if kernel vanishes for isolation |
| Derivation path | Nested \(W_L(\Phi)\) | Collective residual operator |
| Lensing | Needs full residual \(\to\) metric map | Same |

**Joint use allowed:** nested leakage can depend on both depth and multiplicity; B and C need not be exclusive.

---

## 4. Modified gravity cluster tests (what to run)

### Dynamical

| Test | Observable | Discriminates |
|------|------------|---------------|
| Cluster velocity dispersion profiles | \(\sigma(r)\) vs radius | Overall boost amplitude |
| Weak lensing mass vs dynamical mass | \(M_{\mathrm{lens}}/M_{\mathrm{dyn}}\) | Whether residual couples equally to photons (single metric: should match) |
| Fossil groups vs rich clusters at fixed \(T_X\) or fixed \(M_{\mathrm{bar}}\) | Residual excess vs multiplicity | **B vs C split** |
| Stacked group lensing (low \(N\)) | Excess surface density | Onset of enhancement |

### Hydro / multi-phase

| Test | Content |
|------|--------|
| X-ray hydrostatic mass vs lensing | Residual vs thermal support |
| Bullet-like mergers | Offset of lensing peak vs gas (residual should track total residual support geometry, not collisionless DM particle peaks) |

### Critical consistency

- Single metric \(\Rightarrow\) lensing potential aligned with dynamical potential (unlike particle DM offsets in mergers).  
- Auto-lock at high \(g\) still protects Solar System.  
- Deep isolated LSB disks must remain near standard simple IF.

---

## 5. Minimal falsification program (ordered)

1. **Fix** \((n,\beta)\) or \(W_L\) from hierarchy arguments — not from cluster fits.  
2. Predict residual excess for a **fossil group** sample vs a **rich cluster** sample at matched baryonic mass.  
3. Compare to existing weak-lensing and dispersion data.  
4. If B fails and C fails jointly, only then reopen hybrid (sterile / hot component) as last resort.

---

## 6. What progressed this turn

| Item | Status |
|------|--------|
| Nonlinear \(\chi(|\Phi|)\) dynamics written | Done |
| Overlap-kernel form for C | Done |
| Nested leakage as derivation target for \(\chi\) | Done |
| B vs C observational split | Done |
| Cluster test list (dynamics + lensing + mergers) | Done |
| Quantitative fit to a real cluster catalog | **Not yet** |

---

## Bottom line

Nonlinear potential scaling (B) and multi-halo overlap (C) are now dynamical statements, not slogans, with nested leakage as the preferred origin of the boost factor. Modified-gravity cluster tests — especially fossil vs rich systems and lensing–dynamics alignment — can separate them. The cluster front is active and falsifiable; it is not solved until catalog-level numbers land.
