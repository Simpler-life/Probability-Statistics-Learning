---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 5
topic: [Convergence in Probability]
tags: [Uniform Distribution, Maximum, Probability Convergence]
difficulty: medium
exam_priority: high
status: learning
source: ["黄炜等《概率论与数理统计》教材，习题5 B4"]
related: []
created: 2026-12-01
updated: 2026-12-01
---

# 习题五 B4｜均匀样本最大值依概率收敛

## Problem｜原题（据教材第 194 页核对）
独立同分布随机变量序列 $\{X_n,n\ge1\}$，$X_i\sim U(0,a)$、$a>0$；令 $X_{(n)}=\max_{1\le i\le n}X_i$。证明 $X_{(n)}\xrightarrow P a$。

## Correct Solution
对任意 $0<\varepsilon<a$，因为 $X_{(n)}\le a$：
$$
P(|X_{(n)}-a|\ge\varepsilon)=P(X_{(n)}\le a-\varepsilon)
=\prod_{i=1}^nP(X_i\le a-\varepsilon)
=\left(1-\frac{\varepsilon}{a}\right)^n\longrightarrow0.
$$
当 $\varepsilon\ge a$ 时该概率为 0。故按定义依概率收敛于 $a$。

## Exam Recognition
独立样本的最大值分布：
$$
F_{X_{(n)}}(t)=[F_X(t)]^n.
$$
遇到极值依概率收敛，优先转化为“所有样本均不超过阈值”的事件，再取指数极限。

## Personal Summary｜个人总结
本轮提出习题五 B4 并接受完整讲解，没有可核实的独立尝试、错误过程或闭卷复测结果；状态仍为 learning。
