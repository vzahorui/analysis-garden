---
tags:
  - ML
aliases:
  - Cosine Annealing
  - Cosine Learning Rate
---
A **learning rate schedule** sets the base step size $\eta_t$ at update epoch $t$. [[Gradient Descent]], [[Adaptive Optimizers|Adam]], and [[Adaptive Optimizers|AdamW]] each apply their own update and read $\eta_t$ as that step size. [[Gradient Descent]] writes the same [[Scalar|scalar]] as $\alpha$ when the schedule is constant.

## Cosine Annealing

Cosine annealing lowers that step size over a fixed horizon. Early updates keep a large rate so the loss can still move. Later updates use a small rate so the parameters settle. The horizon runs $t$ from $0$ to $T$, and the rate follows one half-cycle of cosine from $\eta_{\max}$ down to $\eta_{\min}$:

$$\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max} - \eta_{\min})\left(1 + \cos\left(\frac{\pi t}{T}\right)\right)$$

The shape is fixed by three facts about cosine.

The angle $\pi t / T$ is $0$ at the first step and $\pi$ at the last. $\cos(0) = 1$ and $\cos(\pi) = -1$, so those two values pin the ends: $\eta_0 = \eta_{\max}$ and $\eta_T = \eta_{\min}$.

Cosine itself swings through $[-1, 1]$. Adding $1$ shifts that swing onto $[0, 2]$, and the leading $\frac{1}{2}$ folds $[0, 2]$ onto $[0, 1]$. That is the half-range factor $\frac{1}{2}(1 + \cos(\cdot))$. Multiplying by $(\eta_{\max} - \eta_{\min})$ and adding $\eta_{\min}$ stretches the unit interval onto the two rates you chose. At $t = 0$ the fraction is $1$. At $t = T$ the fraction is $0$.

The [[derivative]] of $\cos(\pi t / T)$ is $-(\pi / T)\sin(\pi t / T)$. Sine is $0$ at $0$ and at $\pi$, and it equals $1$ at $\pi / 2$. The step size is therefore flat at both ends and steepest midway, at $t = T/2$. It leaves $\eta_{\max}$ gently, drops fastest in the middle of the run, and levels off at $\eta_{\min}$.

![[Learning Rate Schedules-1794133854582.webp]]

Long training runs often pair this schedule with [[Adaptive Optimizers|AdamW]]. Adam still rescales each parameter with $1/(\sqrt{\hat{v}_t}+\epsilon)$. AdamW still multiplies the weights by the [[Weight Decay]] factor $(1 - \eta_t \lambda)$ and then takes the adaptive step. Both pieces use the current $\eta_t$. As the cosine lowers $\eta_t$, the adaptive step shortens, and $\eta_t\lambda$ shrinks, so $(1 - \eta_t \lambda)$ moves closer to $1$: that step pulls the weights toward zero by a smaller fraction.

## See Also

- [[Gradient Descent]]
- [[Adaptive Optimizers]]
- [[Weight Decay]]
