---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 B10, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 B10

## 题意与参考解法

来自同一正态总体 $N(\mu,\sigma^2)$ 的两个独立样本，容量分别5、9，均值 $\bar X,\bar Y$，方差 $S_1^2,S_2^2$。

(1) 求使 $a(\bar X-\bar Y)/\sigma\sim N(0,1)$ 的 $a$。差的方差为 $\sigma^2(1/5+1/9)=14\sigma^2/45$，故 $a=\sqrt{45/14}$（取正）。

(2) 求使 $b(\bar X-\bar Y)/\sqrt{S_1^2+2S_2^2}\sim t(12)$ 的 $b$。

$$
Z=\frac{\bar X-\bar Y}{\sigma\sqrt{14/45}}\sim N(0,1),\qquad U=\frac{4S_1^2+8S_2^2}{\sigma^2}\sim\chi^2(12).
$$

后者由独立的自由度4、8的卡方相加。正态样本均值与方差独立，且两组样本独立，故 $Z,U$ 独立。

$$
\frac{Z}{\sqrt{U/12}}=\sqrt{\frac{135}{14}}\frac{\bar X-\bar Y}{\sqrt{S_1^2+2S_2^2}}\sim t(12).
$$

故 $b=\sqrt{135/14}$（取正）。若不限定符号，两个系数对应负值亦成立。

关键：t 分布定义只要求独立的标准正态与卡方，不要求来自同一个样本。单样本公式是该定义的特例。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
