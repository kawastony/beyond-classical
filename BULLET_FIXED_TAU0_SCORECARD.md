# Fixed-τ₀ Residual Bullet Scorecard (Published Data Only)

Date: 2027-01-01

**Posture:** No raw ACIS reprocessing. Use published gas/lensing morphology, merger timescale, and published MOG/QUMOND claims.

---

## 1. Locked parameters (residual+memory)

| Parameter | Working value | Role |
|-----------|---------------|------|
| \(\tau_0\) | **0.8 Gyr** (order-unity with prior lag studies; natural scale \(\mathcal{R}/H\) much larger) | Memory time in gated residual |
| Gate | \(\tau(x)=\tau_0/(1+x^p)\), \(p\ge 1\) | Softens residual response at high mismatch |
| Metric | Single-metric: \(\Phi_{\rm lens}=\Phi_{\rm dyn}\) | Horndeski-safe shell |
| Residual proxy | \(\rho_{\rm res}\propto(1-C)\) (phase mismatch) | Coherence order parameter |

Duty cycle / coherence \(f\) and directed source \(S\) remain interpretive (faith–peace dictionary); they do not float in the Bullet morphology score.

---

## 2. Published Bullet facts (literature consensus)

| Observable | Published character |
|------------|---------------------|
| Redshift | \(z\simeq 0.296\) |
| Shock | Mach \(\sim 3\) bow shock; hottest known ICM class |
| Time since core passage | **\(\sim 0.1\text{--}0.2\,\mathrm{Gyr}\)** (often quoted \(\sim 0.15\,\mathrm{Gyr}\)) |
| Gas vs galaxies | **Clear spatial offset**: X-ray plasma lags; galaxies lead |
| Lensing mass peaks | **Track galaxies**, not the X-ray gas (Clowe, Bradač, Markevitch line of papers) |
| Interpretation in \(\Lambda\)CDM | Collisionless mass (DM) follows galaxies; collisional gas is stripped and lags |

Projected gas–galaxy / gas–lensing separations are of order **tens to \(\sim 10^2\,\mathrm{kpc}\)** depending on centroid definition (e.g. literature values around tens of arcseconds; \(\sim 47''\) scale appears in some gas-peak discussions, corresponding to substantial physical offset at this redshift).

---

## 3. Residual+memory morphology prediction (fixed \(\tau_0\))

**Mechanism:** Residual density is tied to phase mismatch. In a merger, baryons (gas) are displaced on a dynamical time \(t_{\rm merge}\sim 0.15\,\mathrm{Gyr}\). Memory with timescale \(\tau_0\) means the residual (lensing-effective) peak does **not** instantaneously follow the gas; it lags toward the previous potential minimum (near the galaxies / collisionless component).

**Lag estimate (order of magnitude):**

\[
\Delta r_{\rm lag} \sim v_{\rm rel}\,\tau_{\rm eff}\,,\qquad
\tau_{\rm eff} = \frac{\tau_0}{1+x^p}\,.
\]

With \(t_{\rm merge}\sim 0.15\,\mathrm{Gyr}\) and \(\tau_0 = 0.8\,\mathrm{Gyr}\):

- If the system is still in a high-mismatch regime (\(x\gtrsim 1\)), \(\tau_{\rm eff}\ll\tau_0\) and lag is modest.  
- If gate is only partially open, lag can reach **tens to \(\sim 10^2\,\mathrm{kpc}\)** for relative velocities of a few \(10^3\,\mathrm{km\,s^{-1}}\) — the same ballpark as the observed gas–galaxy offset scale.

**Morphology verdict (qualitative, fixed \(\tau_0\)):**

| Feature | Residual+memory expectation | Observation |
|---------|----------------------------|-------------|
| Lensing peak location | Preferentially near galaxies (memory of pre-merger potential) | Tracks galaxies |
| Gas peak location | Offset; residual does not fully co-move with stripped gas on \(t_{\rm merge}\ll\tau_0\) | Offset from galaxies |
| Instantaneous phantom (QUMOND) | Tracks current baryons more tightly | Less natural offset toward galaxies |

**Status:** Morphology is **compatible** at order of magnitude with fixed \(\tau_0\sim 0.8\,\mathrm{Gyr}\). This is not a precision fit; it is a viability check that memory can place lensing with galaxies while gas lags.

---

## 4. Amplitude honesty

Observed lensing mass in Bullet-like systems substantially exceeds stellar+gas mass within the same apertures (classic DM factor). Residual theory must eventually supply enough integrated residual density to match aperture masses.

| Check | Status |
|-------|--------|
| Order-of-magnitude residual amplitude from phase-mismatch alone | **Open / likely short** without additional nested leakage or environmental residual floor |
| Nested leakage \(W_L=1-(1-f)^L\) | Can boost effective residual if multiple shells contribute |
| Comparison to MOG | MOG uses \(\alpha\sim 9\) effective enhancement; residual must state an equivalent integrated boost honestly |

**Honest line:** Morphology (peak location) is the stronger current residual success; **amplitude** is not yet shown to match published aperture masses with the same locked parameters. Do not claim amplitude victory.

---

## 5. Side-by-side with MOG and QUMOND

| Axis | Residual+memory (fixed \(\tau_0\)) | QUMOND | MOG (STVG) |
|------|----------------------------------|--------|------------|
| Lensing vs gas offset | Memory lag toward galaxies | Instantaneous phantom tracks baryons — offset harder | Vector-scalar sector can track galaxies in published claims |
| Free scale | \(\tau_0\) (time) | \(a_0\) (acceleration) | \(\alpha,\mu\) (and scale dependence) |
| Cluster \(\mu\)/scale tension | N/A | Cluster missing-mass tension classic | Galaxy vs cluster \(\mu\) differs by \(\sim 10^2\) |
| Tensor speed | Restricted Horndeski shell | Relativistic completions constrained by GW170817 | Separate STVG analysis |
| Bullet literature | This scorecard (order-of-magnitude) | Often struggles without extra fields | Published baryon-only claims exist |

---

## 6. Scorecard summary

| Test | Result |
|------|--------|
| Fixed \(\tau_0\) morphology (peaks with galaxies, gas offset) | **Pass (order of magnitude)** |
| Merger timescale vs \(\tau_0\) | Compatible (\(t_{\rm merge}\ll\tau_0\) allows lag) |
| Amplitude = published aperture mass | **Not demonstrated** — open |
| Head-to-head precision with MOG on same maps | Requires shared published \(\kappa\)/gas grids; not completed here |
| Dependence on ACIS CTI plumbing | **None** — published products only |

---

## 7. Next ranked steps (physics, not hardware)

1. Tabulate numerical published offsets (kpc) from Clowe/Bradač centroid papers for main and bullet components; convert lag formula to predicted \(\Delta r\) with one velocity prior.  
2. State an explicit residual amplitude budget (nested \(L\), floor \(\rho_{\rm res}\)) needed to match a published \(M(<250\,\mathrm{kpc})\).  
3. Repeat morphology check on one more dissociative merger (e.g. Musket Ball) with the **same** locked \(\tau_0\).

**Bottom line:** With \(\tau_0\) fixed and only published Bullet facts, residual memory **survives the morphology test** at order of magnitude and **does not yet claim amplitude**. That is the correct honest status before any further formal elaboration of faith–peace eigenvalue selectivity.
