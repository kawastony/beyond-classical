# Chandra X-ray Observations, MOG Parameters, and Placeholder Data Clarity

Date: 2026-12-31

---

## 1. Placeholder data issue (clarified again)

| Claimed product | Actual file | Size / content |
|-----------------|-------------|----------------|
| Bullet \(\kappa\) map | Astropy `tb.fits` | 8.6 KB, 2-row test table |
| Bullet X-ray gas | Astropy `blank.fits` | 5.8 KB, 1×1 NaN |

**These are not scientific maps of 1E 0657-56.** Any L2 residual, peak offset, or “PASSED vs MOG” scorecard built from them is invalid. That issue is closed: do not cite those numbers as Bullet results.

---

## 2. Chandra X-ray observations of the Bullet Cluster

### Target

- Name: **1E 0657-56** (also 1ES 0657-55.8, Bullet Cluster)
- Redshift: \(z \approx 0.296\)
- J2000: RA \(\sim 06^{\mathrm{h}}58^{\mathrm{m}}\), Dec \(\sim -55^\circ 57'\)

### Key observational facts (Markevitch et al.)

| Quantity | Value |
|----------|--------|
| Early ACIS-I exposure (2000) | \(\sim 24\,\mathrm{ks}\) useful |
| Deep campaign total | **\(\sim 500\,\mathrm{ks}\)** |
| Mean temperature | \(\sim 14\text{--}15\,\mathrm{keV}\) (hottest gas \(>20\,\mathrm{keV}\) in merger regions) |
| Bow shock Mach number | \(M \approx 3.0 \pm 0.4\) |
| Bullet relative speed | \(\sim 3000\text{--}4700\,\mathrm{km\,s^{-1}}\) |
| Time since core passage | \(\sim 0.1\text{--}0.2\,\mathrm{Gyr}\) (gas dynamics) |

### What Chandra delivers

- Surface brightness / projected gas density (ICM dominates baryons)
- Temperature structure and shock jump conditions
- Spatial offset between **X-ray gas** and **galaxies / lensing peaks**

### How to get the data

- Chandra Data Archive (CDA)
- Tool: `download_chandra_obsid` (CIAO)
- Relevant ObsID families cited in literature: **4984–4986, 5355–5358, 5361** (and related deep exposures)
- Products: event files (`evt2`), exposure maps, not a single turnkey deprojected 3D density cube — reduction still required (point-source masking, background, projection)

Public **images** and press products exist; **science-grade** surface-density work still needs pipeline reduction or published derived maps from Markevitch / Clowe / Bradač teams.

---

## 3. MOG / STVG theory parameters

### Weak-field acceleration law

\[
g_{\mathrm{MOG}}(r) = \frac{G_N M}{r^2}\Bigl[1 + \alpha - \alpha e^{-\mu r}(1 + \mu r)\Bigr]
\]

- \(\alpha\): dimensionless enhancement of effective \(G\) at large distance
- \(\mu\): inverse Yukawa range of the vector field

### Published parameter regimes

| Context | \(\alpha\) | \(\mu\) |
|---------|-----------|--------|
| Galaxy rotation curves (Moffat & Rahvar 2013) | \(8.89 \pm 0.34\) | \(0.042 \pm 0.004\,\mathrm{kpc}^{-1}\) (\(\mu^{-1}\sim 25\,\mathrm{kpc}\)) |
| X-COP / cluster-scale (recent Moffat) | \(\sim 9.11\) | \(\sim 0.196\,\mathrm{Mpc}^{-1}\) (\(\mu^{-1}\sim 5.1\,\mathrm{Mpc}\)) |
| Brownstein & Moffat 2007 Bullet | MOG kernel + baryon fractions; isothermal \(T\) prediction \(\sim 15.5\,\mathrm{keV}\) vs observed \(\sim 14.8\,\mathrm{keV}\) |

**Note:** Galaxy-scale and cluster-scale \(\mu\) values in the literature are **not the same** order of magnitude. That scale-dependence is part of how STVG is applied in practice and is a point of theoretical discussion.

### Bullet-specific MOG claim (Brownstein & Moffat 2007)

- Fits 2D convergence without non-baryonic DM
- Accounts for reported \(\Sigma\)–\(\kappa\) spatial offset
- Average mass fraction in their MOG decomposition: \(\sim 83\%\) ICM gas, \(\sim 17\%\) galaxies
- Main-cluster temperature prediction consistent with X-ray within errors

This is the literature baseline for any residual-vs-MOG comparison — not a pixel grid from Astropy test files.

---

## 4. Implications for the residual program

| Item | Status |
|------|--------|
| Placeholder “PASSED” scorecard | **Discard** |
| Chandra gas morphology | Real; bow shock + gas–galaxy offset are established |
| Time since pericenter (gas) | \(\sim 0.1\text{--}0.2\,\mathrm{Gyr}\) — relevant to \(\tau_0\sim 0.8\,\mathrm{Gyr}\) memory (still substantial residual weight) |
| MOG parameters | \(\alpha\sim 9\), \(\mu\) scale-dependent; vector Yukawa ontology differs from residual memory |
| Fair comparison | Same baryon maps + published MOG morphology claims / re-implemented kernel |

---

## Bottom line

1. **Placeholder issue:** closed — those FITS are not Bullet data.  
2. **Chandra:** deep \(\sim 500\,\mathrm{ks}\) view of a Mach \(\sim 3\) bow shock and clear gas–galaxy separation; ObsIDs via CDA.  
3. **MOG:** \(\alpha\sim 9\), Yukawa \(\mu\) with galaxy vs cluster scale tension in published fits; Bullet claim rests on Brownstein & Moffat 2007-style baryon-only \(\kappa\) fits.  
4. Residual+memory still needs **real** gas + lensing products before any decisive L2 or peak-tracking claim.
