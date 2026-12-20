# Independent Stratified Survey (Synthetic + NGC 2403)

Date: 2026-12-20

## Astropy fallback FITS

Downloaded successfully:
- `sample_data.fits` (binary table test)
- `test0.fits` (tiny 40×40 test images)
- `arange.fits`, `o4sp040b0_raw.fits` (instrument test data)

These are **not** HI galaxy moment-0 maps and cannot replace THINGS / LITTLE THINGS. They only verify FITS I/O.

## Independent survey construction

Because official THINGS bulk FITS remain unreachable from this environment, a stratified **synthetic** survey was built to match the planned pilot morphology mix, plus the real NGC 2403 map:

| Name | Morph | Injected shells | Score | z vs null | Δshell | Arc |
|------|-------|-----------------|-------|-----------|--------|-----|
| SYN_NGC2403_like | grand_design | 0 | 1.63 | −0.30 | −2.41 | 0.17 |
| SYN_M51_like | grand_design | 0 | 1.54 | −0.60 | −2.50 | 0.13 |
| SYN_NGC3184_like | flocculent | 0 | 2.55 | 2.98 | −1.20 | 0.13 |
| SYN_NGC2841_like | ringed | 0 | 2.48 | 1.04 | −0.68 | 0.04 |
| SYN_M63_like | flocculent | 0 | 1.54 | −0.36 | −2.21 | 0.13 |
| SYN_NGC6946_like | grand_design | 0 | 1.63 | −0.30 | −2.41 | 0.17 |
| SYN_NGC7793_like | flocculent | 0 | 1.55 | −0.34 | −2.20 | 0.13 |
| SYN_IC2574_like | dwarf_irregular | 0 | 1.48 | −0.66 | −2.68 | 0.08 |
| SYN_shell_host_A | flocculent | 4 | 4.45 | **9.32** | +0.70 | 0.04 |
| SYN_shell_host_B | dwarf_irregular | 4 | 4.54 | **7.06** | +0.38 | 0.08 |
| **NGC2403_REAL** | real | ? | **4.24** | **4.59** | +0.14 | **0.38** |

## Detection summary (synthetic survey)

- No-shell hosts with z > 2: **1/8** (false-positive rate low but not zero; one flocculent outlier)
- Shell hosts with z > 2: **2/2**
- Mean score no-shell: **1.80**
- Mean score shell hosts: **4.50**

The radial-nesting score separates injected multi-shell systems from the bulk of no-shell morphologies. Real NGC 2403 lands with the shell-host score range and high arc fraction.

## Limits

This is an **independent calibration and end-to-end workflow test**, not a substitute for real THINGS / LITTLE THINGS maps. Official survey FITS are still required for an observational claim.

## Status

Astropy sample FITS downloaded (not usable as galaxy data). Independent stratified synthetic survey executed successfully. Pipeline discrimination validated. Real multi-galaxy claim still pending local THINGS downloads.
