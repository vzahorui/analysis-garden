---
tags:
  - ML
---
**Probability calibration** adjusts a model's raw scores or predicted probabilities so they match true empirical frequencies—for example, among instances assigned a probability of $0.70$, roughly $70\%$ actually belong to the positive class.

## How Probability Calibration Is Done

Because uncalibrated models (such as [[Neural Network|Neural Networks]], boosted [[Tree-Based Algorithms]], or [[SVM]]s) often produce overconfident or skewed probabilities, calibration is typically learned as a **postprocessing mapping** $g: [0,1] \to [0,1]$ (or on raw logits) using a **held-out calibration set** (or [[Train and Test#Out-of-Fold Calibration|cross-validation]] folds). Fitting a calibrator on the same training set used to train the base model risks overfitting and misrepresenting true out-of-sample uncertainty.

Common calibration methods include:

* **Platt scaling (logistic calibration):** Fits a [[logistic regression]] model mapping raw model outputs (or [[Logistic Regression#Log-Odds|log-odds]]) through a scale and shift to calibrated probabilities:
  $$p_{\text{cal}} = \sigma\bigl(a \cdot z + b\bigr)$$
  where $\sigma$ is the [[Sigmoid Function|sigmoid]] function and $z$ is a logit or score. Works well when the distortion is roughly S-shaped and data is limited.
* **[[Isotonic regression]]:** Fits a non-decreasing (monotone) piecewise-constant mapping via the Pool Adjacent Violators Algorithm (PAVA). It makes no parametric shape assumption beyond monotonicity, making it flexible when you have enough calibration data, though prone to step-function overfitting on small samples.
* **Temperature scaling:** A single-parameter variant of Platt scaling for multiclass [[Neural Network|Neural Networks]] that divides logits by a scalar temperature $T > 0$ before [[Softmax Function|Softmax]]:
  $$p_i = \text{softmax}\!\left(\frac{z_i}{T}\right)$$
  Because $T$ is shared across classes, it preserves class ranking and accuracy while softening or sharpening confidence.
* **Binning / histogram methods:** Groups predictions into probability bins and replaces each bin's prediction with its empirical positive rate (or spline-smoothed versions).

![[Probability Calibration Calibrator Mapping.webp]]

## Evaluation Metrics
### Brier Score

For binary outcomes $y_i \in \{0, 1\}$ and predicted probabilities $p_i \in [0, 1]$, the [[Brier score]] is the [[mean squared error]]:
$$\text{BS} = \frac{1}{N} \sum_{i=1}^{N} (p_i - y_i)^2$$
* **Why people associate it with calibration:** Brier score is a **strictly proper scoring rule**—meaning it is minimized in expectation only when predictions equal the true conditional probabilities. It can also be decomposed into **uncertainty**, **resolution** (refinement/discrimination), and **reliability (calibration error)**.
* **Limitation:** A single Brier score number conflates calibration with sharpness/discrimination. A model can improve Brier score by improving ranking even if calibration is still imperfect, so practitioners often pair Brier score or log-loss with a **reliability diagram** or **Expected Calibration Error (ECE)**.

### Expected Calibration Error and Reliability Diagrams

A **reliability diagram** visually compares a model's predicted probabilities against actual observed frequencies, while **Expected Calibration Error (ECE)** summarizes the gap between the two into a single scalar number.

Together, they show whether a model's confidence matches reality, something overall accuracy or ranking metrics (such as [[ROC Curve|ROC]]-[[AUC]]) cannot reveal. 

#### Reliability Diagram (Calibration Curve)

A reliability diagram plots **predicted probability** on the horizontal axis against **empirical positive fraction** (accuracy within that probability range) on the vertical axis, typically over $[0, 1]$:

1. **Bin predictions:** Divide predictions into $M$ bins (commonly $10$ equal-width bins such as $[0, 0.1), [0.1, 0.2), \dots, [0.9, 1.0]$, or equal-mass quantiles).
2. **Compute bin statistics:** For each non-empty bin $B_m$:
   * **Confidence** $\text{conf}(B_m)$: average predicted probability (or confidence) of samples in $B_m$.
   * **Accuracy** $\text{acc}(B_m)$: fraction of samples in $B_m$ that actually belong to the positive class (or match the predicted class in top-1 multiclass calibration).
3. **Read the plot:**
   * **Diagonal line ($y = x$):** Perfect calibration. Points on the diagonal mean predicted confidence matches empirical frequency.
   * **Below the diagonal ($\text{acc}(B_m) < \text{conf}(B_m)$):** **Overconfidence** - the model predicts higher probabilities than warranted (common in modern deep neural networks).
   * **Above the diagonal ($\text{acc}(B_m) > \text{conf}(B_m)$):** **Underconfidence** - the model is more conservative than empirical outcomes justify.
   * **Sample count bar/histogram:** Plots often include a count chart per bin so you can spot sparse or noisy bins.

![[Probability Calibration Reliability Diagram.webp]]

#### Expected Calibration Error (ECE)

**ECE** is the weighted average of the absolute calibration gap $|\text{acc}(B_m) - \text{conf}(B_m)|$ across all bins, weighted by each bin's share of total samples $N$:

$$\text{ECE} = \sum_{m=1}^{M} \frac{|B_m|}{N} \bigl|\text{acc}(B_m) - \text{conf}(B_m)\bigr|$$

* **Range and interpretation:** $\text{ECE} \ge 0$, where $0$ indicates zero binned calibration error (subject to binning choices). Lower values indicate better calibration.
* **Why weight by $\frac{|B_m|}{N}$:** A bin with only $2$ samples might show a $0.40$ gap due to noise, whereas a bin holding $40\%$ of samples with a $0.10$ gap has far greater practical impact.

### Practical Caveats and Pitfalls

* **Binning sensitivity:** Equal-width bins can leave extreme bins (near $0$ or $1$) nearly empty, while equal-mass bins vary bin width across probability ranges. Changing $M$ changes ECE.
* **Low ECE does not guarantee sharp or well-ranked predictions:** A constant model predicting the dataset base rate on every input can achieve very low calibration error while having weak discrimination between positive and negative cases. Pair ECE with a proper scoring rule (such as **Brier score** or **log-loss**) and a ranking/discrimination metric.
* **Hidden local errors:** Because ECE averages across bins and takes absolute differences within discrete buckets, miscalibration inside a wide bin or cancellation across samples can mask localized errors—inspect the reliability diagram alongside ECE to catch those patterns.

## Log-Odds Shift as a Postprocessing Step

Shifting log-odds is a real, clean postprocessing technique. Given a predicted probability $p \in (0, 1)$, its log-odds (logit) is:
$$\text{logit}(p) = \ln\!\left(\frac{p}{1 - p}\right)$$

Adding a shift $\Delta$ in log-odds space and mapping back via the sigmoid gives:
$$p_{\text{shifted}} = \sigma\bigl(\text{logit}(p) + \Delta\bigr)$$
![[Probability Calibration Log-Odds Shift.webp]]

### When Log-Odds Shift Is Used
1. **Prior / base-rate shift:** If your training or calibration data had a positive prevalence $\pi_{\text{train}}$ and your target deployment environment has prevalence $\pi_{\text{target}}$ (with class-conditional feature distributions unchanged), the Bayes-optimal log-odds shift is:
   $$\Delta = \ln\!\left(\frac{\pi_{\text{target}}}{1 - \pi_{\text{target}}}\right) - \ln\!\left(\frac{\pi_{\text{train}}}{1 - \pi_{\text{train}}}\right)$$
2. **Low-data bias correction:** When you only want to nudge systematic over- or under-prediction up or down without fitting a slope parameter $a$ (as in full Platt scaling) or a non-parametric step curve.
3. **Decision-threshold equivalence:** Shifting log-odds by a constant $\Delta$ before thresholding at $0.5$ is algebraically equivalent to keeping probabilities fixed and adjusting the decision threshold.

Keep in mind that a pure constant shift $\Delta$ only moves the curve up or down in logit space. It **cannot** fix temperature/overconfidence distortions where high probabilities are too high and low probabilities are too low (which require scaling, isotonic regression, or another more expressive calibrator).