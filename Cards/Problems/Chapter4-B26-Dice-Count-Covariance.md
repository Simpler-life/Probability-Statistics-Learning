---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 4
topic: [Variance, Covariance, Correlation]
tags: [Binomial, Indicator Variables, Dependence]
difficulty: medium
exam_priority: high
status: learning
source: ["黄炜等《概率论与数理统计》教材，习题4 B26"]
related: []
created: 2026-12-01
updated: 2026-12-01
---

# 习题四 B26｜骰子计数与负相关

## Problem｜原题（据教材核对）
独立投掷均匀骰子 $n$ 次（$n\ge2$），$X,Y$ 分别为 1 点、6 点出现的次数，求相关系数并判断相关性。

## Correct Solution
第 $i$ 次的指示变量 $A_i=\mathbf1_{\{1点\}}$、$B_i=\mathbf1_{\{6点\}}$；$X=\sum_iA_i$、$Y=\sum_iB_i$。
$$
E(A_i)=\frac16,\quad A_i^2=A_i,\quad\operatorname{Var}(A_i)=\frac16-\frac1{36}=\frac5{36}.
$$
不同次试验独立，故
$$
\operatorname{Var}(X)=\operatorname{Var}(Y)=n\frac5{36}.
$$
$i\ne j$ 时 $\operatorname{Cov}(A_i,B_j)=0$；同一次投掷 1 点与 6 点互斥，$A_iB_i=0$：
$$
\operatorname{Cov}(A_i,B_i)=-\frac1{36},\qquad
\operatorname{Cov}(X,Y)=-\frac n{36}.
$$
所以
$$
\rho_{XY}=\frac{-n/36}{5n/36}=-\frac15.
$$
两者负相关（也不独立）。

## Key Questions｜本轮真实疑问
“老师好像没有给二项分布的方差公式，这个 Var 怎么算？”——应先推导 Bernoulli 方差 $p(1-p)$，再以独立求和得到 $\operatorname{Var}(B(n,p))=np(1-p)$，不需死记。不要混淆“不同次独立”与“同一次两个互斥事件”。

## Exam Recognition
同一次计数互斥、不同次独立 → 指示变量拆和 → 分成 $i=j$ 与 $i\ne j$ 两类协方差。

## Personal Summary｜个人总结
本人不愿跳过方差的由来，明确追问是否必须背二项分布公式；已得到 0-1 变量法的讲解，但未做独立复现，待复测。
