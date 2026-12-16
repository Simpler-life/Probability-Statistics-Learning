---
type: mistake
subject: Probability and Mathematical Statistics
chapter: Chapter 7
topic: ["超几何分布与整数参数极大似然"]
tags: [hypergeometric, binomial-approximation, integer-MLE]
difficulty: medium
exam_priority: high
status: review
source:
  - "黄炜等《概率论与数理统计》（第二版），习题七，P257；2026-12-10 作业，2026-12-16 学习对话"
related:
  - Cards/Problems/Chapter4-B18-Without-Replacement-Conditional-vs-Marginal-Probability.md
created: 2026-12-16
updated: 2026-12-16
---

# 习题七 B2｜捕捞估计：不放回抽样与整数极值

## Original Problem｜原题

设湖中有 $N$ 条鱼（未知），现钓出 $r$ 条，做上记号后放回湖中，一段时间后，再钓出 $S$ 条（$S\ge r$），结果发现其中 $t$ 条有记号，试用极大似然法估计湖中鱼的数量 $N$。以下记 $s=S$。

## Wrong Idea｜真实首次作答

单条鱼带标记概率 $r/N$ 正确，但将第二次捕捞各次当成独立试验，构造 $L(N)=(1-r/N)^{s-t}(r/N)^t$，取对数并求导得到 $rs/t$。模型没有考虑同批捕捞不放回，也未考虑参数为整数。

用户进一步追问教材答案为何是取整，以及 $N$ 足够大时能否近似为二项分布。后者是有条件的正确直觉。

## Correct Idea｜精确解法

假设鱼充分混合、等可能抽取、第二批不放回。令 $T$ 为第二批标记鱼条数，则 $T\sim H(N,r,s)$：

$$
L(N)=P_N(T=t)=\frac{\binom rt\binom{N-r}{s-t}}{\binom Ns},\quad N\ge r+s-t,\ N\in\mathbb N.
$$

可行相邻整数（$N>r+s-t$）比较：

$$
\frac{L(N)}{L(N-1)}
=\frac{(N-r)(N-s)}{N(N-r-s+t)}.
$$

$$
\frac{L(N)}{L(N-1)}\ge1
\iff rs\ge Nt.
$$

因此 $t>0$ 时可取教材答案

$$
\hat N=\left\lfloor\frac{rs}{t}\right\rfloor.
$$

若 $rs/t$ 为整数且前一整数可行，两者并列最大；若 $t=0$ 且 $r,s>0$，没有有限 MLE。

## Why / Trigger｜模型辨析

超几何分布：总体 $N$，其中 $M$ 个目标，随机不放回取 $n$ 个，目标数 $K$ 的分布为

$$
P(K=k)=\frac{\binom Mk\binom{N-M}{n-k}}{\binom Nn},\quad
\max(0,n+M-N)\le k\le\min(M,n).
$$

$$
E(K)=nM/N,\quad
\operatorname{Var}(K)=np(1-p)\frac{N-n}{N-1},\quad p=M/N,\ N>1.
$$

二项分布要求独立重复试验。不放回时，已抽中一条标记鱼后下一条的条件概率为 $(r-1)/(N-1)$。当抽样比例足够小，可近似二项分布，连续放宽后的近似极值正是 $rs/t$；不能无条件将它作为精确整数 MLE。

## Personal Summary｜个人总结

实际疑问：“这个N的数量足够多不就近似成每次都是二项分布吗”“超几何分布到底是什么样子的分布呢”。应保留大总体近似的直觉，同时先辨别抽样方式及参数空间。

## Retest｜复测

不放回抽取 20 件中 5 件次品的总体里的 4 件，写恰好两件次品的概率；再用 $r=8,s=10,t=3$ 独立推导捕捞整数 MLE。
