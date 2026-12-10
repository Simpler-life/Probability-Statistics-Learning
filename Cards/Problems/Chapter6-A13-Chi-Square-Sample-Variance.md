---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 A13, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 A13

## 题意与参考解法

正态总体 $N(\mu,\sigma^2)$，容量25，均值与方差未知。求 $P(S^2/\sigma^2\le0.577)$。

$$
U=\frac{24S^2}{\sigma^2}\sim\chi^2(24).
$$

故所求为 $P(U\le13.848)\approx0.05$。教材采用上侧分位数，$\chi^2_{0.95}(24)\approx13.848$。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
