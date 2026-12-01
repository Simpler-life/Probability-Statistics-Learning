---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 4
topic: [Variance, Covariance, Correlation]
tags: [Multivariate Normal, Covariance Matrix, Linear Combination]
difficulty: medium
exam_priority: high
status: learning
source: ["黄炜等《概率论与数理统计》教材，习题4 B33"]
related: []
created: 2026-12-01
updated: 2026-12-01
---

# 习题四 B33｜三维正态向量与线性变换

## Problem｜原题（据教材核对）
$(X_1,X_2,X_3)^T\sim N(a,B)$，
$$
a=(0,0,1)^T,\qquad B=\begin{pmatrix}1&2&-1\\2&16&0\\-1&0&4\end{pmatrix}.
$$
(1) 写各分量分布；(2) 判断两两相关性及独立性；(3) $Y_1=X_1-X_2,\ Y_2=X_3-X_1$，求 $(Y_1,Y_2)^T$ 的分布。

## Correct Solution
$X_1\sim N(0,1)$，$X_2\sim N(0,16)$，$X_3\sim N(1,4)$。
$$
\rho_{12}=\frac12,\quad\rho_{13}=-\frac12,\quad\rho_{23}=0.
$$
$X_1,X_2$ 正相关且不独立，$X_1,X_3$ 负相关且不独立，$X_2,X_3$ 不相关且**独立**（多维联合正态的子向量仍联合正态；零协方差等价于独立）。

令 $A=\begin{pmatrix}1&-1&0\\-1&0&1\end{pmatrix}$，$Y=AX$，所以 $Y\sim N(Aa,ABA^T)$。
$$
E(Y)=(0,1)^T,\quad\operatorname{Var}(Y_1)=1+16-4=13,
$$
$$
\operatorname{Var}(Y_2)=4+1-2(-1)=7,
$$
$$
\operatorname{Cov}(Y_1,Y_2)=(-1)-1-0+2=0.
$$
因此
$$
Y\sim N\left(\begin{pmatrix}0\\1\end{pmatrix},\begin{pmatrix}13&0\\0&7\end{pmatrix}\right).
$$
$Y_1,Y_2$ 也独立（联合正态且协方差为零）。

## Key Questions｜本轮真实疑问
- “为什么相关系数 0 可以确定 2 和 3 独立？不是只能确定不相关吗？”——一般随机变量确实只能得不相关；必须加**联合正态**前提。
- “老师有讲过吗？我可以直接用这个结论吗？”——此前 AI 指向 Chap04 课件多维正态性质；课程页码未在本次资料复核，引用时须以实际课件为准。
- 先前 AI 曾把协方差结果写为 $-0$，应统一写 $0$。

## Personal Summary｜个人总结
本人能主动指出“零相关通常不推出独立”这一条件漏洞，并追问课程允许引用的定理；这是提问证据，不等于独立完成 B33。待复测。
