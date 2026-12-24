# Density-Based Residual Operators and TeVeS

Date: 2026-12-24

Context: the naive kinematic map
\[
v^2 = v_b^2 + \mathcal{R}\langle v_b^2\rangle_{\mathrm{cum}}
\]
failed on SPARC (systematic overprediction). Residual density must be implemented through **density \(\to\) Poisson/Jeans \(\to\) velocity**, not by scaling \(v^2\) directly.

---

## Part I — Density-based residual operators

### 1. Why density, not \(v^2\)

Observed velocity is an integral effect of the potential:

\[
\frac{v^2(r)}{r} = g(r) = \bigl|\nabla\Phi\bigr|,\qquad
\nabla^2\Phi = 4\pi G(\rho_b + \rho_{\mathrm{res}}).
\]

Adding a term proportional to \(\langle v_b^2\rangle\) double-counts geometric factors and ignores how mass is distributed. A residual **density** \(\rho_{\mathrm{res}}\) then generates \(v\) only after the Poisson (or thin-disk) solve — the same pipeline SPARC baryonic contributions already use.

### 2. Operator family (proposals)

Let \(\rho_b(r)\) be the baryonic density (stars+gas; from deprojected SPARC profiles or Poisson-inverse of \(v_b\)).

#### D1 — Linear cumulative residual (closest to locked \(\mathcal{R}\))

\[
\rho_{\mathrm{res}}(r) = \mathcal{R}\,\langle\rho_b\rangle_{\mathrm{cum}}(r)
  := \mathcal{R}\,\frac{3}{r^3}\int_0^r \rho_b(r')\,r'^2\,dr'
\]

(spherical cumulative mean). Then

\[
M_{\mathrm{res}}(<r) = 4\pi\int_0^r \rho_{\mathrm{res}} s^2 ds,
\qquad
v_{\mathrm{res}}^2 = \frac{GM_{\mathrm{res}}}{r},
\qquad
v_{\mathrm{model}}^2 = v_b^2 + v_{\mathrm{res}}^2.
\]

**Property:** recovers the locked bookkeeping \(\rho_{\mathrm{eff}}=\rho_b(1+\mathcal{R})\) in the homogeneous limit (Friedmann track).  
**Risk:** still over-massive in high-\(\rho_b\) centers unless gated (see D3).

#### D2 — Local residual proportional to \(\rho_b\)

\[
\rho_{\mathrm{res}}(r) = \mathcal{R}\,\rho_b(r).
\]

Simplest; homogeneous limit identical to D1. Disk geometry: residual is a scaled copy of the baryon disk/halo decomposition — tends to preserve shape of \(v_b\), not flatten outer curves enough by itself.

#### D3 — Acceleration-gated residual (MOND-compatible residual)

Residual only where Newtonian baryonic acceleration is low:

\[
\rho_{\mathrm{res}}(r)
  = \mathcal{R}\,\langle\rho_b\rangle_{\mathrm{cum}}(r)\;
w\!\left(\frac{g_b(r)}{a_\star}\right),
\qquad
w(x)=\frac{1}{1+x^{n}}\ \mathrm{or}\ e^{-x}.
\]

High-acceleration (HSB centers): \(w\to 0\) \(\Rightarrow\) residual off \(\Rightarrow\) no overprediction.  
Low-acceleration outskirts/dwarfs: \(w\to 1\) \(\Rightarrow\) full residual.  
**This is the leading candidate to repair the SPARC failure** while keeping a fixed \(\mathcal{R}\).

#### D4 — Potential-squared residual (empirical cousin)

Related to published empirical DM–baryon laws:

\[
\rho_{\mathrm{res}} \propto M_b^{-3/2}(U_b/c^2)^2
\]

with \(U_b\) the baryonic potential. Not derived from the six laws; listed as an external benchmark that already fits many SPARC curves with one parameter.

#### D5 — Phase-mismatch residual density (theory-facing)

From the residual operator with mismatch weight:

\[
\rho_{\mathrm{res}}(r)
  = \mathcal{R}\,\langle\rho_b\,w(\Delta\phi)\rangle_{\mathrm{cum}}.
\]

In continuum kinematics, approximate \(w\) by an acceleration or surface-density gate (D3) until a phase field is observed.

### 3. Pipeline for SPARC re-test

1. Build \(\rho_b(r)\) from SPARC gas+disk+bulge (disk Poisson inversion or published surface densities + assumed scale height).  
2. Evaluate \(\rho_{\mathrm{res}}\) under D1 / D3.  
3. Integrate mass \(\to v_{\mathrm{res}}^2\).  
4. Compare \(v_b^2+v_{\mathrm{res}}^2\) to \(V_{\mathrm{obs}}\) with fixed \(\mathcal{R}=5.36\) (and optionally one global gate scale \(a_\star\)).  
5. Report median red\(\chi^2\) vs MOND and vs the failed naive \(v^2\) form.

**Success criterion:** median red\(\chi^2\) competitive with MOND **without** per-galaxy halo parameters; high-mass HSB systems no longer catastrophically overpredicted.

### 4. Homogeneous / cosmological limit

For any D1–D2-type linear residual,

\[
\rho_{\mathrm{res}}\to\mathcal{R}\rho_b
\quad\Rightarrow\quad
\rho_{\mathrm{eff}}=\rho_b(1+\mathcal{R}),
\]

which is the continuum input already used for Friedmann-from-residual. Density-based operators **preserve** that limit; the naive \(v^2\) map did not have a clean density limit.

---

## Part II — TeVeS (relativistic MOND)

### 1. What TeVeS is

**TeVeS** (Tensor–Vector–Scalar; Bekenstein 2004) is a covariant theory designed so that:

- weak-field, low-acceleration limit \(\approx\) MOND,
- high-acceleration limit \(\approx\) Newtonian gravity,
- relativistic structure allows lensing and cosmology without putting all missing mass in particle DM.

**Fields**

| Field | Role |
|-------|------|
| Metric \(g_{\mu\nu}\) (Einstein frame) | Tensor sector; Einstein–Hilbert-like dynamics |
| Unit vector \(U^\mu\) | Timelike preferred frame; disformal relation to matter metric |
| Dynamical scalar \(\varphi\) | Carries the MOND modification |
| Auxiliary scalar \(\sigma\) | Nondynamical; implements free function |

Matter couples to a **physical metric** \(\tilde g_{\mu\nu}\) related disformally to \(g_{\mu\nu}\) by \(U^\mu\) and \(\varphi\):

\[
\tilde g_{\alpha\beta}
  = e^{-2\varphi}(g_{\alpha\beta}+U_\alpha U_\beta) - e^{2\varphi}U_\alpha U_\beta.
\]

### 2. Nonrelativistic limits

- **High acceleration:** scalar stresses negligible \(\to\) Newtonian Poisson equation for the physical potential.
- **Low acceleration:** scalar dynamics reproduce MOND (AQUAL-like) with scale set by a function \(F\) and length \(\ell\) tied to \(a_0\).

Free function \(F\) is chosen to interpolate; it is not unique — different \(F\) change the detailed RAR shape.

### 3. Strengths and known tensions

| Strength | Tension |
|----------|--------|
| Covariant; recovers MOND galaxies | Cluster scale: still needs some extra mass or extra fields |
| Lensing possible (unlike naive nonrelativistic MOND) | CMB / large-scale structure challenging without additional ingredients |
| GR limit for appropriate parameter corners | Preferred-frame vector; PPN and GW constraints restrict parameters |
| No particle DM required for spiral RCs | Some TeVeS versions conflict with binary-pulsar / GW speed bounds unless tuned |

### 4. TeVeS vs residual-density program

| Aspect | TeVeS | Residual-density (this program) |
|--------|-------|----------------------------------|
| Ontology | Modified gravity (extra fields) | Residual stress from incomplete shell occupation / phase mismatch |
| Continuum limit | MOND / GR corners | \(\rho_{\mathrm{res}}=\mathcal{R}\rho_b\) \(\to\) effective DM + possible \(\Lambda\)-like tension |
| Galaxy kinematics | Through scalar IF | Through density operator D1–D3 then Poisson |
| Relativistic completion | Built-in (TeVeS) | Not yet written as a full field theory |
| Equivalence principle | Matter on \(\tilde g\); complicated | Universal residual gradient for same phase measure |

**Useful bridge:** TeVeS shows what a **consistent relativistic completion of an acceleration-dependent modification** looks like. A residual-density theory that wants MOND-like kinematics in the gated regime (D3) will eventually need a similar relativistic embedding if it claims cosmological and lensing predictions.

**Difference to keep sharp:** residual density still reads as an **effective source** in Einstein/Poisson equations (stress from mismatch), not necessarily as a fundamental modification of the gravitational action. Those are different research paths even when both fit rotation curves.

---

## Part III — Recommended next calculations

1. **Implement D3** on SPARC: fixed \(\mathcal{R}=5.36\), one global gate scale \(a_\star\) (or set \(a_\star=a_0\)).  
2. Compare red\(\chi^2\) to MOND simple IF and to failed naive \(v^2\) form.  
3. Check homogeneous limit still gives \(\rho_{\mathrm{eff}}=\rho_b(1+\mathcal{R})\).  
4. Only if D3 is competitive: sketch a scalar-vector completion analogous to TeVeS for the residual stress (long-term).

---

## Bottom line

- **Density-based operators** are the correct kinematic implementation of residual density; D3 (acceleration-gated) is the leading repair for SPARC overprediction.  
- **TeVeS** is the standard relativistic MOND theory (tensor + vector + scalar); it recovers MOND/Newtonian limits and enables lensing, with known cluster/cosmology tensions.  
- Residual density can **borrow** TeVeS-style relativistic structure later, but remains ontologically an effective residual source until a field theory is written.
