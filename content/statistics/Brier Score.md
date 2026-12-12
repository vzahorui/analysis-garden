---
tags:
  - statistics
  - ML
---
The **Brier score** is a metric that measures the accuracy of **probabilistic predictions**, especially for binary (yes/no) outcomes. Unlike [[Classification Metrics#Accuracy]] or [[Cross-Entropy|log-loss]], it evaluates how well-calibrated and confident a forecast's probabilities are, not just whether it picked the winning side.

For $n$ rows, with probability $p_i$ and label $y_i \in \{0, 1\}$,

$$\mathrm{Brier} = \frac{1}{n} \sum_{i=1}^{n} (p_i - y_i)^2$$

This is [[Mean Squared Error]] with the probability in the role of the prediction. 

![[Probability Calibration Brier Score.webp]]

A list of probabilities that matches every label scores $0$.



