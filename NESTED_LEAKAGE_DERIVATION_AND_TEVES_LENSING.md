# Nested Leakage Derivation and TeVeS Lensing Predictions

Date: 2026-12-29

Pastes: **help.** They correctly stress the Bullet morphology gate and the locality vs memory issue for single-metric residual theories.

---

## 1. Nested leakage formula — derivation

### Physical setup

Each nesting level \(\ell = 1,\ldots,L\) is a residual shell / cone stage with:

- unrealized potential energy density available for leakage,
- a fractional leakage (dissipation into metric response) \(f_\ell \in (0,1)\),
- an anti-cone conjugate that books the unrealized PE.

Assume independent successive stages: PE that survives stage \(\ell\) without leaking is available to stage \(\ell+1\).

### Survival product

Fraction of PE that has **not** leaked after \(L\) levels:

\[
S_L = \prod_{\ell=1}^{L}(1-f_\ell).
\]

Cumulative leaked fraction (residual efficiency weight):

\[
\boxed{W_L = 1 - S_L = 1 - \prod_{\ell=1}^{L}(1-f_\ell).}
\]

Equal-level approximation \(f_\ell = f\):

\[
\boxed{W_L = 1 - (1-f)^L.}
\]

Enhancement relative to a single galactic level:

\[
\chi(L) = \frac{W_L}{W_1} = \frac{1-(1-f)^L}{f}.
\]

### Continuum limit

If levels are dense with leakage rate \(\lambda\) per unit depth parameter \(s\):

\[
W(s) = 1 - e^{-\lambda s},
\]

with \(s\) monotonic in hierarchy depth (e.g. \(s \propto \log(|\Phi|/\Phi_0)\) or multiplicity measure). This is the exponential-saturation form of PE-depth efficiency.

### Energy-transfer reading

From the residual transfer equation:

\[
\partial_t U_{\mathrm{res}} + \nabla\cdot\mathbf{J}_{\mathrm{res}} = -\Gamma,
\qquad
\Gamma = \Gamma_{\mathrm{leak}} - \Gamma_{\mathrm{load}}.
\]

Nested leakage identifies

\[
\Gamma_{\mathrm{leak}}^{(L)} \propto W_L\,U_{\mathrm{PE}},
\]

so deeper / more nested systems convert more unrealized PE into residual gravity per unit baryon density — the content of Option B/C without a new field.

### Numbers (reference)

| \(L\) | \(f=0.35\) | \(W_L\) | \(\chi=W_L/W_1\) |
|-------|------------|---------|-------------------|
| 1 | | 0.35 | 1.00 |
| 2 | | 0.58 | 1.65 |
| 3 | | 0.73 | 2.07 |
| 4 | | 0.82 | 2.35 |
| 5 | | 0.88 | 2.53 |

---

## 2. Locality, memory, and the Bullet gate

**Strictly local residual** (\(\rho_{\mathrm{res}}\) fixed by instantaneous \(\rho_b\) and local \(\Phi\)):

- In a merger, residual follows the shocked gas and galaxies as they separate.
- Large stable lensing peaks far from all baryons are hard to produce.
- Matches the paste’s warning: pure locality is the vulnerability.

**Possible mild non-locality still inside the program:**

| Idea | Content | Risk |
|------|--------|------|
| Residual relaxation time | \(\partial_t w = -\Gamma_h w + \ldots\) already in transfer equations | Can lag gas on dynamical times |
| Nested memory | Higher-\(L\) structure set by pre-merger hierarchy, slow to re-equilibrate | May hold peaks near galaxy-dominated residual supports |
| Non-local integral kernel | Residual depends on past worldline of baryons | Heavier; must not reintroduce ghosts |

**Honest stance:** auto-lock + nested leakage handle static amplitude; **merger morphology may require residual relaxation / hierarchy memory**. If even that fails, Option D (galactic-scope theory) remains the honest fallback — not TeVeS disformal patches.

---

## 3. TeVeS lensing predictions

### Structure

Physical metric (schematic):

\[
\tilde g_{\mu\nu} \approx e^{-2\phi}g_{\mu\nu} - 2\sinh(2\phi)\,A_\mu A_\nu.
\]

Photons follow null geodesics of \(\tilde g\); slow matter feels a combination of scalar + vector + Einstein-frame metric. Lensing potential can differ from dynamical potential — that was TeVeS’s route to cluster lensing without matching Newtonian dynamics one-to-one.

### Predictions / outcomes

| Item | TeVeS expectation |
|------|-------------------|
| Galaxy rotation curves | Recoverable with scalar |
| Light deflection | Enhanced via disformal / scalar |
| Cluster lensing | Improved vs pure AQUAL in design intent |
| Preferred frames / vector modes | Extra phenomenology; tight constraints |
| GW170817 | Tensor speed / causal structure — **original TeVeS corner excluded** |

### Why not adopt TeVeS lensing for the residual program

1. Single-metric commitment already chosen for residual + global \(F\).  
2. Disformal split reopens GW and ghost problems the program explicitly avoided.  
3. Cluster residual mass problem is not automatically solved by TeVeS either (literature still finds shortfalls).  
4. Nested leakage + possible residual memory is the in-house geometric attempt; TeVeS is a different ontology.

**Use of TeVeS here:** comparative foil for lensing strategies — not a completion path.

---

## 4. Synthesis with the pastes

| Paste claim | Response |
|-------------|----------|
| Theory is at falsifiable edge | Agreed |
| Bullet is high-risk morphology gate | Agreed; locality is the core issue |
| Static clusters may work with nested boost | Supported by amplitude window \(\chi\sim 2\text{--}2.5\) |
| SPARC / SS likely robust | Agreed under global \(F\) + auto-lock |
| May need non-local memory for mergers | **Open research question** inside residual transfer dynamics |
| Else scope cut (galaxies+SS) | Honest fallback if memory fails |

---

## Bottom line

Nested leakage is derived as cumulative PE survival product \(W_L=1-\prod(1-f_\ell)\), with \(\chi=W_L/W_1\) the enhancement. TeVeS offers disformal lensing leverage but is rejected as the residual completion path on GW/single-metric grounds. The Bullet gate is real: strictly local residual is vulnerable; residual relaxation / hierarchy memory is the remaining geometric degree of freedom before any hybrid or scope cut.
