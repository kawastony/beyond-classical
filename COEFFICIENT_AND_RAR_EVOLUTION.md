# Exact Coefficient for \(a_\Psi\) and RAR Redshift Evolution

Date: 2026-12-26

---

## Part I — Coefficient derivation

### 1. Matching conditions that fix the factor

Three requirements must hold simultaneously:

**(M1) Homogeneous bookkeeping**

\[
\rho_{\mathrm{eff}} = \rho_b(1+\mathcal{R})
\quad\Leftrightarrow\quad
\beta(\mathcal{R}) = \mathcal{R}
\]

in the linear R-field tracking regime.

**(M2) Newtonian recovery at high acceleration**

\[
g \to g_b \qquad (g_b \gg a_\Psi).
\]

**(M3) Deep geometric regime**

\[
g \to \sqrt{a_\Psi g_b} \qquad (g_b \ll a_\Psi),
\]

so that the only new scale is \(a_\Psi\).

The cosmic equal-phase clock supplies one acceleration built from \((c,H)\):

\[
a_H \equiv c H.
\]

Write

\[
a_\Psi = \frac{a_H}{\mathcal{N}(\mathcal{R})} = \frac{c H}{\mathcal{N}(\mathcal{R})}.
\]

The function \(\mathcal{N}\) is what must be derived.

### 2. Junction argument (deep \(\leftrightarrow\) cosmic)

In the deep regime the effective gravitational strength is enhanced. At the **transition** \(g_b \sim a_\Psi\) one has \(g \sim a_\Psi\).

Cosmologically, the only background acceleration available from the clock is \(a_H\). The residual sector carries a fraction of the effective source:

\[
\frac{\rho_{\mathrm{res}}}{\rho_{\mathrm{eff}}} = \frac{\mathcal{R}}{1+\mathcal{R}},
\qquad
\frac{\rho_b}{\rho_{\mathrm{eff}}} = \frac{1}{1+\mathcal{R}}.
\]

Two natural normalizations:

| Choice | \(\mathcal{N}\) | \(a_\Psi\) | Ratio to \(a_0\) at \(z=0\)* |
|--------|----------------|-----------|------------------------------|
| Residual-only scale | \(\mathcal{R}\) | \(cH/\mathcal{R}\) | **1.06** |
| Total-effective scale | \(1+\mathcal{R}\) | \(cH/(1+\mathcal{R})\) | **0.89** |
| Baryon-weighted | \(\sqrt{\mathcal{R}}\) | \(cH/\sqrt{\mathcal{R}}\) | 2.45 |

\(*\,H_0=70\), \(a_0=1.2\times 10^{-10}\,\mathrm{m\,s^{-2}}\), \(\mathcal{R}=5.36\).

**Preferred coefficient from residual ontology:**

The R-field is the geometric face of **residual** stress, not of total effective density. The scale that gates residual response should therefore be set by the residual fraction of the cosmic acceleration:

\[
\boxed{\mathcal{N}(\mathcal{R}) = \mathcal{R}
\quad\Rightarrow\quad
a_\Psi = \frac{c H}{\mathcal{R}}.}
\]

Alternative \(\mathcal{N}=1+\mathcal{R}\) is the choice if the field tracks total effective density; it under-shoots \(a_0\) by \(\sim 11\%\) at the same \(H_0\).

### 3. Action-level sketch for \(\mathcal{N}=\mathcal{R}\)

In the nonminimal term of \(\mathcal{L}_\Psi\),

\[
\mathcal{L}_{\mathrm{int}} = -\frac{\beta(\mathcal{R})}{16\pi G}\Psi\, T^{\mathrm{(m)}},
\qquad \beta=\mathcal{R}.
\]

In the AQUAL kinetic sector the scale inside \(F\bigl((\partial\Phi)^2/a_\Psi^2\bigr)\) must be chosen so that the deep-limit identity

\[
g^2 = a_\Psi g_b
\]

matches onto a background where the only clock acceleration is \(a_H\) and the coupling strength is \(\beta=\mathcal{R}\). Dimensional matching with one power of the coupling gives

\[
a_\Psi \sim \frac{a_H}{\beta} = \frac{c H}{\mathcal{R}}.
\]

That is the **exact-coefficient claim** in this framework: not an arbitrary O(1), but the inverse of the same \(\beta(\mathcal{R})\) already fixed by homogeneous bookkeeping.

**Status:** This is a matching principle + dimensional identification, not a theorem from varying a fully specified nonlinear kinetic term. It becomes “exact” once the AQUAL-scale is defined to absorb \(\beta\) that way in the action.

### 4. O(1) variants (for honesty)

Angular/time averages can insert \(2\pi\), \(1/2\), etc. Example: \(a_\Psi = c H/(2\pi \mathcal{R})\) gives ratio \(\sim 0.17\) — too small. The pure \(1/\mathcal{R}\) factor without extra geometric averages is the one that hits \(a_0\). Any extra factor must be justified by the cone measure, not tuned.

---

## Part II — Redshift evolution of the RAR scale

### 1. Competing hypotheses

| Hypothesis | \(a_\Psi(z)\) |
|------------|--------------|
| **H1 (R-field clock)** | \(a_\Psi(z) = c H(z)/\mathcal{R}\) |
| **H2 (standard MOND)** | \(a_\Psi = a_0\) fixed |
| **H3 (preferred epoch)** | \(a_\Psi = c H(z_\star)/\mathcal{R}\) frozen at formation redshift \(z_\star\) |

### 2. Numerical evolution under H1 (flat \(\Lambda\)CDM, \(\Omega_m=0.3\))

| \(z\) | \(H/H_0\) | \(a_\Psi\) (m/s\(^2\)) | \(a_\Psi/a_0\) |
|------|-----------|------------------------|----------------|
| 0.0 | 1.00 | \(1.27\times 10^{-10}\) | 1.06 |
| 0.5 | 1.31 | \(1.66\times 10^{-10}\) | 1.38 |
| 1.0 | 1.76 | \(2.23\times 10^{-10}\) | 1.86 |
| 1.5 | 2.32 | \(2.95\times 10^{-10}\) | 2.45 |
| 2.0 | 2.97 | \(3.76\times 10^{-10}\) | 3.14 |
| 3.0 | 4.46 | \(5.66\times 10^{-10}\) | 4.72 |

**Observable:** high-\(z\) disk galaxies would require a **larger** RAR acceleration scale if H1 is true — i.e. the transition to deep regime moves to higher accelerations as \(z\) grows.

### 3. What existing observations say (qualitative)

- Local Universe (\(z\approx 0\)): RAR with \(a_0 \sim 1.2\times 10^{-10}\) is tight (SPARC).
- Intermediate/high \(z\): resolved rotation curves are still sparse; some studies claim consistency with a **constant** \(a_0\), others allow mild evolution within large errors.
- No published detection of a factor-of-two rise in the RAR scale by \(z\sim 1\) exists as a consensus result. That is **tension with pure H1** if future data keep \(a_0\) fixed.

### 4. Discriminating protocol

1. Stack or fit RAR for galaxy samples in bins \(z\in[0,0.5],\,[0.5,1],\,[1,2]\).  
2. Allow free \(a_\Psi(z)\) per bin (or parametric \(a_\Psi \propto H(z)^p\)).  
3. Compare:
   - H1: \(p=1\), normalization \(c/\mathcal{R}\);
   - H2: \(p=0\);
   - H3: constant fixed by mean formation epoch.
4. Systematics: selection (only massive disks at high \(z\)), beam smearing, baryonic \(M/L\) evolution — must be controlled or the test is inconclusive.

### 5. Escape hatch if H1 fails

If RAR scale is constant with \(z\), adopt **H3**: the equal-phase clock that sets \(a_\Psi\) is fixed at a preferred cosmic epoch (e.g. matter-radiation equality, or a Law-2 freeze-out), so

\[
a_\Psi = \frac{c H(z_\star)}{\mathcal{R}} = \mathrm{const}.
\]

Then local match still works if \(H(z_\star)\approx \mathcal{R} a_0/c\), and redshift evolution of the RAR vanishes by construction.

---

## Part III — Summary

| Item | Result |
|------|--------|
| Coefficient | \(\mathcal{N}=\mathcal{R}\) from residual-sector matching to \(\beta(\mathcal{R})=\mathcal{R}\) |
| Formula | \(a_\Psi = c H/\mathcal{R}\) |
| \(z=0\) match | \(\sim 6\%\) from empirical \(a_0\) at \(H_0=70\) |
| Evolution (H1) | \(a_\Psi\) rises by \(\sim 1.9\times\) at \(z=1\), \(\sim 4.7\times\) at \(z=3\) |
| Empirical status of H1 | Not supported by a consensus high-\(z\) RAR detection of that rise; test is open |
| Fallback | H3: freeze clock at preferred epoch \(\Rightarrow\) constant \(a_\Psi\) |

**Bottom line:** The exact coefficient \(1/\mathcal{R}\) follows from identifying the R-field scale with the residual coupling already fixed by homogeneous bookkeeping. Redshift evolution under a live Hubble clock is a sharp, currently unconstrained (or mildly disfavored) prediction; a frozen-clock variant preserves the local success without evolution.
