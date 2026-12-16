---
type: mistake
subject: Probability and Mathematical Statistics
chapter: Chapter 7
topic: ["MLE 不变性、换元积分"]
tags: [MLE, invariance, substitution, chain-rule]
difficulty: medium
exam_priority: high
status: review
source:
  - "黄炜等《概率论与数理统计》（第二版），习题七，P254；2026-12-10 作业，2026-12-16 学习对话"
related:
  - Cards/Mistakes/Chapter7-A3-Moment-and-Likelihood.md
created: 2026-12-16
updated: 2026-12-16
---

# 习题七 A7｜极大似然不变性与换元积分

## Original Problem｜原题

设总体 $X$ 的密度函数为

$$
f(x;\theta)=\begin{cases}\frac{x}{\theta}e^{-x^2/(2\theta)},&x>0,\\0,&\text{其他}.\end{cases}
$$

其中 $\theta>0$ 未知，记 $\mu_2=E(X^2)$，$p=P(X>1)$。$X_1,\ldots,X_n$ 是来自该总体的简单随机样本，求参数 $\theta,\mu_2,p$ 的极大似然估计量。

## Wrong Idea｜真实疑问与错误

- 不知道求 $p,\mu_2$ 的 MLE 是否还要重新构造似然函数；随后理解了先估计原始参数、再代入派生参数。
- 已自述求出 $\theta$ 的 MLE，但未展示该部分完整计算，不能据此判断答案正确。
- 不会把 $p,\mu_2$ 写成 $\theta$ 的函数。
- 手写换元令 $u=x^2/(2\theta)$，反解 $x=\sqrt{2\theta u}$，但求微分时漏掉内层导数 $2\theta$，导致化简错误。
- 主动提出用表格分部积分，这是适用方法。

## Correct Idea｜正确解法

$$
L(\theta;x)=\theta^{-n}\prod x_i\exp\left(-\frac{\sum x_i^2}{2\theta}\right).
$$

$$
\ell'(\theta)=-\frac n\theta+\frac{\sum x_i^2}{2\theta^2}.
$$

导数先正后负，最大值点为 $\hat\theta=\sum X_i^2/(2n)$。

由 MLE 不变性，若 $\eta=g(\theta)$，则 $\hat\eta=g(\hat\theta)$，无需再次求导。

令 $u=x^2/(2\theta)$，整体替换 $x\,dx/\theta=du$、$x^2=2\theta u$：

$$
p=\int_1^\infty\frac{x}{\theta}e^{-x^2/(2\theta)}dx=e^{-1/(2\theta)}.
$$

$$
\mu_2=2\theta\int_0^\infty ue^{-u}\,du=2\theta.
$$

其中 $\int ue^{-u}du=-(u+1)e^{-u}+C$，可用表格分部积分法。

若选择逐项换元，正确微分是

$$
dx=\tfrac12(2\theta u)^{-1/2}(2\theta)du.
$$

最终：

$$
\hat\mu_{2,MLE}=\frac1n\sum X_i^2,\qquad
\hat p_{MLE}=\exp\left(-\frac{n}{\sum X_i^2}\right).
$$

## Trigger / Exam Warning｜防错

派生参数先按概率、期望定义求真实函数关系，再替换参数；换元优先寻找整体因子，反解根号时别漏链式法则。

## Personal Summary｜个人总结

实际疑问：“是不是还是会得到一个theta的值啊”“我不会把它们转换成p还有miu2”“为什么我这个miu2的化简好像不对”。已讲解参数变换、整体换元及漏乘内层导数的原因，尚未展示完整独立复做。

## Retest｜复测

不看答案推导 $P(X>a)$ 的 MLE（$a>0$）；重新计算 $E(X^2)$，分别用整体换元与逐项换元验证。
