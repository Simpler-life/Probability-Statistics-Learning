---
type: mistake
subject: Probability and Mathematical Statistics
chapter: Chapter 7
topic: ["离散总体矩与似然"]
tags: [moments, discrete, frequency, estimator-notation]
difficulty: medium
exam_priority: high
status: review
source:
  - "黄炜等《概率论与数理统计》（第二版），习题七，P257；2026-12-10 作业，2026-12-16 学习对话"
related:
  - Cards/Mistakes/Chapter7-A3-Moment-and-Likelihood.md
created: 2026-12-16
updated: 2026-12-16
---

# 习题七 B3｜总体矩与样本矩不能混用

## Original Problem｜原题

设总体 $X$ 具有如下概率分布律：

| $X$ | $a_1$ | $a_2$ | $a_3$ |
|---|---|---|---|
| $p$ | $\theta$ | $(1-\theta)/2$ | $(1-\theta)/2$ |

从总体 $X$ 中取得样本容量为 $n$ 的样本 $X_1,\ldots,X_n$，记其中取 $a_1,a_2,a_3$ 的个数分别为 $n_1,n_2,n_3$，其中 $n_1+n_2+n_3=n$，求参数 $\theta$ 的矩估计量和极大似然估计量。

## Wrong Idea｜真实首次作答

把总体矩写成 $n_1a_1\theta+n_2a_2(1-\theta)/2+n_3a_3(1-\theta)/2$，又令其等于 $\sum X_i$，漏掉样本均值分母 $n$。MLE 的连乘、对数、求导及反解全部正确。另询问 hat 何时加、为何答案保留 $\bar X$ 不展开。

## Correct Idea｜正确解法

总体期望的权重是理论概率，不是样本出现次数：

$$
E(X)=\frac{2a_1-a_2-a_3}{2}\theta+\frac{a_2+a_3}{2}.
$$

样本均值的权重才是实际频率：

$$
\bar X=\frac{n_1a_1+n_2a_2+n_3a_3}{n}.
$$

令理论矩等于样本矩，反解：

$$
\hat\theta_{MM}=\frac{2\bar X-a_2-a_3}{2a_1-a_2-a_3}.
$$

可将 $\bar X$ 展开；二者等价。若 $2a_1=a_2+a_3$，一阶矩不能识别参数，改用二阶矩（对于三个互异取值，二阶矩系数不为零）。

对独立样本，

$$
L(\theta)=\theta^{n_1}\left(\frac{1-\theta}{2}\right)^{n_2+n_3}.
$$

$$
\ell'(\theta)=\frac{n_1}{\theta}-\frac{n_2+n_3}{1-\theta}.
$$

$$
\hat\theta_{MLE}=\frac{n_1}{n}.
$$

内部二阶导数为负；若允许 $\theta=0,1$，全无或全是 $a_1$ 时分别在端点取得最大值。

## Trigger / Exam Warning｜防错

- 总体矩 $\sum a_kp_k$ 与样本矩 $\sum a_kn_k/n$ 分开写。
- 真实参数不加帽子；求解出的估计量加帽子，代入观察值后为估计值。
- 题中频数给出时可以展开样本均值，不必强行展开。

## Personal Summary｜个人总结

实际疑问：“这个hat我不知道到底什么时候加上，最后再加是不是就够了”“为什么这个答案不带入这个X一bar呢”。本题实际错误是总体矩混入频数、样本矩漏除 $n$；MLE 手写正确。

## Retest｜复测

设 $P(X=1)=\theta,P(X=3)=1-\theta$，10 次中分别出现 4、6 次，独立写出总体矩、样本矩及两种估计。
