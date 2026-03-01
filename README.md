# Motor Insurance Claim Frequency Modelling (Poisson GLM)

This project develops a Poisson GLM to predict motor insurance claim frequency using policy exposure.

## Model Structure
- Poisson regression (log link)
- Offset: log(exposure)
- Linear + quadratic predictors
- Backward selection (p < 0.05)
- Model comparison: Likelihood Ratio Test
- Validation: 10-fold cross-validation

## Key Findings
Model 2 demonstrated statistically significant improvement under the likelihood ratio test and achieved slightly lower cross-validation error. The model balances predictive accuracy with structural complexity.

## Data
Dataset not included due to academic use restrictions.

To run:
1. Place dataset in /data
2. Run in R:
```r
source("run_all.R")