---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 4
topic: [Variance, Covariance, Correlation]
tags: [Normal Distribution, Zero Correlation, Dependence]
difficulty: medium
exam_priority: high
status: learning
source: ["黄炜等《概率论与数理统计》教材，习题4 B29"]
related: []
created: 2026-12-01
updated: 2026-12-01
---

# 习题四 B29｜各自正态与联合正态的区别

## Problem｜原题（据教材核对）
$X\sim N(0,1)$，$Y$ 与 $X$ 独立，$P(Y=1)=p$、$P(Y=-1)=1-p$，$0<p<1$；令 $\xi=XY$。(1) 证明 $\xi\sim N(0,1)$；(2) 求 $\rho_{X,\xi}$ 并判断相关性和独立性。

## Correct Solution
由 $X$ 的对称性，$-X$ 与 $X$ 均标准正态。对任意 $t$：
$$
F_\xi(t)=pP(X\le t)+(1-p)P(-X\le t)=\Phi(t).
$$
又 $E(X)=E(\xi)=0$，$\operatorname{Var}(X)=\operatorname{Var}(\xi)=1$，且 $X^2$ 与 $Y$ 独立，故
$$
\operatorname{Cov}(X,\xi)=E(X^2Y)=E(X^2)E(Y)=2p-1,\quad \rho_{X,\xi}=2p-1.
$$
$p<1/2$ 时负相关，$p=1/2$ 时不相关，$p>1/2$ 时正相关。
尽管 $p=1/2$ 时不相关，**$X,\xi$ 始终不独立**，因 $|\xi|=|X|$ 恒成立；例如事件 $\{|X|\le1\}$ 和 $\{|\xi|\le1\}$ 相同，概率严格在 0 与 1 之间，无法满足独立性。

## Exam Recognition
“分别正态”不等于“联合二维正态”；不能仅由零协方差推独立。对特殊函数约束可用共同事件反证独立性。

## Personal Summary｜个人总结
本题经 AI 完整讲解；相关性与独立性的差异是后续 B33 追问的背景。未提供独立解答或复测证据。
