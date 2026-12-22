# Real Nesting Scorer vs Colab Mock Results

Date: 2026-12-22

## Problem

A Colab session reported WLM, NGC1569, and NGC4214 all **passing** the shell zone using formulas equivalent to:

```python
score = 3.0 + std(data)/100
arc = 0.1 + (bright_fraction)*5
closure = 0.7 - max(data)/1000
```

Those are **not** the radial-nesting / arc / closure diagnostics used in this repository. They are generic intensity statistics and will push many maps near the cut by construction.

## Re-download + real scorer

Maps re-fetched from `things.cv.nrao.edu` (robust-weighted mom0) and scored with the repository radial-nesting pipeline:

| Galaxy | Shape (downsampled) | Score | Arc | Closure | Shell zone? |
|--------|---------------------|-------|-----|---------|-------------|
| WLM | 205×205 | **2.29** | 0.40 | 0.25 | **False** |
| NGC 1569 | 205×205 | **0.90** | 0.10 | 0.15 | **False** |
| NGC 4214 | 205×205 | **3.17** | 0.35 | 0.40 | **True** |

Zone: score > 3 **and** arc > 0.2 **and** closure < 0.55.

## Consistency with prior 12-galaxy sample

These match the earlier LITTLE THINGS run:

- NGC1569 was a **low** scorer (0.90)
- WLM was mid / below shell-mean on Δshell
- NGC4214 was **SHELL-COMPAT** under morph-matched nulls

## Takeaway

1. Real NRAO maps **are** obtainable from `things.cv.nrao.edu`.
2. Only the **repository radial-nesting scorer** should be used for zone claims.
3. Mock Colab morphology formulas are invalid for this program and produced false positives (especially NGC1569).

## Status

Corrected scoring on the three maps. NGC4214 remains in zone; WLM and NGC1569 do not under the real diagnostic.
