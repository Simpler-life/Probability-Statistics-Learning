---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 B3, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 B3

## 题意与参考解法

二维正态总体 $N(0,0;1,1;\rho)$，抽取10对独立同分布样本。求使 $a\sum_{i=1}^{10}(X_i+Y_i)^2\sim\chi^2(n)$ 的 $a,n$。

线性组合仍为正态，协方差为 $\rho$，故 $X_i+Y_i\sim N(0,2(1+\rho))$。当 $\rho>-1$ 时，独立标准正态平方和给出：

$$
\frac{\sum_{i=1}^{10}(X_i+Y_i)^2}{2(1+\rho)}\sim\chi^2(10).
$$

因此 $a=1/[2(1+\rho)],n=10$。若允许退化情形 $\rho=-1$，和恒为零，不存在正自由度的解。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
