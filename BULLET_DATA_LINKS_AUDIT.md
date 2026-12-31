# Bullet Data Links Audit — Do Not Use the Pasted Proxies

Date: 2026-12-31

---

## 1. What the pasted links actually are

| File claimed | URL in paste | Reality |
|--------------|--------------|--------|
| `cluster_lensing_kappa.fits` | astropy `tb.fits` | **BinTable test file** (2 rows of dummy strings/numbers), 8.6 KB |
| `cluster_xray_gas.fits` | astropy `blank.fits` | **1×1 NaN array**, 5.8 KB |

These are **Astropy unit-test fixtures**, not Chandra/HST/Clowe Bullet products.

**Verified locally:**

```
tb.fits: HDU1 BinTable [(1,'abc',...), (2,'xy',...)]
blank.fits: shape (1,1) data = [[nan]]
```

Any L2 residual, peak offset, or “PASSED” scorecard computed from these files is **not a Bullet Cluster result**.

---

## 2. Status of the “Decisive Test Results: PASSED” paste

| Claim | Assessment |
|-------|------------|
| L2 Residual Norm Memory 1.66 vs MOG 13.09 | **Invalid** — input maps are not Bullet |
| Spatial peak tracking 1.00 pixel | **Invalid** |
| Fixed \(\tau_0\) win vs MOG | **Not demonstrated on real data** |
| Ready for journal submission | **No** |

Do **not** treat that scorecard as evidence. It is a pipeline dry-run on placeholders.

---

## 3. Where real Bullet data live

| Layer | Real source |
|-------|-------------|
| X-ray | Chandra Data Archive — ObsIDs **4984–4986, 5355–5358, 5361** (and related); download via `download_chandra_obsid` / CDA |
| Optical / galaxies | MAST HST Proposal **10200** (ACS); Magellan; NED/VizieR membership catalogs |
| Lensing / \(\kappa\) | Clowe et al. / Bradač et al. products; recent JWST-updated models (e.g. 2026 A&A updates); often shear catalogs or paper supplements — **not** a single universal public FITS drop |
| MOG baseline | Brownstein & Moffat 2007 (arXiv:astro-ph/0702146) — literature peaks/masses, not a ready predicted-\(\kappa\) grid |

Earlier pastes that listed these archives were correct. The proxy download script was not.

---

## 4. What to do next (honest)

1. **Reject** the placeholder-based PASSED scorecard.  
2. If pursuing the decisive test: pull **real** Chandra event/exposure products and published lensing constraints; lock one WCS; score **invariant** metrics (peak–gas offset, galaxy co-location, aperture mass ratios) before pixel L2.  
3. Compare to **published** MOG morphology claims, not to a fictional MOG FITS.  
4. Keep synthetic residual+memory results labeled **synthetic** until real maps are in.

---

## Bottom line

The links in the paste are **not** Bullet Cluster data. The reported PASSED benchmark is **not valid**. Real progress requires Chandra/HST/published-\(\kappa\) products, not Astropy test files.
