---
tags:
  - ML
aliases:
  - GBM
  - Gradient Boosting
  - Gradient Boosting Machines
  - Gradient Boosted Tree
---

**Gradient Boosted Trees** build a strong predictive model by combining many weak [[Tree-Based Algorithms|decision trees]] sequentially. Instead of fitting trees independently in parallel like a [[random forest]], each new tree is trained to correct the remaining prediction errors of the existing [[Ensemble Methods|ensable]].

> [!abstract] Core Intuition
> **Tree 1** makes an initial prediction from $(X, y)$, leaving residuals $r_1$. **Tree 2** fits $(X, r_1)$ to capture what Tree 1 missed, producing smaller residuals $r_2$. Each subsequent tree refines the combined prediction step by step.

## How the Algorithm Works

1. **Start with a baseline prediction:** Initialize the model with a constant value - typically the mean for squared error [[Regression]] or [[Logistic Regression#Log-Odds|log-odds]] for binary classification, that minimizes the chosen [[Loss vs Metric|loss]] function $L(y, F(x))$.
2. **Compute negative [[Derivative|gradients]] (pseudo-residuals):** For each training example, calculate how much and in what direction the loss decreases as the prediction changes:
   $$r_{im} = -\left[ \frac{\partial L(y_i, F(x_i))}{\partial F(x_i)} \right]_{F(x) = F_{m-1}(x)}$$
   For squared error loss, the negative gradient equals the standard residual $y_i - \hat{y}_i$; for other differentiable losses (such as log-loss or quantile loss), it generalizes to "pseudo-residuals."
3. **Fit a shallow decision tree:** Train a new regression tree $h_m(x)$ (often constrained to small depth or few leaves) to predict those negative gradients from the input features $X$.
4. **Scale and update:** Multiply the new tree's output by a **learning rate** ($\eta$, typically between $0.01$ and $0.3$) and add it to the current ensemble prediction:
   $$F_m(x) = F_{m-1}(x) + \eta \, h_m(x)$$
5. **Repeat:** Run for $M$ iterations until validation performance plateaus or reaches the iteration limit.

## Controlling Overfitting

Because boosting greedily targets errors, trees without [[Regularization]] can easily memorize noise in the training data.

- **Learning rate ($\eta$) and tree count ($M$):** Smaller step sizes require more trees but usually generalize better.
- **Tree complexity:** Limiting maximum tree depth, number of leaves, or minimum samples per leaf keeps individual learners weak and smooth.
- **Stochastic subsampling:** Training each tree on a random fraction of rows or features reduces variance and speeds up training.

## Common Implementations

| Implementation   | Key Strength                                                                    | Typical Use Case                                                   |
| :--------------- | :------------------------------------------------------------------------------ | :----------------------------------------------------------------- |
| **XGBoost**      | Regularized objective, exact/approximate split finding, strong hardware support | Tabular classification, regression, and ranking competitions       |
| **[[LightGBM]]** | Histogram binning and leaf-wise tree growth for high speed and low memory       | Large tabular datasets with many rows or high-cardinality features |
| **CatBoost**     | Symmetric trees and ordered target statistics for categorical variables         | Datasets rich in categorical columns with minimal preprocessing    |
