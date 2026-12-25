# R-Field vs MUSE Data and TeVeS Relativistic Extensions

Date: 2026-12-26

---

## Part I — R-field predictions vs MUSE-DARK

### Prediction under test

\[
a_\Psi(z) = \frac{c H(z)}{\mathcal{R}} = \frac{c H_0}{\mathcal{R}}\,E(z),
\qquad \mathcal{R}=5.36,\quad H_0=70,\quad E(z)=H(z)/H_0.
\]

Amplitude at \(z=0\): \(A_{\mathrm{R}} = c H_0/\mathcal{R} = 1.27\times 10^{-10}\,\mathrm{m\,s^{-2}}\).

### Anchor points

| \(z\) | R-field \(a_\Psi\) | Data | Ratio |
|------|-------------------|------|-------|
| 0 | \(1.27\times 10^{-10}\) | SPARC \(\sim 1.2\times 10^{-10}\) | 1.06 |
| \(\sim 1\) | \(2.23\times 10^{-10}\) | MUSE-DARK \(a_0|_{z\sim 1}=2.38\times 10^{-10}\) | **0.94** |

### Comparison curves

MUSE-DARK linear fit (reported): \(a_0(z)\approx 1.0\times 10^{-10} + 1.59\times 10^{-10}\,z\).  
Alcock Hubble-track fit: \(a_0(z)=A E(z)\) with \(A=1.40\times 10^{-10}\).

| Model | Rough \(\chi^2\) on intermediate bins (illustrative \(\sigma\)) | Comment |
|-------|---------------------------------------------------------------|--------|
| Constant SPARC \(a_0\) | Very large | Ruled out by MUSE/Alcock |
| R-field \(A_{\mathrm{R}} E(z)\) | Intermediate | Right **shape** (\(\propto H\)); amplitude \(\sim 10\%\) low vs Alcock \(A\) |
| Alcock best \(A E(z)\) | Lowest | Data-preferred normalization |

**Reading:**

1. R-field **trend** matches the data-preferred Hubble tracking.
2. At \(z\sim 1\), R-field lands within \(\sim 6\%\) of the headline MUSE \(a_0|_{z\sim 1}\).
3. Global amplitude is slightly low vs Alcock’s fitted \(A\) (\(1.27\) vs \(1.40\times 10^{-10}\), ratio \(0.91\)).
4. That offset is within plausible \(H_0\), \(\mathcal{R}\), or stellar \(M/L\) systematics — **not** a catastrophic miss, but not a perfect null residual either.

### Variants if amplitude is refined

| Adjustment | Effect |
|------------|--------|
| \(\mathcal{N}=1+\mathcal{R}\) instead of \(\mathcal{R}\) | Lowers \(A\) further (worse) |
| \(\mathcal{R}_{\mathrm{eff}}\approx 4.86\) (fit to Alcock \(A\)) | Forces amplitude match; weakens pure SPARC-cosmological \(\mathcal{R}=5.36\) identity |
| \(H_0\approx 77\) with fixed \(\mathcal{R}\) | Raises \(A_{\mathrm{R}}\) toward Alcock; tension with local \(H_0\) preferences |
| Keep \(\mathcal{R}=5.36\), accept \(\sim 10\%\) amplitude theory error | Conservative; coefficient still O(1)-exact in spirit |

**Status vs MUSE:** R-field H1 is **empirically competitive** on evolution; amplitude is close but not locked. Constant-\(a_0\) is not competitive.

---

## Part II — TeVeS and relativistic MOND extensions

### 1. Original TeVeS (Bekenstein 2004)

- Fields: Einstein metric, unit vector \(U^\mu\), dynamical scalar \(\varphi\), auxiliary scalar.
- Matter on disformal physical metric.
- Limits: Newtonian at high \(g\); MOND at low \(g\) via free function \(F\).
- Lensing possible; cosmology and clusters historically difficult without extra mass or fields.

### 2. Known extensions and relatives

| Extension | What changes | Motivation |
|-----------|--------------|------------|
| **Generalized TeVeS / æther-improved** | Vector sector closer to Einstein-æther | Fix singularities / stability of original TeVeS |
| **Bi-scalar or extended scalar** | Extra scalar degrees | Cosmology, early universe |
| **Free-function engineering** | Different \(F\) / IF | Match RAR shape, solar-system constraints |
| **Evolving-scale TeVeS** | Effective \(\ell\) or \(a_0\) depend on background | Address possible \(a_0(z)\) |
| **AQUAL-embedded relativistic models** | Different covariantizations of AQUAL/QUMOND | Simpler phenomenology, still relativistic |
| **Hybrid TeVeS + hot DM** | Extra sterile neutrinos / hot component | Clusters, CMB peaks |

### 3. GW170817 pressure on TeVeS-like theories

- Tensor speed must match light to \(\sim 10^{-15}\).
- Large regions of TeVeS / generalized TeVeS parameter space that produce extra polarizations or off-luminal tensor modes are **excluded**.
- Surviving corners tend toward æther parameters already tightly bounded by PPN and binary pulsars.

### 4. Can TeVeS host \(a_0\propto H(z)\)?

- **Not automatic.** The MOND scale is usually tied to a fixed length \(\ell\) in the scalar action.
- A background-dependent effective scale can appear if the scalar vacuum or free function responds to the cosmological expansion, but that is an **extra design choice**, not a TeVeS theorem.
- Bekenstein–Sagi-type scalings (e.g. related to matter era) predicted steeper evolution (\(\gamma\sim 3/2\)) than MUSE/Alcock prefer; pure \(H(z)\) tracking is closer to the R-field law than to those older MOND-cosmology guesses.

### 5. R-field vs TeVeS extension roadmap

| Goal | TeVeS path | R-field path |
|------|------------|--------------|
| Local RAR | Built-in IF | AQUAL-like IF with \(a_\Psi=cH_0/\mathcal{R}\) |
| Evolving scale | Must extend | **Native** if clock is live |
| Cosmological \(\rho_b(1+\mathcal{R})\) | Not natural | Native bookkeeping |
| Lensing / clusters | Designed for lensing; clusters hard | Still incomplete |
| GW safety | Constrained | Prefer scalar-led kinetics first |

**Practical stance:** use TeVeS as the **existence proof** that a relativistic MOND limit is possible, and as a template for vector/scalar kinetics. Do **not** assume stock TeVeS already implements \(cH/\mathcal{R}\). An R-field relativistic completion should start from the live-clock scalar sector and add vector structure only as needed for lensing/PPN.

---

## Part III — Joint bottom line

1. **MUSE-DARK:** R-field live clock passes the trend test; amplitude within \(\sim 6\text{--}10\%\) of reported intermediate-\(z\) scales; clearly superior to constant \(a_0\).
2. **TeVeS extensions:** useful relativistic technology; do not by themselves deliver the R-field coefficient or live Hubble tracking without further design.
3. **Program priority:** (i) keep H1 as working law; (ii) refine amplitude/systematics against Alcock \(A\); (iii) build a GW-safe action whose weak-field scale is forced to \(cH/\mathcal{R}\).
