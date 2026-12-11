# bspmgp

<p>
  <a href="https://arxiv.org/abs/2612.11689"><img alt="arXiv 2612.11689" src="https://img.shields.io/badge/arXiv-2612.11689-b31b1b.svg"></a>
  <a href="https://doi.org/10.5281/zenodo.24948044"><img alt="DOI 10.5281/zenodo.24948044" src="https://zenodo.org/badge/DOI/10.5281/zenodo.24948044.svg"></a>
  <a href="LICENSE.md"><img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-blue.svg"></a>
  <a href="https://www.kaggle.com/code/m2laborg/sb-bpp-prediction-intervals-for-spatial-fields"><img alt="Run it on Kaggle" src="https://img.shields.io/badge/Kaggle-Run%20it%20on%20Kaggle-20BEFF.svg"></a>
</p>

R package for **Spatial-Block Bagged Predictive Posteriors (SB-BPP)**, an MCMC-free method for
predictive uncertainty in nonstationary, non-Gaussian spatial fields.

The package accompanies the paper

> Mesquita, M. d. S. (2026). *Spatial-Block Bagged Predictive Posteriors for Non-Gaussian
> Environmental Fields.* arXiv preprint arXiv:2612.11689 [stat.ME].
> https://doi.org/10.48550/arXiv.2612.11689

The name `bspmgp` comes from the method's earlier working name, Bagged Spatial-Partition
Martingale Posteriors. The method in the paper is called SB-BPP.

## What it does

1. **Spatial GEB partitioning.** A greedy empirical-Bayes binary tree splits the domain with
   closed-form Normal-Inverse-Gamma marginal likelihoods, and scores each boundary for a
   discontinuity.
2. **Local estimation.** Within each cell: a Wendland basis trend by penalised least squares,
   and a Matérn-3/2 Vecchia/NNGP residual layer.
3. **Spatial-block bagging.** Exp(1) block weights give joint predictive draws, intervals and
   exceedance probabilities.

The package is written in base R and imports only `stats`.

## Installation

```r
# install.packages("remotes")
remotes::install_github("M2LabOrg/bspmgp")
```

## Example

```r
library(bspmgp)
set.seed(42)
n <- 240L
coords <- cbind(runif(n), runif(n))
reg <- ifelse(coords[, 1] <= 0.5, 1L, 2L)
y <- ifelse(reg == 1L, 1.5 + 0.5 * coords[, 2], -1.2 - 0.5 * coords[, 1]) +
  rnorm(n, sd = 0.4)
fit <- fit_bsp_mgp(coords, y, B = 20L, n_knots_1d = 2L, n_blocks_1d = 4L,
                   min_leaf = 60L, max_depth = 2L, m_nn = 8L)
pred <- predict_bsp_mgp(fit, cbind(c(0.25, 0.75), c(0.5, 0.5)), m_te = 4L)
pred$mean
```

## Run it on Kaggle

A public notebook applies SB-BPP to a simulated non-Gaussian spatial field and measures the
coverage of the prediction intervals on held-out data over 50 data sets:
[Run it on Kaggle](https://www.kaggle.com/code/m2laborg/sb-bpp-prediction-intervals-for-spatial-fields).

## Tests

```r
testthat::test_local()
```

The suite includes a parity test against the C++17 simulation engine used in the paper
(fixtures in `inst/extdata/`).

## Paper materials

The manuscript, the C++17 simulation engine, the result files and the analysis scripts are in
[M2LabOrg/bsp-mgp-paper](https://github.com/M2LabOrg/bsp-mgp-paper). That repository holds a
snapshot of this package at version 0.4.0, the version used in the paper.

## Citation

Please cite the paper ([arXiv:2612.11689](https://arxiv.org/abs/2612.11689)) and the package
version you used ([doi:10.5281/zenodo.24948044](https://doi.org/10.5281/zenodo.24948044)).
See `CITATION.cff`, or run `citation("bspmgp")` in R.

## Licence

The code is under the MIT licence. See `LICENSE.md`.

The paper's text and figures are not under MIT. Please cite the paper, and contact the author
(michel@m2lab.org) before reusing its text or figures.
