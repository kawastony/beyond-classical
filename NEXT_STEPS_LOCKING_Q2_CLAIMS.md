# Next Steps from Positivity Milestone: Locking, Q2, Claims

Date: 2026-12-28

The pasted assessment is **correct and decisive** for prioritization: positivity de-ad-hoc’d the gate; locking and Cassini remain the open gates.

---

## 1. High-\(g\) locking from the EL equations (honest result)

### Toy EL (static, schematic)

\[
\nabla\cdot(A\nabla\psi + C\nabla\psi_a) = 4\pi G\rho,
\]
\[
\nabla\cdot(B\nabla\psi_a + C\nabla\psi) = 4\pi G\rho
\quad(\alpha=1).
\]

Exact alignment \(\psi=\psi_a\) is a solution only if the two operators agree on that field, which requires

\[
A = B
\]

(when \(C\) is shared). Pure deep-MOND kinetics

\[
F=\tfrac23 Y^{3/2}\quad\Rightarrow\quad A=2\sqrt{Y}
\]

grows without bound while \(B\) stays \(O(1)\). Then \(A\neq B\) and **equal sources do not force** \(\psi-\psi_a\to 0\). Numerical scans confirm: \(\Phi_{\mathrm{res}}\) does not collapse under maximal healthy \(C\) when \(A\gg B\).

### Corrected asymptotic requirement

A global residual kinetic function must satisfy:

| Regime | Required kinetics |
|--------|-------------------|
| Deep MOND | \(F\sim Y^{3/2}\) (or AQUAL dual) |
| High \(g\) | \(F\to \tfrac12 Y\) (Newtonian / quadratic) so \(A\to B\) |

Then, with \(A\approx B\) and large healthy \(C\):

- sum mode \((1,1)\) is light and carries the source,
- difference mode \((1,-1)\) has stiffness \(\sim A+B-2C\) which can be driven small only near the ghost wall; more usefully, equal sources **do not excite** the difference mode when \(A=B\),

so

\[
\psi-\psi_a \to 0\quad\Rightarrow\quad \Phi_{\mathrm{res}}\to 0.
\]

**Locking is therefore conditional on Newtonian high-\(g\) asymptotics of \(F\), not on deep-MOND-only kinetics.** This is a design constraint on the toy, not a failure of positivity.

### Difference-mode stiffness

\[
e_{\mathrm{sum}} = A+B+2C,\qquad e_{\mathrm{diff}} = A+B-2C.
\]

Healthy region: \(e_{\mathrm{diff}}>0\) iff \(C < (A+B)/2\) (compatible with \(C^2<AB\) by AM-GM). With \(A=B\) and equal sources, difference amplitude vanishes regardless of \(C\).

---

## 2. Cassini \(Q_2\) under locking (estimate)

If the high-\(g\) lock is effective in the Solar System interior:

\[
\Phi_{\mathrm{res}}\approx 0
\quad\Rightarrow\quad
\text{residual EFE quadrupole}\approx 0
\quad\Rightarrow\quad
Q_2^{(\mathrm{res})}\approx 0.
\]

Any remaining \(Q_2\) would have to come from non-residual sectors (GR tidal moments, ordinary multipoles) already constrained by Cassini independently of MOND.

**Status:** this is an **if-lock-then-\(Q_2\approx 0\)** implication, not a computed multipole from a global exterior solution. Still required:

1. global \(F\) with correct deep + Newtonian limits,
2. \(\sigma\) (or emergent mixing) on in the Newtonian region,
3. exterior matching with Galactic \(g_{\mathrm{ext}}\),
4. numerical extraction of \(Q_2\).

Until (1–4), Cassini is **conditionally cleared**, not demonstrated.

---

## 3. Strict claims (paper-safe language)

### Can claim now

1. A two-channel residual toy model admits a kinetic-matrix positivity bound \(|\lambda\sigma|<\sqrt{AB}\).  
2. For deep-MOND kinetics, positivity **forces** mixing \(\sigma\to 0\) at small \(Y\).  
3. High-\(g\) mixing is **allowed** by the same bound when \(A\) is large.  
4. Exact residual cancellation at high \(g\) further requires Newtonian asymptotics of the primary kinetic function so that \(A\to B\).  
5. Under that lock, residual contributions to the Solar System EFE quadrupole are suppressed by construction of the matter coupling \(\Phi_N+\psi-\psi_a\).

### Cannot claim yet

1. That the gate is uniquely derived from a fundamental action.  
2. That Cassini \(Q_2\) has been computed and passed.  
3. That SPARC RAR is preserved after conjugate dynamics are included.  
4. That a covariant ghost-free completion exists.  
5. That anti-cone is established beyond a constrained toy mechanism.

### One-sentence status

> The anti-cone gate is a positivity-constrained, regime-selective residual mechanism that is theoretically defensible in a toy two-field model and conditionally Cassini-safe if high-\(g\) locking holds; it is not yet a completed or observationally verified theory.

---

## 4. Ranked next actions (from the pasted assessment)

| Rank | Action | Why |
|------|--------|-----|
| 1 | Adopt global \(F\) with deep \(Y^{3/2}\) + high-\(g\) quadratic limits | Needed for true lock |
| 2 | Prove / numerically show \(\psi\approx\psi_a\) in Newtonian region with Galactic EFE | Converts permission into locking |
| 3 | Extract \(Q_2\) from that solution | Cassini gate |
| 4 | Re-fit SPARC with conjugate on only where \(x\gtrsim 1\) | Protect RAR |
| 5 | Covariant completion in ghost-free class | Relativistic credibility |

Items 1–2 can be pursued together analytically; 3 is numerical once 1–2 exist.

---

## 5. Simultaneous progress this note records

- **Locking analysis:** equal-source lock requires \(A=B\); pure deep-MOND \(F\) is insufficient; Newtonian high-\(g\) asymptotics are mandatory.  
- **\(Q_2\):** conditionally zero under successful lock; not yet computed.  
- **Claims:** tightened to positivity + regime split + conditional Cassini.  
- **Pasted text:** used as the decision filter — yes, it helps, and these are the steps it implies.

---

## Bottom line

Positivity made the gate less ad hoc. Locking is **not automatic**: it needs high-\(g\) Newtonian asymptotics of \(F\) so \(A\approx B\), after which equal sources do not excite the residual difference mode. Cassini is then conditionally satisfied. Strict claims stop at “positivity-constrained toy mechanism, conditional SS safety.” Next hard steps: global \(F\), demonstrated lock, computed \(Q_2\).
