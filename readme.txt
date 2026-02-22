# Semiparametric Bayesian Regularized Quantile Regression for Mixed-Effects Models

## Overview

This repository contains the **R code implementation** for the methodology proposed in the paper:

**Semiparametric Bayesian Regularized Quantile Regression to Mixed-Effect Model for Health Insurance Data**

The code accompanies the simulation studies and empirical analysis presented in the manuscript and is intended to ensure **reproducibility** of the reported results.

---

## Methodological Background

The proposed framework combines:

- Semiparametric quantile regression  
- Bayesian regularization for high-dimensional covariates  
- Mixed-effects modeling to account for subject-level heterogeneity  
- Robust inference under heavy-tailed distributions and outliers  

The model is particularly motivated by applications to **health insurance and medical expenditure data**, where skewness, heterogeneity, and heavy tails are common.

---

## Implementation Details

- The computational core is implemented using **Rcpp / RcppArmadillo** for efficiency.
- Bayesian inference is conducted via **Gibbs sampling**, derived from mixture representations of the asymmetric Laplace distribution.
- The code supports:
  - Fixed effects and random effects
  - Regularized priors (e.g., Laplace-type shrinkage)
  - Multiple quantile levels
  - Simulation and real-data analysis

---

## Software Requirements

The code is written in **R** and depends on the following packages:

- `R`
- `Rcpp`
- `RcppArmadillo`
- `splines`
- `truncnorm`
- `MASS`  
- `Matrix`

Additional packages may be required for data preprocessing or visualization.

---

## Usage

1. Compile the C++ source files using `Rcpp::sourceCpp()`.
2. Run the main R scripts for:
   - Simulation studies
   - Health insurance data analysis
3. Output includes posterior summaries, credible intervals, and diagnostic information.

Detailed usage examples can be found in the corresponding R scripts.

---

## Reproducibility

All simulation results in the manuscript can be reproduced by running the provided scripts with the specified random seeds.  
The empirical analysis uses publicly available or anonymized health insurance data, as described in the paper.

---

## Disclaimer

This code is provided for **research purposes only**.  
Users are encouraged to carefully review and adapt the implementation for their own applications.

---

## Contact

For questions or comments regarding the code, please refer to the corresponding paper or contact the authors.
