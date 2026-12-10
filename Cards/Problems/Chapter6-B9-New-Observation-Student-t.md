---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 B9, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 B9

## 题意与参考解法

标准正态总体的8个独立样本，$\bar X$ 为均值，$S^2$ 为样本方差，$X_9$ 为新增独立样本。求 $Y=\frac{2\sqrt2}{3}\frac{\bar X-X_9}{S}$ 的分布。

$\bar X-X_9\sim N(0,9/8)$，故 $Z=\frac{2\sqrt2}{3}(\bar X-X_9)\sim N(0,1)$。$U=7S^2\sim\chi^2(7)$。正态样本均值与样本方差独立，且新增样本与原样本独立，所以 $Z,U$ 独立。

$$
Y=\frac{Z}{\sqrt{U/7}}\sim t(7).
$$

若差的顺序反向，因 t 分布对称，结论不变。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
