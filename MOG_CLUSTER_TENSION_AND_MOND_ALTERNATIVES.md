# MOG Cluster-Scale Tension and MOND Alternative Theories

Date: 2027-01-01

---

## 1. MOG cluster-scale tension

### The parameter issue

STVG-MOG weak-field acceleration:

\[
g_{\rm MOG}(r) = \frac{G_N M}{r^2}\Bigl[1+\alpha - \alpha e^{-\mu r}(1+\mu r)\Bigr]\,.
\]

Published fits use **different** \(\mu\) (and sometimes effective \(\alpha\)) at different scales:

| Regime | Typical published \(\mu\) | \(\mu^{-1}\) | \(\alpha\) |
|--------|--------------------------|-------------|-----------|
| Galaxy rotation curves | \(\sim 0.04\,\mathrm{kpc}^{-1}\) | \(\sim 25\,\mathrm{kpc}\) | \(\sim 8.9\) |
| Galaxy clusters (X-COP style) | \(\sim 0.2\,\mathrm{Mpc}^{-1}\) | \(\sim 5\,\mathrm{Mpc}\) | \(\sim 9.1\) |

That is a **factor \(\sim 200\)** shift in the Yukawa range between galaxies and clusters if both fits are taken at face value with a single universal \(\mu\).

### Why it matters

- A fundamental STVG vector mass should be universal (or evolve in a theoretically fixed way).  
- Ad hoc rescaling of \(\mu\) with system size weakens the claim that one fixed theory fits all scales.  
- MOG authors often treat \(\alpha,\mu\) as effective parameters fit per class of object; critics read that as a scale-dependent tension.

### How MOG literature responds

Recent Moffat analyses emphasize:

1. **Cluster \(\mu\)** (\(\sim 0.2\,\mathrm{Mpc}^{-1}\)) is short enough that on pairwise-kSZ scales (30–230 Mpc) the Yukawa piece has already died → effective enhanced \(1/r^2\), consistent with kSZ force-law shape (amplitude still fit).  
2. On those large scales MOG therefore does **not** behave like long-range MOND-like modifications that kSZ disfavors.  
3. Isotropic linear probes (CMB acoustic peaks, \(P(k)\), BAO, lensing in the linear regime) can be arranged to look \(\Lambda\)CDM-like via scale-dependent \(G_{\rm eff}(k,a)\), with differences claimed mainly in **anisotropic** ultra-large-scale observables (e.g. radio dipole / bulk flows).

### Residual-theory posture

| Point | Stance |
|-------|--------|
| Treat MOG as leading published MG comparator | Yes |
| Treat galaxy and cluster \((\alpha,\mu)\) as universal | No — record the scale dependence as an open tension |
| Bullet morphology | Score residual memory against **published** gas/lensing maps and against published MOG claims on the same systems |
| Do not invent FITS grids | Prefer literature numbers |

---

## 2. MOND and alternative theories

### Non-relativistic core

| Formulation | Equation / idea |
|-------------|-----------------|
| **Milgrom basic** | \(a\,\mu(a/a_0)=a_N\), \(a_0\sim 1.2\times 10^{-10}\,\mathrm{m\,s^{-2}}\) |
| **AQUAL** | \(\nabla\cdot\bigl[\mu(|\nabla\Phi|/a_0)\nabla\Phi\bigr]=4\pi G\rho\) |
| **QUMOND** | Solve Newtonian \(\Phi_N\), then \(\nabla\cdot\nabla\Phi=\nabla\cdot\bigl[\nu(|\nabla\Phi_N|/a_0)\nabla\Phi_N\bigr]\) — numerically convenient “quasi-linear” MOND |

Deep-MOND limit: \(a\sim\sqrt{a_N a_0}\) (flat rotation curves, baryonic Tully–Fisher).

### Relativistic / covariant MOND alternatives (survey)

| Theory | Core idea | Status notes |
|--------|-----------|--------------|
| **TeVeS** (Bekenstein) | Tensor + vector + scalar; disformal metric for matter | Historically important; many versions struggle with GW170817 (\(c_T\neq c\)) and/or lensing |
| **AeST / aether-type** | Unit timelike vector + scalar adaptations | Some constructions aim at CMB + structure; still under test |
| **BIMOND** | Two metrics | Explored for lensing and cosmology; complexity |
| **Galileon / k-mouflage MOND** | Scalar with nonlinear kinetic terms | Screening in high-acceleration regions |
| **Nonlocal metric MOND** | Pure metric, nonlocal operators | Theoretical interest; hard to compute |
| **Khronometric / preferred-foliation RMOND** | Foliation + IR deformation | Recent proposals claim GR recovery at high \(a\) and AQUAL at low \(a\) |
| **Entropic / holographic RMOND** | Temperature-corrected equipartition on screens | Rotation-curve fits reported; lensing/cosmology still open |
| **Minimal IR metric deformation** | UV-vanishing deformation of the metric action | Claim: GR at high \(a\), AQUAL at low \(a\), no extra propagating fields |

**GW170817 filter:** any viable relativistic MOND must keep \(c_T\approx c\). That killed large regions of TeVeS-like parameter space and pushed development toward constructions that protect the tensor speed.

### Cluster and cosmology pressure on MOND

- Rich clusters often need extra mass (or extra fields) beyond simple baryonic MOND — the classic cluster tension.  
- CMB and linear structure historically favored particle DM; some modern relativistic MOND/AeST-type models claim partial recovery, still debated.  
- Pairwise kSZ-type results that favor inverse-square (not MOND-like long-range) force laws add external pressure on pure deep-MOND cosmology.

### Residual+memory vs MOND family

| Feature | MOND / QUMOND | Residual+memory |
|---------|---------------|-----------------|
| Trigger | Acceleration scale \(a_0\) | Phase mismatch / residual density + memory time \(\tau_0\) |
| Cluster lag | Instantaneous (QUMOND) phantom density tracks baryons | Finite \(\tau\) can shift \(\kappa\) peak toward galaxies |
| Relativistic shell | Must satisfy \(c_T=c\); many attempts | Restricted Horndeski \(G_2+G_3+G_4(\phi)\) by design |
| Free function | Interpolation \(\mu\) or \(\nu\) | Gate \(f\), index \(p\), coherence \(C\) |

QUMOND remains the cleanest **instantaneous** modified-gravity foil for residual **memory** morphology tests on Bullet-like systems.

---

## 3. Bottom line

**MOG tension:** galaxy vs cluster \(\mu\) differs by orders of magnitude in published fits; authors mitigate by treating parameters as effective and noting that cluster \(\mu\) already yields \(1/r^2\) on kSZ scales. Record the scale dependence honestly when comparing.  
**MOND alternatives:** AQUAL/QUMOND for non-relativistic work; relativistic zoo (TeVeS, AeST, BIMOND, khronometric, entropic, IR-deformation) filtered by \(c_T=c\) and cluster/CMB performance.  
**For this program:** fixed-\(\tau_0\) residual scores against published Bullet maps; MOG and QUMOND as published external benchmarks — no new hardware pipelines required.
