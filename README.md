# Gravity and Negativity Bounds

Numerical notebooks for the projective and non-projective bounds discussed in "Sampling the Graviton Pole and Deprojecting the Swampland"
arXiv: 2604.15235.

## Notebooks

- `fix-a.ipynb`: fixed-a equations, non-projective `k2` and `(k2,g2)` bounds, projective `g2/k2` bounds, spectra, and region plots.
- `fix-t.ipynb`: fixed-t projective slice with `k2 = 1` and `rho >= 0`, used to scan the lower bound on `g2`.

## Requirements

```bash
pip install numpy scipy matplotlib joblib
```

The linear programs require MOSEK Fusion (`mosek.fusion`) and a valid MOSEK license, which is free for researcher upon requesting

## Current Numerical Summary

- Fixed-a projective runs give a stable d = 5 value around `g2/k2 ~= -31` to `-32`, depending on truncation.
- Fixed-t projective d = 6 scans give certified values around `g2_min ~= -9.58` for the stored `NN = 20`, `nn = 200` runs; larger `jj` rows may be candidates if MOSEK does not certify them.
- Non-projective fixed-a runs use the box `0 <= rho <= 2` and include scans of `k2_max`, fixed-`k2` lower/upper `g2` boundaries, and spectra at selected boundary points.

Treat only rows with certified MOSEK status as quoted bounds. Rows with `Unknown`, `Certificate`, or other non-optimal statuses are diagnostics or candidates.

## Reproducing

Open `fix-a.ipynb` and run the solver cell followed by the result workflow cells for:

- non-projective `k2_max` and spectrum;
- non-projective lower/upper boundary in `(k2,g2)`;
- projective minimum `g2/k2` and spectrum;
- projective region in `(g2/k2,g3/k2)`.

Open `fix-t.ipynb` and run the solver cell followed by the scan cell over `NN_list`, `nn_list`, and `jj_list`.

## Citation

If you use this code or numerical data, please cite the paper:

arXiv: 2604.15235.
