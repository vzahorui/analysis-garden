---
tags:
  - statistics
  - ML
aliases:
  - metric
  - metrics
---
## Core Questions

* [[Choice of a Scoring Metric]]
## Core Distinctions
- [[Loss vs Metric]] — Optimization focus vs. Human/Business evaluation.
- [[Residual vs Error]] — Sample residuals vs. Population theoretical errors.

## Functions & Metrics Catalog
### Regression
- [[Mean Squared Error]] — Differentiable, sensitive to outliers.
- [[Mean Absolute Error]] — Robust to outliers, non-differentiable at zero.
- [[Huber Loss]] — Hybrid of MSE and MAE.
- Root Mean Squared Error (RMSE) — Expressed in target variable units.

### Classification
- [[Cross-Entropy]] — Measures distance between probability distributions.
- [[Probability Calibration]]: a score of $p$ lines up with the rate of positive labels.