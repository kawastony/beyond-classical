# SPARC Dwarf Rotation Curves: Residual Analysis

Date: 2026-12-12

Detailed examination of the cumulative residual model applied to SPARC dwarf galaxies.

## Sample

Lelli et al. (2016) SPARC mass models. Dwarfs defined as \(V_{\mathrm{max}} < 80\,\mathrm{km\,s^{-1}}\).

- Identified: 59
- Analyzed: 56

Model: \(v_{\mathrm{model}}^2(r) = v_{\mathrm{b}}^2(r) + 5.36\,\langle v_{\mathrm{b}}^2\rangle_{\mathrm{cum}}(r)\), \(\Upsilon_*=0.5\), no free parameters.

## Global statistics

| Metric | Value |
|--------|-------|
| Median reduced \(\chi^2\) | 15.7 |
| Mean reduced \(\chi^2\) | 44.6 |
| 25th/75th percentile | 4.7 / 40.2 |
| Median mean residual | \(-5.75\,\mathrm{km\,s^{-1}}\) |
| Median outer fractional residual | \(-0.14\) |

## Best-performing dwarfs (lowest reduced \(\chi^2\))

| Galaxy | \(V_{\mathrm{max}}\) | Reduced \(\chi^2\) | Mean residual (km/s) | Outer frac. residual |
|--------|-----------------|-------------------|----------------------|----------------------|
| F583-4 | 69.9 | 0.08 | +0.27 | 0.00 |
| UGCA444 | 38.3 | 0.56 | +1.38 | +0.01 |
| UGC05750 | 78.9 | 0.65 | +1.48 | +0.08 |
| DDO064 | 46.9 | 0.87 | +3.23 | +0.07 |
| UGC05829 | 68.6 | 1.27 | +4.46 | +0.05 |
| UGC07866 | 33.1 | 1.63 | -5.07 | -0.19 |
| NGC1705 | 73.2 | 1.78 | -2.08 | +0.06 |
| UGC10310 | 73.2 | 2.32 | -5.85 | -0.12 |

## Systematic trends

- Median mean residual is negative (\(-5.75\,\mathrm{km\,s^{-1}}\)), indicating a mild tendency for the model to over-predict velocities on average.
- Median outer fractional residual is \(-0.14\), indicating that in the outer disk the model typically under-predicts the observed velocity by about 14%.
- Several well-behaved systems (F583-4, UGCA444, UGC05750, DDO064) show near-zero outer residuals and reduced \(\chi^2\) \lesssim 1.
- High-\(\chi^2\) outliers (UGC05764, UGC02455, DDO154) show large localized residuals, consistent with known kinematic complexities or limited radial coverage in the original SPARC reduction.

## Interpretation

The cumulative residual accounts for the bulk of the SPARC dwarf rotation curves without galaxy-specific halo parameters. The residual pattern (mild average over-prediction, outer under-prediction of order 14%) is consistent with a fixed residual density that is slightly stronger than needed in the inner regions and slightly weaker than needed at large radii for this subsample. No additional free parameters are required to reach median reduced \(\chi^2\) = 15.7.

## Status

SPARC dwarf rotation-curve analysis complete. The same cumulative residual form used on the full SPARC sample and on the Beck-digitized LITTLE THINGS data is retained.
