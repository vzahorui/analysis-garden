---
tags:
  - ML
aliases:
  - tree pruning
  - cost-complexity pruning
  - tree regularization
---
[[Tree-Based Algorithms]] control capacity by limiting how large a tree can grow, by cutting it back after growth, or by changing how an ensemble of trees is built. That is [[Regularization|regularization]] for tree models: structural constraints and (in boosting) penalties on leaf weights, not only $L_1$ / $L_2$ on a weight vector.

## Capacity and Overfitting in Trees

A deep single tree can isolate almost every training row in its own leaf. Training impurity falls, but predictions on new data often worsen ([[Bias and Variance|high variance]]). Regularization keeps leaves larger, trees shallower, or averages many imperfect trees so the fitted surface stays smoother.

## Pre-Pruning (Growth Limits)

**Pre-pruning** (early stopping of growth) refuses to split when a rule says the node is already “small enough” or “deep enough.” Common knobs (see the checklist on [[Tree-Based Algorithms#Hyperparameter Tuning|Tree-Based Algorithms]]):

- **`max_depth`:** hard cap on root-to-leaf path length.
- **`min_samples_split`:** need at least this many rows in a node before a split is allowed.
- **`min_samples_leaf`:** each child must keep at least this many rows.
- **`max_leaf_nodes`:** grow by best impurity gain until this many leaves exist.

These raise bias and cut variance. They are easy to tune but can stop useful splits too early if set aggressively.

## Post-Pruning and Cost-Complexity

**Post-pruning** grows a large tree first, then removes branches that do not pay for themselves on held-out data.

**Cost-complexity pruning** (CART; sklearn `ccp_alpha`) scores a subtree $T$ by

$$R_\alpha(T) = R(T) + \alpha \lvert T\rvert$$

where $R(T)$ is the total impurity (or loss) of the leaves and $\lvert T\rvert$ is the number of leaves. $\alpha \ge 0$ is the complexity penalty:

- $\alpha = 0$: prefer the full grown tree.
- Larger $\alpha$: prefer fewer leaves; weak links are collapsed into their parent.

A sequence of nested subtrees appears as $\alpha$ increases. Choose $\alpha$ (hence which subtree) with a [[Train and Test|validation]] set or cross-validation. 

Cost-complexity regularization is applicable for a **single** decision tree only.

## Single Tree vs Ensembles

Families regularize differently:

| Family                                  | Typical pattern                                                                                                                                                                                                  |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Single tree**                         | Pre-pruning and/or cost-complexity post-pruning on one model.                                                                                                                                                    |
| **[[Random Forest]]**                   | Grow deep trees **without** classical pruning; reduce variance by bagging and random feature subsets. Optional `max_depth` / `min_samples_leaf` still help on noisy data.                                        |
| **[[Gradient Boosted Trees|Gradient boosting]] (GBM, XGBoost, …)** | Prefer **shallow** trees, a small **`learning_rate`** so each tree is a weak step, and often **objective penalties** on leaf weights / split gain (e.g. $L_2$ on leaf scores, minimum loss reduction to split).  |

Bagging averages high-variance trees. Boosting shrinks each tree’s contribution and limits tree size so the additive model does not chase noise in one step. Details for forests: [[Random Forest]]. Penalty geometry for weight-style terms still lives under [[Regularization]].

## See Also

- [[Tree-Based Algorithms]]
- [[Random Forest]]
- [[Gradient Boosted Trees]]
- [[Regularization]]
- [[Bias and Variance]]
