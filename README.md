# Photon cost of distinguishing optical modes from intensity images at fixed fractional Fourier angles

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24753545.svg)](https://doi.org/10.5281/zenodo.24753545)

Author: Habib Hamam.

Code and data for the article *Photon cost of distinguishing optical modes from intensity images at fixed fractional Fourier angles*.

Intensity images recorded after fractional Fourier transforms (propagation planes or homodyne phases) are used to identify the transverse mode of a beam. The article considers two orthogonal modes in the span of the first D Hermite–Gaussian functions, nominated after a set of K measurement angles has been fixed, and proves bounds on the number of detected photons the optimal test needs. This repository contains the notebook that checks every inequality of the proofs on explicit constructions, searches for hard pairs of modes, and produces the tables and figures.

## Contents

| Path | Content |
|---|---|
| `Fixed_Angle_Mode_Discrimination.ipynb` | Notebook that reproduces every number, table and figure of the article |
| `data/two_lobe_sweep.json` | Hardest pairs found for D = 24, 48, 72, 96, K = 4, 6, 8, 12, 16, jittered and golden angle sets: two-mode, round two-lobe and elongated two-lobe families |
| `data/explicit_construction.json` | Explicit lower-bound pair: computed tail mass and total variation against the analytic bounds |
| `data/growth_rate_vs_gap.json`, `data/scaling_fits.json` | Fitted growth rates of the photon budget with D, against K and against the largest angular gap |
| `data/K_equals_D_benchmark.json` | D equally spaced angles: smallest mean affinity deficit over optimized orthogonal pairs |
| `data/adaptive_angle.json` | One angle chosen after the pair is known: hard pairs and optimized general pairs |
| `data/blur_resolution.json` | Gaussian blur and pixel integration: explicit pair at all angles and at D equally spaced angles |
| `data/strengthened_bound.json` | Explicit pair with the larger displacement a² = 12D/25: affinity deficits against the bound 48 exp(−6L/25), and both certified photon bounds |
| `data/randomized_menus.json` | Private random menus (D = 96, N = 100): mean Bayes-error bounds, Monte Carlo estimates, fixed-menu and pair-informed benchmarks |
| `figures/photon_budget_vs_D.pdf` | Photon lower bounds against D (Fig. 1 of the article) |
| `figures/growth_rate_vs_gap.pdf` | Growth rate against the largest-gap parameter sin(g/2) (Fig. 2 of the article) |
| `figures/photon_bound_vs_L.pdf` | Certified and computed photon bounds against L = D sin(g/2) (Fig. 3 of the article) |
| `figures/randomized_menus.pdf` | Bayes error against the number of angles for private random menus (Fig. 4 of the article) |

## What the notebook does

1. Builds the Hermite basis and the rotated intensity densities, and checks orthonormality and the exact alias of equally spaced angles.
2. Searches, for each dimension D and angle set, for the hardest pair in three families and records the photon lower bound 0.830/B, where B is the mean Bhattacharyya rate.
3. Fits the exponential growth of the photon budget with D and its dependence on K and on the largest angular gap.
4. Builds the explicit pair of the lower-bound theorem from the Bargmann recurrence and checks its tail mass and total variation against the analytic bounds.
5. Verifies the exact angular-sampling identity at K = D and searches for the worst pair at D equally spaced angles.
6. Recomputes the smallest rate in extended precision and confirms selected photon budgets by Monte Carlo simulation of the likelihood-ratio test.
7. Evaluates a single angle chosen after the pair is known, and the effect of Gaussian blur and pixel integration.
8. Checks the strengthened lower bound on the explicit pair with the larger displacement and compares the certified bounds with the optimized pairs.
9. Simulates private random menus of K angles and compares them with a fixed menu and with a single pair-informed angle.

## Running it

Requirements: Python 3 with NumPy, SciPy and Matplotlib (tested with Python 3.13.18, NumPy 2.5.3, SciPy 1.18.1).

- Default: the optimization results are read from `data/two_lobe_sweep.json`; the whole notebook runs in about fifteen minutes on two CPU cores.
- `RECOMPUTE_SWEEP = True`: reruns the full search, about twenty minutes more.

Results are written to `./outputs` (or to Google Drive when run in Colab).

## Citation

Archived release: H. Hamam, *Photon cost of distinguishing optical modes from intensity images at fixed fractional Fourier angles: code and data*, version v1.1.0, Zenodo (2026), https://doi.org/10.5281/zenodo.24757901. All versions: https://doi.org/10.5281/zenodo.24753545.

## License

MIT. See `LICENSE`.
