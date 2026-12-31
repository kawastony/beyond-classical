# Bullet Real-Data Attempt: What Was Retrieved and What Was Tested

Date: 2026-12-31

---

## 1. Data retrieval status

### Successfully downloaded (real public products)

| File | Size | Source |
|------|------|--------|
| `chandra_xray_jpg` | \(\sim 0.10\,\mathrm{MB}\) | Chandra public X-ray image |
| `chandra_composite_jpg` | \(\sim 0.48\,\mathrm{MB}\) | Chandra composite |
| `chandra_labeled` | \(\sim 0.48\,\mathrm{MB}\) | Chandra labeled/scale image |

These are **real** 1E 0657-56 public images (orientation / morphology), not Astropy placeholders.

### Not retrieved in this session

| Product | Why |
|---------|-----|
| Science-grade Chandra event files (ObsIDs 4984–…) | Requires CDA / CIAO bulk download pipeline |
| Clowe/Bradač \(\kappa\) FITS grids | Not a single stable public URL; often shear catalogs or supplements |
| MOG predicted \(\kappa\) grid | Not released as plug-and-play FITS |

**Pixel-by-pixel L2 residual norms against observed \(\kappa\) were therefore not run.**

---

## 2. Tests that *were* run (literature-constrained)

### Test 1 — Morphology / offset at published merger age

- Published time since core passage: \(\sim 0.1\text{--}0.2\,\mathrm{Gyr}\) (use \(0.15\))
- Fixed \(\tau_0 = 0.8\,\mathrm{Gyr}\)
- Memory: \(m = e^{-t/\tau_0} \approx 0.83\)
- Observed gas–galaxy offset scale: \(\sim 200\,\mathrm{kpc}\)
- Residual-weighted offset from gas if memory tracks galaxies: \(\sim 166\,\mathrm{kpc}\)

**Result:** Offset scale **passes** order-of-magnitude morphology test with fixed \(\tau_0\).

### Test 2 — Amplitude budget

| \(\chi\) | Effective / baryon | vs need \(\sim 7\text{--}9\) |
|---------|-------------------|---------------------------|
| 2 | 3 | short \(\times 2.7\) |
| 3 | 4 | short \(\times 2\) |
| 8 | 9 | matches |

**Result:** Nested-leakage \(\chi\sim 2\text{--}3\) **fails** amplitude. MOG’s \(\alpha\sim 9\) is a different amplitude mechanism (enhanced \(G\) on baryons).

### Test 3 — MOG temperature claim

- \(T_{\mathrm{obs}} \sim 14.8\,\mathrm{keV}\)
- MOG prediction \(15.5 \pm 3.9\,\mathrm{keV}\) (Brownstein & Moffat 2007)

**Result:** MOG \(T\) consistent within errors. Residual program has **no** independent \(T\) prediction yet.

### Test 4 — Freedom count

- Residual: \(\tau_0\) cosmologically motivated; \(\chi\) from nesting; M/L nuisance
- MOG: \(\alpha\), \(\mu\) (scale-dependent in literature), King/\(\beta\) gas model, mass split

Neither is zero-parameter. Residual’s morphological claim is cleaner **if** \(\tau_0\) stays fixed and amplitude is solved separately.

---

## 3. Honest scorecard

| Metric | Residual+memory | MOG (published) | This session |
|--------|-----------------|-----------------|--------------|
| Peak on galaxies | Plausible (\(m\sim 0.83\)) | Claimed | Not proven on our \(\kappa\) grid |
| Offset \(O(100\,\mathrm{kpc})\) | Yes | Claims \(\Sigma\)–\(\kappa\) offset | Literature both |
| Amplitude \(\sim 7\text{--}9\) | **Short** at \(\chi=2\text{--}3\) | Claimed via \(\alpha\sim 9\) | Residual open |
| Pixel L2 on real \(\kappa\) | **Not run** | **Not reimplemented** | Data-blocked |
| Placeholder L2 | Invalid | Invalid | Discarded |
| Public Chandra images | Retrieved | n/a | OK |

---

## 4. Bottom line

- **Got:** real Chandra public images of the Bullet; literature-constrained morphology and amplitude tests.
- **Did not get:** science-grade \(\kappa\) FITS or full event-file reduction — so **no valid pixel L2 head-to-head**.
- **Morphology:** fixed \(\tau_0\) remains viable at published \(t\sim 0.15\,\mathrm{Gyr}\).
- **Amplitude:** still the open residual problem relative to MOG’s claimed enhanced-\(G\) path.
- **Next for a real decisive test:** CDA event files + published shear/\(\kappa\) products on one WCS; then invariant metrics and (only then) residual norms.
