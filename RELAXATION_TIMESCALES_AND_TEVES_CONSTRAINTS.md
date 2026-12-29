# Relaxation Timescales and TeVeS Constraints

Date: 2026-12-29

Paste: **helps.** Residual memory is an engineering candidate until gated \(\tau\) is derived and checked. This note quantifies timescale windows and restates TeVeS bounds.

---

## 1. Gated relaxation (N1)

\[
\partial_t w = -\frac{w - w_{\mathrm{eq}}(\rho_b,\Phi,L)}{\tau(x)} + \Gamma_{\mathrm{load}} - \Gamma_{\mathrm{heal}},
\qquad
x = \frac{g}{a_\Psi}.
\]

Gate so that high acceleration relaxes fast and deep residual relaxes slowly:

\[
\tau(x) = \tau_0\,\frac{1}{1+x^{p}},\qquad p \geq 2.
\]

| Regime | \(x\) | \(\tau\) | Purpose |
|--------|-------|---------|--------|
| Solar System | \(\gg 1\) | \(\ll \tau_0\) | Preserve auto-lock / Cassini |
| Galactic disks | \(\sim 0.1\text{--}1\) | intermediate | SPARC quasi-static |
| Cluster deep / merger | \(\ll 1\) | \(\sim \tau_0\) | Lag for morphology |

---

## 2. Physical timescale windows

| Process | Characteristic time |
|---------|---------------------|
| Solar System orbital / Cassini | hours–years (must see locked residual) |
| Galactic dynamical time | \(\sim 10^{8}\text{--}10^{9}\,\mathrm{yr}\) |
| Cluster crossing / Bullet-like | \(\sim 0.1\text{--}1\,\mathrm{Gyr}\) |
| Hubble time | \(\sim 10\,\mathrm{Gyr}\) |

**Target:**

\[
\tau_{\mathrm{SS}} \ll 1\,\mathrm{yr}
\quad\text{(effectively instantaneous lock)},
\]
\[
\tau_{\mathrm{merger}} \sim 0.1\text{--}1\,\mathrm{Gyr}
\quad\text{(order of crossing time fraction)}.
\]

With \(x_{\mathrm{SS}}\sim 10^{6}\text{--}10^{8}\) and \(p=2\),

\[
\frac{\tau_{\mathrm{SS}}}{\tau_0} \sim x^{-2} \sim 10^{-12}\text{--}10^{-16},
\]

so even \(\tau_0 \sim 1\,\mathrm{Gyr}\) gives \(\tau_{\mathrm{SS}}\) many orders below observational thresholds. **Cassini protection is easy** under power-law gating; the hard part is whether \(\tau_0\sim\mathrm{Gyr}\) is **derived**, not dialed.

---

## 3. Risks of gated \(\tau\)

| Risk | Content |
|------|--------|
| Transition shell near \(r_M\) | Intermediate \(x\) \(\Rightarrow\) intermediate \(\tau\); could thicken EFE leakage if residual is out of equilibrium |
| Mild groups / minor mergers | Over-large lags would mis-place residual |
| Causality / covariant form | Relaxation must lift to a healthy, preferably second-order, covariant equation |
| Wave propagation | Residual sector must not push \(c_T\neq c\) or ghost modes |
| Derivation gap | \(\tau_0,p\) still parameters until fixed by action / microphysics |

---

## 4. TeVeS constraints (why not the memory fix)

| Constraint | Status |
|------------|--------|
| **GW170817** | \(|c_T/c-1|\lesssim 10^{-15}\); original TeVeS disformal / vector structure typically violates |
| Preferred-frame / vector modes | Solar System and binary pulsar bounds |
| Galaxy fits | Achievable with scalar sector |
| Cluster residual mass | Still incomplete in literature |
| Ghosts / instabilities | Corners of parameter space |

**Conclusion:** TeVeS constraints close it as the residual program’s lensing/memory solution. Memory must live in **single-metric residual kinetics** (N1/N2), not disformal vector packaging.

---

## 5. Consistency checklist for a viable \(\tau\)

1. \(\tau(x)\to 0\) fast enough that SS residual stays locked (\(Q_2\) estimate unchanged).  
2. \(\tau\) in disks short vs Hubble but long vs data cadence \(\Rightarrow\) quasi-static SPARC.  
3. \(\tau_0\) long enough that post-pericenter residual lags ICM on \(\sim 100\,\mathrm{Myr}\text{--}1\,\mathrm{Gyr}\).  
4. Covariant completion preserves \(c_T=c\) and kinetic positivity.  
5. No new preferred-frame vector.

---

## 6. Status

| Item | State |
|------|--------|
| Gated form \(\tau(x)\) | Written |
| Cassini safe under power-law gate | Plausible numerically |
| Merger-scale \(\tau_0\) | **Not derived** |
| Full covariant relaxation | **Open** |
| TeVeS as alternative | **Excluded** for this program |

---

## Bottom line

A gated residual timescale can in principle protect Cassini while allowing Gyr-scale lag in deep mergers; the algebra of the gate is easy, the **derivation of \(\tau_0\)** and the **covariant healthy form** are not. TeVeS remains ruled out by GW and vector constraints as the way to buy lensing offsets. Residual memory stays an in-house, single-metric research target.
