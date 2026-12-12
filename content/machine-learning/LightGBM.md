---
tags:
  - ML
---
**LightGBM (Light Gradient Boosting Machine)** is a high-speed, memory-efficient implementation of [[Gradient Boosted Trees]]. Developed by Microsoft, it accelerates training on large tabular datasets by discretizing continuous features into histogram bins, growing trees leaf-wise rather than level-wise, and reducing data and feature volume during split finding.

> [!abstract] Core Intuition
> Standard gradient boosting spends most of its time scanning every feature value across all rows to find optimal splits. **LightGBM** avoids brute-force scanning by bucketing values into discrete bins and prioritizing the single leaf that yields the largest loss reduction.

---

## Key Architectural Innovations

1. **Histogram-Based Split Finding:** Continuous feature values are bucketed into discrete bins (typically up to `max_bin = 255`). Instead of sorting every data point at each node, LightGBM constructs feature histograms to evaluate split points in $\mathcal{O}(\text{\#bins})$ rather than $\mathcal{O}(\text{\#data})$, cutting memory usage and speeding up computation.
2. **Leaf-Wise (Best-First) Tree Growth:** Unlike traditional level-wise growth, which splits all nodes at the same depth simultaneously, LightGBM splits whichever leaf yields the largest gain in loss reduction:
   $$\text{Gain} = \frac{1}{2} \left[ \frac{G_L^2}{H_L + \lambda} + \frac{G_R^2}{H_R + \lambda} - \frac{(G_L + G_R)^2}{H_L + H_R + \lambda} \right] - \gamma$$
   where $G$ and $H$ denote the sums of first- and second-order [[Derivative|gradients]] in a leaf, $\lambda$ is L2 [[regularization]], and $\gamma$ is the minimum split gain threshold.
3. **GOSS (Gradient-Based One-Side Sampling):** Retains all instances with large gradients (under-trained examples with higher error) while randomly sampling instances with small gradients and scaling their weights by $\frac{1 - a}{b}$ (where $a$ is the top-gradient ratio and $b$ is the random sample ratio) to preserve the overall gradient distribution.
4. **EFB (Exclusive Feature Bundling):** In high-dimensional sparse data (such as one-hot encoded features), mutually exclusive features rarely take non-zero values simultaneously. EFB bundles these features into a single dense feature using value offsets, reducing effective feature count without losing information.
5. **Native Categorical Feature Handling:** Finds optimal subset splits for categorical columns directly by sorting categories according to training objectives ($\frac{\sum \text{gradient}}{\sum \text{hessian}}$) at each split, avoiding high-dimensional one-hot encoding.

---

## Controlling Overfitting

> [!warning] Leaf-Wise Growth Risk
> Because leaf-wise growth aggressively chases the highest immediate gain, it can produce deep, asymmetric trees that overfit small or noisy datasets unless constrained.

- **`num_leaves`:** Primary complexity control; sets the maximum number of leaves per tree (generally kept below $2^{\text{max\_depth}}$).
- **`max_depth`:** Caps tree depth explicitly to prevent overly deep branches on smaller datasets.
- **`min_child_samples` (`min_data_in_leaf`):** Enforces a minimum number of training rows per leaf, smoothing predictions and preventing tiny, noisy leaves.
- **Regularization (`lambda_l1`, `lambda_l2`) & Subsampling (`feature_fraction`, `bagging_fraction`):** Penalizes large leaf weights and injects randomness across features and rows.

---

## LightGBM vs Other GBDT Frameworks

| Dimension | LightGBM | XGBoost (Exact / Approx) | CatBoost |
| :--- | :--- | :--- | :--- |
| **Tree Growth Strategy** | Leaf-wise (best-first) | Level-wise (depth-wise) by default | Symmetric (oblivious) trees |
| **Split Finding** | Histogram binning | Exact greedy or histogram (`hist`) | Quantized buckets across levels |
| **Categorical Support** | Native optimal category sorting | Experimental / partition-based | Ordered target statistics + combinations |
| **Primary Advantage** | Very fast training and low RAM on large tables | Mature regularization and broad ecosystem | Strong out-of-the-box accuracy on categorical data |