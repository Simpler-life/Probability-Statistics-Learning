---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 A11, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 A11

## 题意与参考解法

设 $X_i\sim N(0,1)$，$i=1,\ldots,16$，独立同分布。求五个统计量的分布。

1. $\bar X\sim N(0,1/16)$，因为 $\operatorname{Var}(\bar X)=16/16^2$。
2. $\sum_{i=1}^{16}X_i^2\sim\chi^2(16)$。
3. $3X_1/\sqrt{\sum_{i=2}^{10}X_i^2}\sim t(9)$：分子标准正态，分母为独立卡方除以自由度后开根。
4. $(X_1+X_2)/\sqrt{X_3^2+X_4^2}\sim t(2)$：分子除以 $\sqrt2$ 标准化，分母相应除以 $\sqrt2$。
5. $\bar X-X_1\sim N(0,15/16)$，因为

$$
\operatorname{Cov}(\bar X,X_1)=\frac1{16}\sum_{i=1}^{16}\operatorname{Cov}(X_i,X_1)=\frac1{16}.
$$

故方差为 $1/16+1-2/16=15/16$。注意均值含有 $X_1$，不能假定二者独立。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
