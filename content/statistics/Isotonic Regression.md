---
tags:
  - statistics
  - ML
aliases:
  - Isotonic Map
---
Isotonic regression fits a monotonic (non-decreasing or non-increasing) function to data while minimizing squared error. Unlike [[linear regression]], it makes no assumptions about the functional shape, only that the output moves in one consistent direction as the input increases.

## Core Idea and Objective

Given data points $(x_i, y_i)$ with optional non-negative weights $w_i$ for $i = 1, \dots, n$ (ordered so $x_1 \le x_2 \le \dots \le x_n$), non-decreasing isotonic regression finds fitted values $\hat{y}_1 \le \hat{y}_2 \le \dots \le \hat{y}_n$ that minimize: $$ \sum_{i=1}^{n} w_i (y_i - \hat{y}_i)^2 \quad \text{subject to} \quad \hat{y}_1 \le \hat{y}_2 \le \dots \le \hat{y}_n $$
* **Non-parametric fit:** Instead of a straight line or curve formula, the solution forms a **piecewise-constant step function** across adjacent points. 
* **Monotonicity constraint:** If a later observation has a lower $y_i$ than an earlier one (violating non-decreasing order) - adjacent values are averaged into a flat block until the order constraint holds. 
* **Non-increasing variant:** Flipping the inequality to $\hat{y}_1 \ge \hat{y}_2 \ge \dots \ge \hat{y}_n$ models downward-only trends.

The fitted values form flat steps in $x$. A larger $x$ lands on a step at least as high as a smaller $x$, and outside the observed $x$ the end steps stay flat.

![[Isotonic Regression.webp]] 

## Pool Adjacent Violators Algorithm (PAVA)

The standard exact solver for one-dimensional isotonic regression is the **Pool Adjacent Violators Algorithm (PAVA)**:

1. **Initialize blocks:** Start with each point $i$ as its own block with value $\hat{y}_i = y_i$ and weight $w_i$.
2. **Scan for violations:** Move from left to right and find any adjacent blocks where $\hat{y}_k > \hat{y}_{k+1}$ (for a non-decreasing fit).
3. **Pool and average:** Merge the violating blocks into a single block whose value is the weighted mean:

$$
\hat{y}_{\text{pool}} = \frac{w_k \hat{y}_k + w_{k+1} \hat{y}_{k+1}}{w_k + w_{k+1}}
$$

   and whose weight is $w_k + w_{k+1}$.
4. **Back-propagate and repeat:** Check backwards to ensure merging did not create a new violation with an earlier block, then continue until $\hat{y}_1 \le \hat{y}_2 \le \dots \le \hat{y}_n$ everywhere. PAVA runs in $O(n)$ time once the data is sorted.

### Common Use Cases

| Domain                                                      | Application                                                     | Why Isotonic Regression Fits                                                                                                                   |
| :---------------------------------------------------------- | :-------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| [[Machine Learning Concepts\|Machine Learning]]             | [[Probability Calibration]]                                     | Maps raw model scores to calibrated probabilities under a monotonic ranking assumption without assuming a [[Sigmoid Function\|sigmoid]] shape. |
| **[[Statististical Concepts\|Statistics]] & Dose-Response** | Estimating response curves across increasing dosage or exposure | Captures diminishing returns or plateaus while enforcing non-decreasing response with higher dose.                                             |
| **Physics & Economics**                                     | Monotonic pricing, latency, or capacity curves                  | Prevents noisy empirical estimates from introducing non-physical dips where higher input should not yield lower output.                        |

### Practical Trade-offs

* **Overfitting on small or noisy samples:** Because there are no shape parameters beyond monotonicity, flat steps can overfit local noise, especially near the boundaries of $x$.
* **Stepwise outputs:** Predictions are constant within each pooled interval, which can look blocky when a smooth curve is preferred.
* **Extrapolation limits:** Standard isotonic regression is defined on observed $x$ values; extending beyond $\max(x_i)$ typically holds the last block constant unless paired with a rule or interpolation scheme.
