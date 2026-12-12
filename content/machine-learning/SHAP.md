---
tags:
  - ML
---
**SHAP** (SHapley Additive exPlanations) is a game-theoretic approach to explaining the output of any [[Machine Learning Concepts|Machine Learning]] model. It connects optimal credit allocation with local explanations using the classic **Shapley values** from cooperative [[Game Theory Concepts|Game Theory]].

## Core Intuition

SHAP does **not** compute one static set of weights for the entire model. Instead, it is a **local explanation method**: it explains **one specific prediction $f(x)$ at a time** (e.g., why *this* specific house was priced at \$380,000 rather than the dataset average of \$300,000).

* **Players:** The input features of instance $x$ ($x_1, x_2, \dots, x_M$).
* **Game:** The trained machine learning model $f$.
* **Payout:** The difference between the model's prediction for this specific instance $f(x)$ and the baseline average prediction across the background dataset $E[f(X)]$.
* **SHAP Value ($\phi_i$):** The exact contribution (in the units of the model's output, such as dollars or [[Logistic Regression#Log-Odds|log-odds]]) that feature value $x_i$ adds to push the prediction from the baseline to $f(x)$.

### From Local to Global
Running SHAP across a dataset of $N$ examples with $M$ features yields an **$N \times M$ matrix of SHAP values**: one attribution score per feature, per row. Global feature importance is obtained by aggregating these local scores across all rows:

$$I_i = \frac{1}{N} \sum_{k=1}^{N} \left|\phi_i^{(k)}\right|$$

## Additive Feature Attribution

For a single instance $x$, SHAP defines an explanation model $g$ as a linear sum of its feature attributions:

$$f(x) = g(x') = \phi_0 + \sum_{i=1}^{M} \phi_i x'_i$$

Where:
* $x' \in \{0, 1\}^M$ is a binary coalition vector indicating whether feature $i$ is known ($1$) or hidden/marginalized ($0$). For the actual prediction $f(x)$, all features are known ($x'_i = 1$ for all $i$).
* $\phi_0 = E[f(X)]$ is the **base value** (the average prediction over the background dataset when no features of $x$ are known).
* $\phi_i \in \mathbb{R}$ is the **SHAP value** for feature $i$ on instance $x$.

## How $f_x(S)$ Simulates "Unknown" Features

Because trained ML models require a concrete number in every input slot and cannot accept `None` or missing values, SHAP simulates "hiding" unknown features by **marginalizing them out** over a representative **background dataset** $B$ of $N$ rows.

Let $F$ be the [[Set Theory|set]] of all $M$ features, $S \subseteq F$ be the subset of **known** features, and $\bar{S} = F \setminus S$ be the remaining **unknown** features.

### Interventional Expectation (Standard / Marginal)
To evaluate $f_x(S)$, the model's expected prediction when **only** the feature values in $S$ are known for instance $x$:
1. Take all $N$ rows from the background dataset $B$.
2. **Overwrite (clamp)** the columns in $S$ across all $N$ rows with instance $x$'s actual values ($x_S$), while leaving the unknown columns $\bar{S}$ to vary across their original background values ($b^{(k)}_{\bar{S}}$).
3. Pass all $N$ synthetic rows through the model $f$ and take the average prediction:

$$f_x(S) = E\big[f(X) \mid \text{do}(X_S = x_S)\big] \approx \frac{1}{N} \sum_{k=1}^{N} f\big(x_S, b^{(k)}_{\bar{S}}\big)$$

### Observational Expectation (Conditional)
Instead of forcing $x_S$ onto unrealistic background rows (which breaks feature correlations), observational SHAP conditions on the true distribution $P(X_{\bar{S}} \mid X_S = x_S)$, weighting background rows by how realistic $\bar{S}$ is given $x_S$:

$$f_x(S) = E\big[f(X) \mid X_S = x_S\big]$$

## The Shapley Value Formula

In non-linear models, the impact of revealing feature $i$ depends on which features are already known. 

To assign fair credit, SHAP imagines the $M$ features entering an empty room in every possible arrival order ($M!$ total permutations) and averages feature $i$'s **marginal contribution** upon arrival:

$$\phi_i(f, x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|! \, (|F| - |S| - 1)!}{|F|!} \Big[ f_x(S \cup \{i\}) - f_x(S) \Big]$$

### Anatomy of the Formula
1. **The Marginal Jump $\Big[ f_x(S \cup \{i\}) - f_x(S) \Big]$:**
   * $f_x(S)$ is the average prediction when only subset $S$ is clamped to $x$'s values (feature $i$ still varies across background rows).
   * $f_x(S \cup \{i\})$ is the average prediction the moment feature $i$ is also clamped to $x_i$.
   * Their difference isolates the exact change in prediction caused by revealing $x_i$ given $x_S$.

2. **The Sum $\sum_{S \subseteq F \setminus \{i\}}$:**
   * Loops over every possible subset $S$ of the remaining $M - 1$ features (there are $2^{M-1}$ such subsets).

3. **The Combinatorial Weight $\frac{|S|! \, (|F| - |S| - 1)!}{|F|!}$:**
   * Rather than computing the same jump multiple times for permutations that place the exact same set $S$ before feature $i$, this weight counts the fraction of all $|F|!$ arrival orders where:
     * The $|S|$ features already in the room arrived first in any of $|S|!$ orders,
     * Feature $i$ arrived immediately next, and
     * The remaining $|F| - |S| - 1$ features arrived afterward in any of $(|F| - |S| - 1)!$ orders.

## Desirable Theoretical Axioms

SHAP is the **only** additive feature attribution method that satisfies all three game-theoretic fairness axioms simultaneously:

1. **Local Accuracy (Efficiency):** Individual attributions sum exactly to the difference between the instance's prediction and the base value:
   $$f(x) = \phi_0 + \sum_{i=1}^{M} \phi_i$$
2. **Missingness:** A feature absent from the coalition ($x'_i = 0$) receives zero attribution:
   $$x'_i = 0 \implies \phi_i = 0$$
3. **Consistency (Monotonicity):** If a model changes such that a feature's marginal contribution increases or remains unchanged for all subsets $S$, its SHAP value never decreases:
   $$f'_x(S \cup \{i\}) - f'_x(S) \ge f_x(S \cup \{i\}) - f_x(S) \quad \forall S \subseteq F \setminus \{i\} \implies \phi_i(f', x) \ge \phi_i(f, x)$$

## SHAP Interaction Values (Why Matrices Appear)

Standard SHAP assigns a [[Vector]] of $M$ numbers per example ($\phi \in \mathbb{R}^M$), lumping each feature's standalone effect together with its joint interactions with other features. 

To separate standalone effects from pairwise synergy (e.g., how `Size` and `Bedrooms` jointly boost price beyond their individual contributions), SHAP generalizes from a vector to an **$M \times M$ symmetric [[matrix]]** $\Phi(f, x) \in \mathbb{R}^{M \times M}$ **for each individual example $x$**.

### Why a Matrix?
Every pair of features $(i, j)$ has a pairwise relationship, naturally forming a two-dimensional grid ($M$ rows $\times$ $M$ columns) for a single instance:
* **Off-Diagonal Entries ($\Phi_{i,j}$ where $i \neq j$):** Represent the pure **pairwise interaction effect** between feature $i$ and feature $j$, split equally between the two symmetric cells ($\Phi_{i,j} = \Phi_{j,i}$).
* **Diagonal Entries ($\Phi_{i,i}$):** Represent the **main (standalone) effect** of feature $i$ after subtracting all of its pairwise interactions with other features.

### Mathematical Definition
For off-diagonal entries ($i \neq j$), the **Shapley interaction index** is:

$$\Phi_{i,j}(f, x) = \sum_{S \subseteq F \setminus \{i,j\}} \frac{|S|! \, (|F| - |S| - 2)!}{2(|F| - 1)!} \nabla_{ij}(S)$$

Where the discrete second-order derivative $\nabla_{ij}(S)$ measures the extra jump when $i$ and $j$ appear **together** versus separately:

$$\nabla_{ij}(S) = f_x(S \cup \{i,j\}) - f_x(S \cup \{i\}) - f_x(S \cup \{j\}) + f_x(S)$$

The diagonal entry is defined by subtracting the sum of all off-diagonal interaction terms in row $i$ from the standard scalar SHAP value $\phi_i$:

$$\Phi_{i,i} = \phi_i - \sum_{j \neq i} \Phi_{i,j}$$​
### How the Matrix Connects Back to Standard SHAP Values
Summing across row $i$ (or column $i$) of the interaction matrix recovers the standard scalar SHAP value $\phi_i$ for that example:

$$\phi_i = \Phi_{i,i} + \sum_{j \neq i} \Phi_{i,j}$$

And summing **every cell** in the $M \times M$ matrix recovers the total prediction minus the baseline:

$$f(x) = \phi_0 + \sum_{i=1}^{M} \sum_{j=1}^{M} \Phi_{i,j}$$

*(Note: Across an entire dataset of $N$ examples, SHAP interaction values form a 3D [[tensor]] of shape $N \times M \times M$: one $M \times M$ matrix per example).*

## Common SHAP Explainers

Because exact evaluation requires summing over $2^M$ subsets ($\mathcal{O}(2^M)$), practical implementations exploit model structure or approximations:

| Explainer      | Target Models                                                                                                        | Mechanism & Complexity                                                                                                                       |
| :------------- | :------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **TreeSHAP**   | [[Tree-Based Algorithms\|Tree]] [[Ensemble Methods\|ensembles]] (XGBoost, [[LightGBM]], CatBoost, [[Random Forest]]) | Traverses decision tree paths to compute exact SHAP values in polynomial time: $\mathcal{O}(T L D^2)$ instead of $\mathcal{O}(T L 2^M)$.     |
| **KernelSHAP** | Model-agnostic (Any black-box model)                                                                                 | Samples subsets $S$ and solves a weighted [[linear regression]] (combining LIME with Shapley [[Kernel Density Estimation\|kernel]] weights). |
| **DeepSHAP**   | [[Neural Network\|Neural Networks]] (PyTorch, TensorFlow)                                                            | Combines DeepLIFT multipliers with Shapley values by [[Backpropagation\|backpropagating]] attributions through network layers.               |
| **LinearSHAP** | [[Linear Regression]] / [[Logistic Regression]]                                                                      | Computes exact attributions analytically assuming independent features: $\phi_i = w_i (x_i - E[X_i])$.                                       |

*(Where $T$ = number of trees, $L$ = maximum leaves per tree, and $D$ = maximum tree depth).*