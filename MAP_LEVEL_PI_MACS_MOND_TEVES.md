# Map-Level \(\Pi\) Protocol, MACS Tension, MOND Memory, TeVeS Dynamics

Date: 2027-01-02

---

## 1. Unsolved items — what can be attempted now

| Unsolved | Attempt |
|----------|--------|
| Map-level \(\Pi(R)\) | Formal protocol + semi-analytic bounds; **not** FITS-measured without maps |
| Precision amplitude | Blocked until map-level \(\Pi\) |
| MACS J0025 tension | Explicit options; no dials |
| Universality beyond current systems | Protocol for next systems; not claimed |

---

## 2. Map-level \(\Pi(R)\) protocol (the decisive amplitude test)

### 2.1 Inputs required

1. Galaxy luminosity or number-density map (collisionless tracer).  
2. Gas (X-ray) surface-brightness / mass map.  
3. Published weak+strong lensing mass map or aperture masses with **documented aperture definition**.  
4. Same coordinate frame / WCS alignment.

### 2.2 Construction (zero free amplitude dials)

1. Build residual surface density:

\[
\Sigma_{\rm res}(\boldsymbol{\theta}) = \mathcal{R}\, W_L\,(1-C_*)\,\Sigma_{\rm gal}(\boldsymbol{\theta})
\]

where \(\Sigma_{\rm gal}\) is the **normalized** galaxy tracer map scaled so that its characteristic surface density matches a reference baryon scale used to define \(\mathcal{R}\) (non-cluster residual ratio). Do **not** normalize to observed \(M_{\rm lens}\).

2. Integrate:

\[
M_{\rm res}(<R) = \int_{|\boldsymbol{\theta}|<\theta_R}\Sigma_{\rm res}\,dA\,,
\qquad
M_b(<R) = M_*(<R)+M_{\rm gas}(<R)\,.
\]

3. Measure:

\[
\Pi(R) = \frac{M_{\rm res}(<R)}{\mathcal{R}\, W_L(1-C_*)\, M_b(<R)}\,.
\]

4. Predict:

\[
\left(\frac{M_{\rm lens}}{M_b}\right)_{\rm pred} = 1 + \mathcal{R}\, W_L(1-C_*)\,\Pi(R)
\]

and compare to published \(M_{\rm lens}/M_b\) **without retuning** \(\mathcal{R}\), \(C_*\), \(f\), or \(L\).

### 2.3 Semi-analytic bounds (until maps are in)

| Assumption | \(\Pi\) |
|------------|--------|
| Residual shares baryon support exactly | \(\sim 1\) |
| Residual tracks galaxies; gas more compact / offset | \(\sim 1\text{--}2\) (Bullet-like) |
| Extreme: residual fully enclosed, baryons undercounted or very compact | \(\gtrsim 3\) |

**Status:** Protocol is executable; numerical map-level \(\Pi\) is **not** produced in this step (no FITS galaxy maps loaded).

---

## 3. MACS J0025 tension — options without dials

Observed order: \(M_{\rm lens}/M_b\sim 10\) \(\Rightarrow\) required \(\Pi\sim 3\) at baseline kinetics.

| Option | Content | Allowed under Option A? |
|--------|---------|-------------------------|
| A. Favorable projection | Galaxy peaks better enclosed; gas more missing from aperture; \(\Pi\sim 3\) real | Yes — **must be measured**, not assumed |
| B. Baryon census systematics | Published gas/stellar fractions underestimate \(M_b\) in the lensing aperture | Possible; literature-dependent |
| C. Incomplete residual spatial model | Residual not strictly \(\propto\Sigma_{\rm gal}\) (e.g. broader collisionless halo) | Yes if the template is fixed **globally**, not per cluster |
| D. Retune \(\mathcal{R}\) or \(C_*\) for MACS | Raises amplitude by hand | **Forbidden** |
| E. Theory fails on MACS | Amplitude sector incomplete | Always an option |

**Honest stance:** MACS remains a **warning flag**. Options A–C are testable with maps; D is rejected; E stays open until map-level \(\Pi\) is known.

---

## 4. Precision amplitude and universality

- **Precision amplitude:** requires the protocol above on at least Bullet + MACS with identical kinetic constants. Not done here.  
- **Universality:** same protocol on Musket Ball, A520, and one non-merging cluster aperture. Morphology already multi-system; amplitude universality is **not** claimed until map-level ratios agree without retuning.

---

## 5. MOND memory effects

### 5.1 Standard MOND / QUMOND / AQUAL

MOND is **instantaneous**: the gravitational field at a point depends on the baryonic field (and boundary conditions) **now**. There is no intrinsic relaxation time in the basic interpolating function or in QUMOND’s phantom density

\[
\rho_{\rm ph} = \frac{1}{4\pi G}\nabla\cdot\bigl[\nu(|\nabla U_N|/a_0)\nabla U_N\bigr]\,.
\]

### 5.2 “Memory” in MOND literature?

- Some **relativistic** or **time-dependent** MOND-inspired models introduce delayed response or vector/scalar dynamics with characteristic times.  
- Standard nonrelativistic MOND used on galaxies and clusters does **not** carry a merger memory timescale analogous to \(\tau_0\).  
- Therefore **dissociative-merger lag** (residual / mass peak offset from gas on a timescale set by an internal clock) is **not** a MOND prediction; it is a residual-theory discriminator.

### 5.3 Residual vs MOND on memory

| Feature | MOND / QUMOND | Residual theory |
|---------|---------------|-----------------|
| Response | Instantaneous | Gated memory \(\tau(x)\) |
| Merger morphology | Phantom density tracks instantaneous baryons (gas-heavy unless dynamics intervene) | Residual lags gas, tracks collisionless peaks |
| Free scale | \(a_0\) | \(\tau_0\), \(\mathcal{R}\) (non-cluster) |
| Cluster amplitude | Known tension for pure MOND on clusters | Order-of-magnitude band; MACS high |

**Conclusion:** MOND does not supply residual-like memory. Adding ad hoc time delays to MOND would be a different theory and is not assumed here.

---

## 6. TeVeS field dynamics (brief)

TeVeS (Bekenstein): metric \(g_{\mu\nu}\), Einstein-frame metric related by a scalar \(\phi\) and a unit timelike vector \(u^\mu\), with free functions and parameters (including \(k\), \(\ell\), and the \(\mu\) function that recovers MOND in the quasistatic weak-field limit).

Relevant dynamics:

- Scalar equation sourced by matter and constrained by the vector.  
- Vector action typically Maxwell-like or more general; preferred-frame effects and stability constraints apply.  
- Lensing is controlled by a combination of metric potentials that need **not** equal the dynamical potential felt by slow matter — multi-metric / disformal structure.  
- GW constraints and preferred-frame bounds limit viable parameter space; pure TeVeS faces ongoing tension with multi-messenger and cluster data.

**Residual contrast:** residual program targets **single-metric** lensing (\(\Phi_{\rm lens}=\Phi_{\rm dyn}\)) with history dependence, not a TeVeS vector-scalar MOND completion.

---

## 7. Status table

| Item | Status |
|------|--------|
| Map-level \(\Pi\) protocol | Written; executable when maps are available |
| Numerical map-level \(\Pi\) | **Not computed** (no maps) |
| Precision amplitude | Blocked on map-level \(\Pi\) |
| MACS tension | Explicit options A–C; no dials; remains open |
| Universality | Protocol only |
| MOND memory | Standard MOND has none; residual lag is a discriminator |
| TeVeS | Multi-field, multi-potential; residual aims single-metric + memory |

---

## Bottom line

The amplitude problem stays localized on \(\Pi(R)\). A clear map-level protocol is specified; until galaxy+gas+lensing maps are run through it, precision amplitude and MACS remain open. MOND has no intrinsic merger memory; TeVeS is a different field architecture. Residual theory’s distinctive test remains **history-dependent lag** plus zero-retuning amplitude once \(\Pi\) is measured.
