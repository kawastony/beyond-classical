# Six Laws (Formal), Accepted Locks, Residual Operator

Date: 2026-12-24

Theory track. Canonical definitions for the program.

---

## 1. The Six Laws — formal definitions

These are **governing geometric constraints**, not narrative slogans.

### Law 1 — Fixed-volume cone
The fundamental geometric object is a cone (or cone-section hierarchy) of **fixed volume**. Elongation redistributes opening angle and length but does not change the volume invariant. Densification under mass load is the geometric consequence of preserving volume while the axis lengthens.

**Role:** forces residual growth when occupation cannot expand as fast as elongation.

### Law 2 — Equal-phase clock (active / pause)
Time organization on the cone is partitioned into **equal active and pause intervals** with base phase length \(\tau\) (or base wavelength \(\lambda_0\)). Active intervals drive transition attempts; pause intervals hold residual stress without completing the jump.

**Role:** defines when residual is driven vs held; supplies the clock for cumulative averages.

### Law 3 — Conditional midpoint / selection
The midpoint identity (and discrete mass eigenvalues) holds **if and only if** a phase-coherence condition is satisfied on the generator. Only those discrete loci are occupied by visible matter. Outside them the identity fails and the continuum is residual-controlled.

**Role:** source of residual density — unoccupied but phase-coherent shell loci.

### Law 4 — Flux continuity
Radial flux through successive cone sections is continuous. This fixes radial fall-off of density and residual under elongation.

**Role:** maps local occupation into **cumulative** residual \(\langle\rho_b\rangle_{\mathrm{cum}}\).

### Law 5 — Carrier with transverse capacity
The carrier keeps radial flux and an independent **transverse / angular** degree of freedom.  
- **In phase** along matched shells → lightlike / electromagnetic continuum.  
- **Out of phase** under elongation → residual gradient (gravitational continuum).

**Role:** splits EM from gravity without a second substance; accounting identity  
\(\rho_{\mathrm{eff}} = \rho_b + \rho_{\mathrm{res}} = \rho_b(1+\mathcal{R})\).

### Law 6 — Fixed circumference / nesting
Circumferential scale (mouth) is held fixed under elongation; recursive nesting produces the self-similar shell hierarchy whose occupancy statistics calibrate \(\mathcal{R}\).

**Role:** generates the discrete hierarchy that Law 3 selects from and that residual continuum fills.

### Not a seventh law
\(\mathcal{R}\approx 5.36\) is a **calibrated consequence** of Laws 1–6 applied to occupation vs continuum — not an independent law.

### Equivalence principle (statement)
All carriers with the same phase-coherence measure experience the same residual-density gradient. Local free fall along that gradient is indistinguishable from absence of residual stress. Composition does not enter.

---

## 2. Accepted locks (under dynamical reading)

**Status: ACCEPTED as working definitions** unless you explicitly reject them.

### \(\mathcal{R}\)
| Item | Lock |
|------|------|
| Kind | Dimensionless residual-to-baryon ratio |
| Origin | Occupied vs unoccupied shell structure fixed by nesting (Laws 3, 6) |
| Equation | \(\rho_{\mathrm{res}}(r) = \mathcal{R}\,\langle\rho_b\rangle_{\mathrm{cum}}(r)\) with \(\mathcal{R}\approx 5.36\) |
| Fail condition | Must be retuned per galaxy like an NFW concentration → fails as geometric ratio |
| Not | Ideal-gas R; free fit; microscopic Jacobian “R”; particle coupling |

### Residual density
| Item | Lock |
|------|------|
| Process | Incomplete occupation of Law-3 eigenvalues under cone elongation |
| Window | Cumulative average over active–pause cycles (radial galactic; post-subtraction cosmological) |
| Proxy | Excess \(v^2\) under fixed-\(\mathcal{R}\) model |
| Experience | Transformation-phase residual gradient (gravity) |
| Not | Arbitrary overdensity; noise; spiral arms; HI hole rims by themselves |

### Naming firewall
\(\mathcal{R}\) (macro ratio) \(\neq\) cone Jacobian R \(\neq\) \(R_u\) (shadowfit) unless an equation forces identity.

---

## 3. Phase-mismatch residual operator

### Idea
One object that maps **out-of-phase structure along the elongated cone** into residual density.

### Definition (working)
Let \(\psi\) be the carrier phase field on nested shells labeled by discrete index \(n\) (Law 3 loci) and continuum coordinate \(r\).

Define the **phase-mismatch density**

\[
\Delta\phi(r) = \psi(r) - \psi_{\mathrm{coh}}(r)
\]

where \(\psi_{\mathrm{coh}}\) is the equal-phase (Law 2) coherent reference on occupied eigenvalues.

**Residual operator**

\[
\hat{\mathcal{R}}_{\mathrm{res}}[\rho_b](r)
  := \mathcal{R}\,\frac{1}{V_{\mathrm{cum}}(r)}\int_{0}^{r}\rho_b(r')\,w(\Delta\phi(r'))\,dV(r')
\]

with weight \(w(\Delta\phi)\) that is **1** on unoccupied / mismatched continuum and **0** on fully occupied coherent eigenvalues (ideal case: \(w=1\) everywhere in continuum limit recovers the calibrated form).

**Simplified operational form** (current equations):

\[
\rho_{\mathrm{res}}(r) = \hat{\mathcal{R}}_{\mathrm{res}}[\rho_b](r) \approx \mathcal{R}\,\langle\rho_b\rangle_{\mathrm{cum}}(r)
\]

when mismatch is treated as uniform over the unoccupied continuum.

**Dynamical reading**
- In phase (\(\Delta\phi\to 0\) on matched shells): residual operator → 0 on those loci; transverse sector → lightlike (Law 5).
- Out of phase (\(\Delta\phi\neq 0\) under elongation): residual operator → nonzero continuum stress; carrier experiences residual gradient = gravity.
- Active interval: \(\Delta\phi\) can evolve toward next eigenvalue.
- Pause: \(\Delta\phi\) held; residual frozen.

**Fail condition for the operator:** if no weight \(w(\Delta\phi)\) exists that keeps \(\mathcal{R}\) fixed across samples while matching kinematics, residual density remains descriptive only.

---

## 4. Metastability vs decoherence (starter entries)

Keep **distinct** from residual density and from each other.

### Metastability
| Layer | Content |
|-------|--------|
| Theory term | Carrier remains in transformation phase: residual gradient present, jump to next Law-3 eigenvalue not completed across active intervals. |
| Not this | Not residual density itself; residual can exist without long-lived trapping. Not decoherence. |
| Sector | Dynamical systems / incomplete transition under Laws 2–3. |
| Math signature | Long residence time in mismatched region; barrier in effective potential along cone axis. |
| Differentiating test | Residual present **and** transition rate suppressed relative to equal-phase clock expectation. |

### Decoherence
| Layer | Content |
|-------|--------|
| Theory term | Loss of phase coherence of the carrier relative to the equal-phase reference (\(\psi\) fails to track \(\psi_{\mathrm{coh}}\)). |
| Not this | Not residual density; not metastability (a system can be metastable while still phase-defined). |
| Sector | Phase structure / open-system dephasing (Law 2, Law 5). |
| Math signature | Decay of off-diagonal phase correlations; growth of uncontrolled \(\Delta\phi\). |
| Differentiating test | Phase correlations lost even when residual stress is removed or averaged away. |

**Relation:** residual density is the **stress**; metastability is **stuck transition**; decoherence is **lost phase reference**. All three can co-occur; none is defined as the others.

---

## 5. Status

| Item | State |
|------|--------|
| Six laws | Formally defined above |
| \(\mathcal{R}\) + residual density | Accepted working locks |
| Phase-mismatch residual operator | Defined; simplifies to calibrated cumulative form |
| Metastability / decoherence | Distinct starter entries |
| Galaxy kinematics | Still frozen pending real XMOM1 |

Reject or edit any lock in writing if it does not match your intent; until then these are the program definitions.
