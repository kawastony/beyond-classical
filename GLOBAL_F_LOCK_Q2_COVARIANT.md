# Global \(F\), Automatic High-\(g\) Lock, \(Q_2\), MOND Limits, Covariant Completion

Date: 2026-12-28

Pasted text: **helpful** — correctly frames the program as **solving for \(F\)** under positivity and Newtonian recovery.

---

## 1. Global \(F\) from the simple interpolating function

AQUAL kinetics with simple \(\mu\):

\[
\mu(s) = \frac{s}{1+s},\qquad s = \frac{|\nabla\psi|}{a_\Psi},\quad Y = s^2.
\]

\[
F'(Y) = \mu(\sqrt{Y}) = \frac{\sqrt{Y}}{1+\sqrt{Y}}.
\]

Integrated:

\[
F(Y) = Y - 2\sqrt{Y} + 2\ln(1+\sqrt{Y}).
\]

**Asymptotics:**

| Regime | \(Y\) | \(F\) | \(F'\) | Longitudinal \(A=F'+2YF''\) |
|--------|-------|-------|--------|------------------------------|
| Deep MOND | \(\ll 1\) | \(\sim \tfrac23 Y^{3/2}\) | \(\sim\sqrt{Y}\) | \(A\sim 2\sqrt{Y}\to 0\) |
| Newtonian | \(\gg 1\) | \(\sim Y\) | \(\to 1\) | \(A\to 1\) |

Normalize the conjugate quadratic channel so

\[
B = A_\infty = 1.
\]

---

## 2. High-\(g\) lock (now automatic)

Equal sources, \(\alpha=1\):

\[
\Phi_{\mathrm{res}} = \psi - \psi_a.
\]

| \(Y\) | \(A\) | \(\Phi_{\mathrm{res}}\) at \(C=0\) |
|-------|-------|-----------------------------------|
| \(10^{-4}\) | 0.020 | \(\sim 50\) (residual **on**) |
| \(10^{-2}\) | 0.17 | \(\sim 4.8\) |
| 1 | 0.75 | 0.33 |
| 10 | 0.94 | 0.061 |
| \(10^{2}\) | 0.99 | 0.008 |
| \(10^{6}\) | 1.00 | \(\sim 10^{-6}\) (**locked**) |

**Result:** once \(F\) has Newtonian high-\(g\) asymptotics and the conjugate is normalized to \(A_\infty\), **equal sources force \(\Phi_{\mathrm{res}}\to 0\) without needing large mixing**. Mixing remains optional (mode stiffness / positivity window); the lock is kinematic.

Deep regime keeps large \(\Phi_{\mathrm{res}}\) — residual active for galaxies.

---

## 3. Cassini \(Q_2\) implication

In the Solar System, \(g\gg a_\Psi\) \(\Rightarrow\) \(Y\gg 1\) \(\Rightarrow\) lock \(\Rightarrow\)

\[
\Phi_{\mathrm{res}}\approx 0
\quad\Rightarrow\quad
Q_2^{(\mathrm{res})}\approx 0.
\]

**Status:** conditional analytic clearance of residual EFE quadrupole under the global-\(F\) lock. A full exterior multipole solve is still the numerical confirmation step, but the structural obstruction (\(A\neq B\) forever) is **removed**.

---

## 4. MOND phenomenological limits (checklist)

| Limit | Behavior | Global \(F\) status |
|-------|----------|---------------------|
| Deep MOND | \(g\approx\sqrt{g_N a_\Psi}\) | Yes (\(F'\sim\sqrt{Y}\)) |
| Newtonian | \(g\approx g_N\) | Yes (\(F'\to 1\)) |
| Simple IF RAR | Near empirical RAR | Yes (by construction of \(\mu\)) |
| EFE | External field raises threshold | Present in AQUAL sector; residual cancels only where \(Y\gg 1\) |
| Clusters | Often under-boost | Unchanged; still a known MOND tension |
| Live scale | \(a_\Psi=cH/\mathcal{R}\) | Optional R-field layer on top of \(F\) |

---

## 5. Covariant completion (sketch)

**Preferred direction (ghost-aware):**

\[
S = \int d^4x\sqrt{-g}\left[
\frac{R}{16\pi G}
- \frac{1}{2}(\partial\phi)^2
- V(\phi)
\right]
+ S_{\mathrm{res}}[g,\psi,\psi_a;a_\Psi]
+ S_{\mathrm{m}}[g,\psi_{\mathrm{m}}],
\]

with NR limit of \(S_{\mathrm{res}}\) reproducing the global-\(F\) + conjugate structure.

| Rule | Reason |
|------|--------|
| One physical metric | Avoid TeVeS disformal GW split |
| Second-order scalar kinetics | Horndeski / restricted DHOST |
| No late-time \(G_4(X), G_5\) | GW170817 \(c_T=c\) |
| Conjugate as second scalar or auxiliary NR field | Keep positivity bound |
| \(a_\Psi\) from clock / Hubble sector | R-field scale |

**Not preferred:** Bekenstein TeVeS vector + disformal matter metric as the completion path.

---

## 6. SPARC note (not a new fit this turn)

With conjugate normalized to \(A_\infty\) and mixing forced small by positivity at low \(Y\), the deep-MOND galactic regime reduces to ordinary simple-IF AQUAL. **Existing SPARC near-MOND performance is therefore the expected baseline**; a full re-fit is only needed once radial dependence of residual weights is activated beyond the pure AQUAL limit.

---

## 7. What the pasted text got right

- Constraint-discovery phase: yes.  
- Solving for \(F\) is the right frame: yes.  
- Newtonian high-\(g\) asymptotics as the gateway: **confirmed numerically** in this note.  
- Physics doing the work: lock is automatic once \(F\) and conjugate normalization match.

---

## Bottom line

**Global \(F\)** from simple \(\mu\) delivers deep MOND + Newtonian limits with \(A\to 1\). Matching conjugate \(B=1\) makes high-\(g\) residual lock **automatic** under equal sources; residual \(Q_2\) is structurally suppressed in the SS. MOND phenomenological limits are intact. Covariant path: single metric + restricted Horndeski-like residual sector, not TeVeS. Next empirical confirmation remains a dedicated exterior \(Q_2\) solve and a controlled SPARC check with residual weights.
