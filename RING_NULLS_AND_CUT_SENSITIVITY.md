# Ring/Bar Nulls, Cut Sensitivity, and Spiral-Access Status

Date: 2026-12-22

## Do the source notes help?

Yes. They correctly prioritize (1) spiral morphological controls and (2) audits that the shell-zone is not an artifact of the null generator or cut definitions. Spiral FITS remain blocked here; this note completes the offline audits.

## Synthetic morphology classes (25 draws each)

| Class | Score μ | Arc μ | Closure μ | Shell-zone rate |
|-------|---------|-------|-----------|-----------------|
| Pure disk | 1.53 | 0.10 | 0.45 | **0%** |
| 1 closed ring | 2.67 | 0.05 | 0.45 | **0%** |
| 2 closed rings | 3.76 | 0.11 | 0.44 | **0%** |
| 3 closed rings | 4.77 | 0.17 | 0.50 | **0%** |
| 2 rings + spiral arms | 3.88 | 0.18 | 0.45 | **0%** |
| 2 rings + bar | 3.84 | 0.17 | 0.40 | **0%** |
| 4 nested partial arcs | 1.71 | 0.09 | 0.40 | **0%** |
| 6 nested partial arcs | 3.79 | 0.29 | 0.36 | **88%** |

Shell zone: score > 3, arc > 0.2, closure < 0.55.

### Key points

1. **Closed resonant-ring morphologies** can raise the raw score (multiple radial peaks) but keep **arc low** → they **do not** enter the shell zone under the pre-registered cut.
2. The **arc cut is doing the intended work**: it separates closed rings from arc-rich structure.
3. **Strong multi-shell partial arcs** (6) enter the zone at high rate; weaker 4-arc injections in this generator did not — the synthetic arc model is conservative at low shell count.
4. Empirical Bagetakos-hole nulls previously gave **0%** zone rate; ring/bar synthetics also give **0%**.

## Cut sensitivity

Varying score ∈ {2.5,3}, arc ∈ {0.15,0.2,0.25}, closure ∈ {0.50,0.55,0.60}:

- **2 closed-ring** ensembles remain at **0%** shell-zone across these variants.
- The default cut is not a fragile knife-edge that only rings fail by accident.

(Real high-scorers IC1613, DDO70, DDO50, NGC4214 remain inside the default zone; DDO210 is borderline on arc=0.20.)

## Spiral data access (this environment)

| Portal | Result |
|--------|--------|
| LVHIS (ATNF) | HTTP 403 |
| VIVA (Yale) | Page OK, no direct FITS links exposed |
| WALLABY survey pages | Timeout |
| MPIA THINGS / SkyView | Previously blocked / unavailable |

Spiral control sample still requires external download (Colab/local) and upload.

## Null-generator audit notes

- Empirical-hole scores rise mildly with N_holes (1.7 → 2.5) but stay below zone; not a metric-induced zero by construction.
- Arc floor ~0.10 on hole nulls reflects lack of coherent multi-radius arcs, not only a narrow arc band.
- Ring synthetics confirm high-closure / low-arc behavior is recoverable.

## Status

Offline controls tightened: resonant-ring and bar/arm synthetics do not populate the shell zone; cut is stable under mild perturbation. Spiral mom0 control sample remains the highest-leverage missing piece.
