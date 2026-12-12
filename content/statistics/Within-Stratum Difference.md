---
tags:
  - statistics
aliases:
  - stratum
  - strata
  - stratification
  - stratified
---
## What Is a Stratum?
A **stratum** (plural: **strata**) is a homogeneous subgroup of observations that share similar values on one or more background variables (covariates) $X$. Instead of comparing two groups across the whole population at once, stratification groups comparable individuals into strata so confounders are held roughly constant within each subgroup.

## Within-Stratum Difference & Stratified Summary
Suppose we compare two groups:
* $G = 1$: users who experienced a device setup issue
* $G = 0$: users who did not experience a device setup issue
* $Y$: model outcome of interest (e.g., retention, conversion, or error rate)

For a given stratum $s$, the **within-stratum difference** is:

$$\Delta_s = \bar{Y}_{1,s} - \bar{Y}_{0,s}$$

where $\bar{Y}_{1,s}$ and $\bar{Y}_{0,s}$ are the mean outcomes for group $1$ and group $0$ inside stratum $s$.

To combine across all strata into a single summary estimate (using population share weights $w_s = N_s / N$):

$$\Delta_{\text{strat}} = \sum_{s} w_s (\bar{Y}_{1,s} - \bar{Y}_{0,s})$$

## Why a Raw Split Can Be Misleading
A raw difference $\bar{Y}_1 - \bar{Y}_0$ confounds the group indicator $G$ with background dimensions $X$ that influence both group assignment and the outcome $Y$. For example, if legacy devices or older OS versions are more likely to hit setup issues *and* naturally have lower model scores, a raw comparison makes setup issues look worse than they are within any single device/OS tier.

## Scaling Beyond Raw Multi-Way Grids
When there are many dimensions $X$, building a full cross-tabulation grid explodes exponentially (e.g., $2^{10} = 1{,}024$ cells for ten binary features) and leaves strata sparse or noisy.

| Approach | What Is Modeled First | Intermediate Output | How Group Difference Is Obtained | Key Trade-Off |
| :--- | :--- | :--- | :--- | :--- |
| **Propensity Score Stratification** | Group membership $e(x) = P(G = 1 \mid X = x)$ | Explicit strata (e.g., quintiles or deciles of $e(x)$) | Compute $\bar{Y}_{1,s} - \bar{Y}_{0,s}$ within each bin, then aggregate | Requires checking balance and overlap inside each bin |
| **Outcome Modeling (G-formula)** | Outcome $\hat{f}(g, X)$ given group $g$ and covariates $X$ | Fitted outcome model (no discrete strata needed) | Evaluate $\frac{1}{N}\sum_{i=1}^{N} \bigl[\hat{f}(1, x_i) - \hat{f}(0, x_i)\bigr]$ | Sensitive to misspecification of $\hat{f}(g, X)$ and $G \times X$ interactions |
| **Targeted Strata + Weighting** | Stratify key segments directly; balance/weight remaining $X$ | Core business/operational strata | Compute adjusted within-stratum differences per segment | Best when specific segments must be reported separately |

### Core Intuition: Propensity Score Stratification vs. Outcome Modeling
* **Propensity score stratification** builds **strata** first (grouping users with similar estimated probability of being in $G=1$), letting you inspect overlap/balance and compute within-stratum differences bin by bin.
* **Outcome modeling** models the **outcome** directly as a function of group and covariates, letting you predict counter-factual group outcomes $\hat{f}(1, x_i)$ and $\hat{f}(0, x_i)$ and take their difference without forming strata first.

## Quick Verification Checklist
* **Overlap (common support):** Verify both $G=1$ and $G=0$ have enough observations within each stratum or region of covariate space.
* **Covariate balance:** Confirm that background features $X$ are much better balanced between $G=1$ and $G=0$ inside strata than in the raw data.
