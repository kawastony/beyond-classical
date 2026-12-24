# D3 vs MOND Performance and Scalar–Tensor–Vector Gravity

Date: 2026-12-24

## Part I — D3 operator vs MOND on SPARC

### Setup

- **141** SPARC rotmod galaxies (usable tables).
- Baryonic \(v_b^2\) from published \(V_{\mathrm{gas}}, V_{\mathrm{disk}}, V_{\mathrm{bul}}\).
- Density proxy: spherical inverse from \(M_b(<r)\approx v_b^2 r/G\), then cumulative residual.
- **D1:** \(\rho_{\mathrm{res}}=\mathcal{R}\langle\rho_b\rangle_{\mathrm{cum}}\), \(\mathcal{R}=5.36\), no gate.
- **D3:** same residual mass times gate \(w=(1+(g_b/a_\star)^n)^{-1}\) with \(a_\star=a_0=1.2\times10^{-10}\,\mathrm{m\,s^{-2}}\).
- **MOND:** simple interpolating function, same \(a_0\).

### Results

| Model | Median red. \(\chi^2\) | Mean rms (km/s) | Mean bias \(V_{\mathrm{obs}}-V_{\mathrm{model}}\) |
|-------|------------------------|-----------------|--------------------------------------------------|
| MOND simple | **41** | **34** | — |
| D3 (\(n=1\), \(a_\star=a_0\)) | 1260 | 205 | \(-196\) km/s |
| D3 (\(n=2\)) | 1377 | — | — |
| D3 (\(a_\star=1.5 a_0\)) | 1485 | — | — |
| D1 (no gate) | 2028 | 308 | \(-304\) km/s |

- D3 **improves** over D1 in **all 141** galaxies (gate helps).
- D3 still **worse than MOND** in **140 / 141** galaxies.
- Residual bias remains large and negative: models still **overpredict** \(V\).

### Reading

1. Acceleration gating is the right *direction* (cuts central overmass) but with \(\mathcal{R}=5.36\) the residual amplitude is still far too large for SPARC kinematics under this density proxy.
2. Possible causes:
   - \(\mathcal{R}\approx 5.36\) is a **cosmological** baryon-to-total ratio bookkeeping factor, not a local galactic density multiplier of the same magnitude.
   - Spherical density proxy from \(v_b\) is crude for disks.
   - Gate form may need a smaller effective residual amplitude \(\mathcal{R}_{\mathrm{gal}}\ll 5.36\) or a different functional link between cosmological \(\mathcal{R}\) and galactic \(\rho_{\mathrm{res}}\).
3. **Honest status:** D3 is not competitive with MOND on SPARC under current normalization. Continuum residual density remains a theoretical structure; the galactic kinematic map is still open.

### What would make D3 viable

| Change | Effect |
|--------|--------|
| Fit a global \(\mathcal{R}_{\mathrm{gal}}\) \(\ll 5.36\) | May match kinematics but breaks direct identity with cosmological \(\mathcal{R}\) |
| Better disk Poisson inversion for \(\rho_b\) | Reduces proxy error |
| Residual on *enhancement of G* or potential, not mass density | Moves theory toward STVG/MOND-like modified force |
| Keep \(\mathcal{R}=5.36\) only in homogeneous cosmology; different operator in galaxies | Split micro/macro residual definitions |

---

## Part II — Scalar–tensor–vector gravity theories

### Landscape

| Theory | Fields | Galaxy-scale idea | Relativistic role |
|--------|--------|-------------------|-------------------|
| **TeVeS** (Bekenstein 2004) | Metric + unit vector + dynamical scalar (+ auxiliary) | Nonrel. limit \(\approx\) MOND | Disformal matter metric; lensing possible |
| **STVG / MOG** (Moffat) | Metric + massive vector + scalar \(G\), scalar \(\mu\) | Enhanced \(G\) at large \(r\); Yukawa repulsive vector at intermediate range | Fits RCs, some clusters, claims Bullet Cluster without particle DM |
| **Einstein-æther** | Metric + unit timelike vector | Preferred-frame effects; can host MOND-like limits in extensions | Extra GW polarizations; tightly constrained by GW170817 |
| **Generalized TeVeS** | TeVeS-like + æther features | MOND limit | Some parameter space excluded by GW speed |

### TeVeS (recap)

- Goal: covariant MOND.
- Matter on physical metric \(\tilde g\) built disformally from Einstein metric, vector \(U^\mu\), scalar \(\varphi\).
- High-\(g\): Newtonian; low-\(g\): MOND via free function.
- Tensions: clusters, CMB, some GW/pulsar bounds.

### STVG / MOG (Moffat)

Weak-field acceleration around a point mass:

\[
a_{\mathrm{MOG}}(r) = -\frac{G_N M}{r^2}\Bigl[1+\alpha - \alpha e^{-\mu r}(1+\mu r)\Bigr].
\]

- Inside vector range (\(\mu r\ll 1\)): nearly Newtonian.
- Outside: effective \(G\to G_N(1+\alpha)\) (stronger gravity).
- \(\alpha\), \(\mu\) related to source mass and universal constants in the simplest fits.
- Used for galaxy RCs, cluster mass profiles, some cosmological power-spectrum claims.
- Distinct from MOND: no fundamental \(a_0\) acceleration scale; Yukawa-range physics instead.

### Einstein-æther

- Dynamical unit timelike vector breaks local Lorentz invariance in the gravitational sector.
- Rich PPN / GW phenomenology; after GW170817, large regions of parameter space are closed.
- Not primarily a galaxy RC theory, but appears as infrastructure inside some TeVeS-like constructions.

### Comparison to residual-density program

| Question | Residual density | TeVeS | STVG/MOG |
|----------|------------------|-------|----------|
| Extra fields? | Not required (effective source) | Yes (scalar+vector) | Yes (scalar+vector) |
| Galaxy RC mechanism | \(\rho_{\mathrm{res}}\) in Poisson | Modified IF via scalar | Running \(G\) + Yukawa vector |
| Universal scale | \(\mathcal{R}\) (dimensionless ratio) | \(a_0\) | \(\mu^{-1}\sim 25\)–\(100\) kpc, \(\alpha\) |
| Cosmology | \(\rho_{\mathrm{eff}}=\rho_b(1+\mathcal{R})\) path | Difficult without extras | Claims without dominant CDM |
| Current SPARC status | D3 not competitive yet | MOND limit is competitive | Separate successful RC literature |

**Strategic note:** If residual density continues to fail as a pure *source* with fixed \(\mathcal{R}\), the program can either (i) split cosmological \(\mathcal{R}\) from a smaller galactic residual amplitude, or (ii) migrate toward a **modified-force** formulation closer to STVG/TeVeS — at the cost of changing ontology from “effective residual mass” to “modified gravity fields.”

---

## Bottom line

- **D3 vs MOND:** D3 beats D1 but loses almost everywhere to MOND; \(\mathcal{R}=5.36\) as a local density multiplier remains too strong.
- **STVG family:** TeVeS (MOND-oriented), Moffat STVG/MOG (Yukawa + enhanced \(G\)), and Einstein-æther (preferred frame) are the main scalar–tensor–vector frameworks; each has different galaxy-scale mechanisms and different tension profiles with GW and cosmology.
- Residual density is still closer to an **effective fluid/source** picture than to these field theories; connecting them requires either a reduced galactic \(\mathcal{R}\) or an explicit field completion.
