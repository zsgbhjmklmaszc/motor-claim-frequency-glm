# Motor Insurance Claim Frequency Modelling (Poisson GLM)

This project develops and validates a Poisson GLM to model motor insurance claim frequency using policy-level exposure.

The model was built as part of ACST8083 (Actuarial Statistics) and applied to a portfolio of ~600,000 policies.

---

## Project Objective

Estimate claim frequency λ(x) under a Poisson regression framework:

Ni ~ Poisson(vi λ(xi))

where:
- vi = exposure
- λ(x) = risk function of policy characteristics

---

## Model Specification

- Canonical log-link Poisson GLM
- Offset: log(exposure)
- Linear predictors: weight, distance, driver age, car age, gender
- Quadratic terms tested
- Backward variable selection (α = 0.05)
- Model comparison: Likelihood Ratio Test
- Model validation: 10-fold cross-validation

---

## Key Results

Model 2 (including selected quadratic terms):

- Demonstrated statistically significant improvement via LRT
- Achieved slightly lower cross-validation error
- Balanced predictive accuracy with structural complexity

---

## Reproducibility

Dataset not included due to academic use restrictions.

To run locally:

1. Place dataset in `/data`
2. Run:

```r
source("run_all.R")