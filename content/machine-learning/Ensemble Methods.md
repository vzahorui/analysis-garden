---
tags:
  - ML
aliases:
  - ensemble
---
**Ensemble methods** combine predictions from multiple base models, often [[Tree-Based Algorithms|decision trees]], to achieve better accuracy, stability, and generalization than any single model alone. Different ensemble families reduce error in distinct ways, trading off [[Bias and Variance|variance]], bias, and training structure.

> [!abstract] Core Intuition
> A single model can be noisy or overly rigid. Combining diverse models lets errors cancel out or get corrected sequentially, as seen in [[Random Forest|Random Forests]] (parallel variance reduction) and [[Gradient Boosted Trees]] (sequential error correction).

---

## Core Ensemble Families

1. **Bagging (Bootstrap Aggregating):** Train multiple base models independently in parallel on bootstrap samples (random sampling with replacement) of the dataset, then average predictions (regression) or take a majority vote (classification). This primarily lowers variance without increasing bias. See [[Random Forest]].
2. **Boosting:** Train weak learners sequentially so each new model focuses on the remaining errors or high-loss examples of prior models, reducing bias and potentially variance. See [[Gradient Boosted Trees]].
3. **Stacking (Stacked Generalization):** Train diverse model families (such as [[Linear Models]], [[Tree-Based Algorithms|trees]], and [[Neural Network|Neural Networks]]) on the training data, then train a **meta-learner** on their out-of-fold predictions to blend them optimally. 
4. **Voting / Blending:** Combine predictions from distinct models using fixed or tuned weights:
   $$\hat{y}_{\text{ens}}(x) = \sum_{k=1}^{K} w_k \, f_k(x), \quad \sum_{k=1}^{K} w_k = 1, \quad w_k \ge 0$$

---

## Bias–Variance Perspective

For squared error loss on a test point $x$, expected prediction error decomposes into bias, variance, and irreducible noise $\sigma^2$:

$$\mathbb{E}\left[(y - \hat{f}(x))^2\right] = \left(\text{Bias}[\hat{f}(x)]\right)^2 + \text{Var}(\hat{f}(x)) + \sigma^2$$

> [!tip] Where Ensembles Help Most
> High-variance, low-bias base models (like deep unpruned decision trees) benefit strongly from **bagging** / [[Random Forest]]. High-bias, weak base models (like shallow trees) benefit strongly from **boosting** / [[Gradient Boosted Trees]].

- **Variance reduction:** Averaging independent or weakly correlated models shrinks $\text{Var}(\hat{f}(x))$ roughly by a factor related to model count and pairwise correlation.
- **Bias reduction:** Sequential additive updates in boosting push the ensemble closer to complex target functions $f^*(x)$.
- **Diversity requirement:** Ensembles lose value if base models make identical errors; feature subsampling, data subsampling, or varied model architectures increase diversity.

---

## Comparison of Approaches

| Approach                    | Training Flow                                   | Primary Error Target      | Key Trade-Off                                                           | Related Note               |
| :-------------------------- | :---------------------------------------------- | :------------------------ | :---------------------------------------------------------------------- | :------------------------- |
| **Bagging / Random Forest** | Parallel (bootstrap + feature subsets)          | Variance                  | Easy to parallelize; less flexible on sharp bias than boosting          | [[Random Forest]]          |
| **Boosting**                | Sequential (stagewise error / gradient fitting) | Bias (and residual error) | Strong accuracy on tabular data; sensitive to noise and hyperparameters | [[Gradient Boosted Trees]] |
| **Stacking**                | Two-stage (base models + meta-model)            | Model-family blind spots  | Higher complexity and leakage risk if out-of-fold splits are mishandled | —                          |
