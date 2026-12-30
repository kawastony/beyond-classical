# MOND Cosmological Simulations and MOG Alternative Gravity

Date: 2026-12-30

---

## 1. MOND cosmological simulations — current status

### Leading hybrid: \(\nu\)HDM

Idea: MOND gravity for low-acceleration dynamics + **hot dark matter** (sterile neutrinos \(\sim 11\,\mathrm{eV}\)) to fit CMB acoustic peaks and supply cluster-scale residual mass.

| Aspect | Result (recent large-box runs) |
|--------|--------------------------------|
| Setup | \(256^3\) particles, \(\sim 800\,h^{-1}\,\mathrm{Mpc}\) boxes; \(\Lambda\)CDM, \(\nu\)HDM, control mixes |
| CMB | Designed to match power spectrum with HDM |
| Galaxy MOND | Preserved by construction |
| Clusters | HDM intended to fix residual mass |
| **\(z=0\) structure** | **Massive overproduction** — clusters up to \(\sim 5\times 10^{17}\,M_\odot/h\) |
| Peculiar velocities | Several \(10^3\,\mathrm{km\,s^{-1}}\); bulk flows **too high** (\(>5\sigma\) vs Cosmicflows-4 in reported analyses) |
| Voids | Local-Hole analogues form; deceleration parameters problematic for Hubble-tension fixes |

**Verdict in literature:** naive MOND + HDM on Gpc scales **overgrows** structure. Viable MOND cosmology would need **suppression of MOND effects on the largest scales** despite low accelerations — a nontrivial requirement.

### Hydrodynamical hybrid runs

RAMSES / Phantom-of-RAMSES style simulations of \(\nu\)HDM vs \(\Lambda\)CDM show excess late-time matter power across collapsing scales relative to \(\Lambda\)CDM. Distinct density/velocity morphology from Newtonian gravity.

### Smaller-scale MOND N-body

- QUMOND galaxy / satellite / globular-cluster simulations (e.g. Fornax GCs): survival probabilities nontrivial but not exclusive.  
- Codes (PoR, etc.): useful but require care with conservation properties.

### Implications for the residual program

| Lesson | Carry-over |
|--------|------------|
| Uncontrolled low-\(g\) enhancement on cosmological scales overproduces structure | Residual must not act as pure MOND on Gpc scales without gating |
| HDM hybrid is the usual MOND escape for CMB/clusters | Program ranks hybrids **last** under six-laws universality |
| Early structure can be a MOND asset | Compatible with faster residual growth at intermediate scales |
| Live \(a_\Psi(z)=cH(z)/\mathcal{R}\) | Distinct from fixed-\(a_0\) MOND; must be tested against growth, not only RAR |

---

## 2. MOG / STVG (Moffat)

### Structure

Scalar–Tensor–Vector Gravity:

- Enhanced effective \(G\) (scalar),
- Massive vector field (Yukawa-like fifth force),
- Parameters \(\alpha\) (strength) and \(\mu\) (inverse range).

Weak-field acceleration includes Newtonian + Yukawa correction that asymptotes to enhanced inverse-square beyond the vector range.

### Claimed successes (MOG literature)

| Domain | Claim |
|--------|--------|
| Galaxy rotation curves | Fits with universal \((\alpha,\mu)\); stellar M/L free |
| Clusters (e.g. X-COP) | Dynamics without particle DM for fitted \((\alpha,\mu)\) |
| Bullet / Abell 520 | Lensing morphology argued compatible |
| CMB / linear power | Fits claimed in some STVG cosmological constructions |
| Pairwise kSZ large-scale force | Effective \(1/r^2\) on \(\gg \mu^{-1}\) scales after cluster calibration |

### Differences from MOND / residual program

| Feature | MOND / residual | MOG/STVG |
|---------|-----------------|----------|
| Acceleration scale | \(a_0\) or \(a_\Psi\) | No deep-MOND \(\sqrt{g_N a_0}\) limit by design |
| Vector field | Avoided (GW/vector risks) | Central |
| Galaxy law | Tight RAR / simple IF | Yukawa-enhanced Newton |
| Cluster amplitude | Hard (residual mass) | Parameterized success claimed |
| SS | EFE / IF issues (classical MOND) | Designed GR-like locally |
| Ontology | Modified dynamics / residual geometry | Modified gravity with extra fields |

### Residual-program stance on MOG

MOG is a **serious competitor** on clusters and mergers (including Bullet claims) but is a **different theory**: massive vector + running \(G\), not residual phase mismatch + nested leakage. The residual program does not adopt STVG parameters; it tracks MOG as an external benchmark for cluster/lensing performance.

---

## 3. Side-by-side scorecard

| Test | \(\Lambda\)CDM | MOND/\(\nu\)HDM sims | MOG/STVG | R-field residual |
|------|--------------|---------------------|----------|------------------|
| Galaxy RAR | Feedback-tuned | Strong | Good fits claimed | Simple-IF target |
| SS / Cassini | Pass | Classical MOND tension | Pass (by design) | Auto-lock path |
| Cluster amplitude | DM | Residual mass / HDM | Claimed OK | Nested leakage partial |
| Bullet morphology | DM peaks | Residual mass + QUMOND | Claimed OK | Memory helps; amplitude short |
| CMB | Baseline | Needs HDM / relativistic MOND | Claimed fits | Not yet |
| Growth / bulk flows | Mild tension | Overgrowth in \(\nu\)HDM sims | Under study | Untested |
| Live \(a(z)\) | No | Rare | No | **Yes** \(cH/\mathcal{R}\) |

---

## 4. Takeaway for next residual work

1. **Do not** turn residual MOND on uniformly at cosmological scales without a gate — simulations show overgrowth.  
2. Treat MOG as the main **modified-gravity competitor** on Bullet/clusters, not as a template to copy (vector ontology differs).  
3. Residual memory + nested leakage remain the in-house cluster tools; amplitude gap vs Bullet cores still open.  
4. Cosmological prediction unique to this program: **RAR evolution under live \(a_\Psi(z)\)** — still the cleanest near-term falsifier before full N-body.

---

## Bottom line

MOND cosmological N-body work (especially \(\nu\)HDM) currently **overproduces** large-scale structure and peculiar velocities despite CMB-motivated HDM. MOG/STVG offers an alternative vector-scalar path with claimed cluster and Bullet success under a different force law. The residual program sits between them: galactic MOND-like behavior, SS auto-lock, geometric cluster attempts, and a live acceleration scale — without yet owning a viable full cosmology simulation.
