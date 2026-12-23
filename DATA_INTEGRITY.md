# Data Integrity Note

Date: 2026-12-23

## Status freeze

**LITTLE THINGS dwarf kinematic comparison is pending acquisition of authentic XMOM1 velocity fields.**

No dwarf residual metrics are reported from placeholder files. No mock-scorer morphology tables are accepted as evidence.

## What was identified and excluded

### 1. Placeholder FITS mislabeled as mom1
Files ~6–8 KB from `astropy` test data (`tb.fits`, `blank.fits`) were saved under names such as `DDO50_MOM1.fits`. These are **not** velocity fields.

### 2. Mock morphology scorer
Colab tables using:
```python
score = 3.0 + std(data)/100
arc = 0.1 + bright_fraction * 5
closure = 0.7 - max(data)/1000
```
are **invalid** for this program. Canonical metrics are radial-nesting score, arc, closure, m2, continuity (see `ARM_COHERENCE_TIGHTENING.md`, `BENCHMARK_LITTLE_THINGS_12.md`).

### Known contamination examples (real scorer)
| Galaxy | Mock zone | Real zone |
|--------|-----------|-----------|
| NGC1569 | True | **False** (score 0.90) |
| WLM | True | **False** (score 2.29) |

## mom1 authentication policy

Before any kinematic metric is computed, a candidate FITS must **PASS** all of:

| Check | Rule |
|-------|------|
| Size | ≥ 100 KB (real maps are multi-MB) |
| Structure | 2D image HDU with side ≥ 64 |
| Finite pixels | ≥ 100 |
| Non-constant | std > 0 |
| Value span | plausible for km/s or m/s velocity field |
| Optional | BUNIT contains velocity-like unit |

**PASS** → `PASS:likely_real_mom1`  
**FAIL** → reject; do not score

### Validation results (this environment)
| File | Result |
|------|--------|
| NGC2403_MOM1.fits (THINGS) | PASS (16.8 MB, 2048²) |
| NGC4736_MOM1.fits (THINGS) | PASS (4.2 MB, 1024²) |
| astropy placeholders | FAIL (too_small) |

## Canonical morphology scorer

Only the repository radial-nesting pipeline is authoritative:
- intensity-weighted center
- ridge occupancy vs radius
- score = peaks + 2·arc + 0.3·sharpness
- zone = score>3 & arc>0.2 & closure<0.55
- tight class = zone & m2<0.25 & continuity<0.35

Every published table should record scorer identity and date.

## Acquisition still required

Real LITTLE THINGS products for:
- DDO50 XMOM1
- DDO70 XMOM1
- NGC4214 XMOM1

Portal: https://science.nrao.edu/science/surveys/littlethings/data  
Direct `things.cv.nrao.edu` paths currently 404.

Routes: manual portal download, author contact, NRAO support, alternate mirrors.

## Bottom line

Pipeline hardened against fake inputs. Kinematic claim for tight dwarfs remains **frozen** until authenticated XMOM1 files are present and validated.
