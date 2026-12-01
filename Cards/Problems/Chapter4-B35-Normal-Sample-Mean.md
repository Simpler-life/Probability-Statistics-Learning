---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 4
topic: [Variance, Covariance, Correlation]
tags: [Normal Sample Mean, Variance Scaling, Standardization]
difficulty: medium
exam_priority: high
status: learning
source: ["黄炜等《概率论与数理统计》教材，习题4 B35"]
related: []
created: 2026-12-01
updated: 2026-12-01
---

# 习题四 B35｜正态样本均值超过阈值

## Problem｜原题（据教材核对）
某地区成年男子身高 $X$（cm）服从 $N(170,144)$，独立抽选 4 人，求平均身高超过 176 cm 的概率。

## Correct Solution
令 $X_i$ 为四人的身高，独立同分布 $N(170,144)$；样本均值 $\bar X=\frac14\sum_{i=1}^4X_i$。
$$
E(\bar X)=170,\quad
\operatorname{Var}(\bar X)=\frac1{4^2}\sum_{i=1}^4\operatorname{Var}(X_i)=\frac{4\cdot144}{16}=36.
$$
因独立正态之线性组合仍正态，$\bar X\sim N(170,36)$，故
$$
P(\bar X>176)=P\left(\frac{\bar X-170}{6}>1\right)=1-\Phi(1)\approx0.1587.
$$

## Exam Recognition
若 $X_i$ 独立同分布 $N(\mu,\sigma^2)$，则 $\bar X\sim N(\mu,\sigma^2/n)$；方差的系数平方与 $n$ 项相加要同时考虑。

## Personal Summary｜个人总结
本轮 AI 给出了完整解题过程，还提出为何方差是 $144/4$ 而非 $144/16$ 的检验问题；本人尚未作答，不能标记理解已验证。
