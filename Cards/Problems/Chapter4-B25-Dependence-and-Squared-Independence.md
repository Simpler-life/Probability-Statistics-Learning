---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 4
topic: [Variance, Covariance, Correlation]
tags: [Joint Density, Independence, Double Integral]
difficulty: medium
exam_priority: high
status: learning
source: ["黄炜等《概率论与数理统计》教材，习题4 B25"]
related: []
created: 2026-12-01
updated: 2026-12-01
---

# 习题四 B25｜相关与平方变换后的独立性

## Problem｜原题（据教材核对）
随机变量 $(X,Y)$ 的联合密度为
$$
f(x,y)=\begin{cases}\frac14(1+xy),&|x|<1,\ |y|<1,\\0,&\text{其他}.\end{cases}
$$
(1) 计算 $X,Y$ 的相关系数，判断独立性和相关性；(2) 对 $X^2,Y^2$ 重复上述判断。

## Correct Solution｜标准解法
边际密度 $f_X(x)=f_Y(x)=1/2$（$-1<x<1$），故 $E(X)=E(Y)=0$，$\operatorname{Var}(X)=\operatorname{Var}(Y)=1/3$。

$$
E(XY)=\frac14\iint_{(-1,1)^2}(xy+x^2y^2)\,dx\,dy=\frac19.
$$

因此 $\operatorname{Cov}(X,Y)=1/9$，$\rho_{XY}=1/3$；相关，故不独立。

$$
E(X^2Y^2)=\frac14\iint_{(-1,1)^2}(x^2y^2+x^3y^3)\,dx\,dy=\frac19,
$$

$E(X^2)=E(Y^2)=1/3$，所以 $\operatorname{Cov}(X^2,Y^2)=0$。这**仅证明不相关**；独立需另外论证。令 $U=X^2,V=Y^2$，在 $0<u,v<1$：
$$
P(U\le u,V\le v)=\frac14\int_{-\sqrt u}^{\sqrt u}\int_{-\sqrt v}^{\sqrt v}(1+xy)\,dy\,dx=\sqrt{uv}.
$$
而 $F_U(u)=\sqrt u$、$F_V(v)=\sqrt v$，其他区域同样满足乘积关系，故 $U,V$ 独立。

## Key Questions｜本轮真实疑问
- “方差不是用积分吗？”——均匀分布公式 $\operatorname{Var}(U(a,b))=(b-a)^2/12$ 也是从积分推导的；本题可用 $E(X^2)=\frac12\int_{-1}^1x^2dx=1/3$。
- “矩形区域为什么能拆积分？不是要变量独立吗？”——**二重积分的分离**需要矩形区域和可分离被积函数（逐项也可），与**随机变量独立**不同；不能据此写 $E(XY)=E(X)E(Y)$。
- 还询问均匀分布方差公式在 Chap04 课件的位置（本轮未重新核验页码）。

## Exam Recognition
矩形积分区域 + 多项式可分离 → 利用奇偶性；相关系数为零后仍须单独检查独立性。

## Personal Summary｜个人总结
本人明确追问积分与均匀分布方差公式的关系，并担心“拆积分”暗中假设了独立性。这是待区分的两个概念，不是已证明能独立完成的知识。尚未提交闭卷解答；待复测。
