---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 B11, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 B11

## 题意与参考解法

两个等方差正态总体各独立抽取容量7的样本，样本方差 $S_1^2,S_2^2$。求使 $P(\max\{S_1^2/S_2^2,S_2^2/S_1^2\}>c)=0.05$ 的 $c$。

令 $F=S_1^2/S_2^2\sim F(6,6)$，因为两个标准化样本方差分别是独立的 $\chi^2(6)$ 除以6。又 $1/F\sim F(6,6)$。必有 $c>1$（否则概率为1）。事件 $F>c$ 与 $1/F>c$ 即 $F<1/c$ 互斥，因此概率可直接相加；再由同分布知两事件概率相等。

$$
0.05=P(F>c)+P(1/F>c)=2P(F>c).
$$

故 $c=F_{0.025}(6,6)\approx5.82$（上侧分位数）。

注意：互斥只保证相加，不保证概率相等；自由度交换后相同才保证倒数与原变量同分布。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
