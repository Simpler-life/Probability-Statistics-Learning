---
type: mistake
subject: Probability and Mathematical Statistics
chapter: Chapter 7
topic: ["无偏性、MLE、对数样本平均相合性"]
tags: [unbiasedness, MLE, consistency, LLN, log-integral]
difficulty: medium
exam_priority: high
status: review
source:
  - "黄炜等《概率论与数理统计》（第二版），习题七，P257–258；2026-12-10 作业，2026-12-16 学习对话"
related:
  - Cards/Mistakes/Chapter7-B6-MSE-and-Consistency.md
created: 2026-12-16
updated: 2026-12-16
---

# 习题七 B7｜未知参数不妨碍无偏性与相合性证明

## Original Problem｜原题

设总体 $X$ 的密度函数为

$$
f(x;\theta,\lambda)=\begin{cases}\frac{\lambda x^{\lambda-1}}{\theta^\lambda},&0<x<\theta,\\0,&\text{其他}.\end{cases}
$$

其中 $\theta>0,\lambda>0$，$X_1,\ldots,X_n$ 是来自总体 $X$ 的简单随机样本。

（1）$\lambda=3$，$\theta$ 为未知参数，求 $\theta$ 的矩估计量，并判断其是否为 $\theta$ 的无偏估计，说明理由。

（2）$\theta=3$，$\lambda$ 为未知参数，求 $\lambda$ 的极大似然估计量，并判断其是否为 $\lambda$ 的相合估计，说明理由。

## Wrong Idea｜真实作答

- 起初不知道怎样求“参数的均值”，没有区分固定参数和随机估计量。
- 第一问手写正确得到 $E(X)=3\theta/4$、$\hat\theta=4\bar X/3$，并正确证明无偏。
- 第二问手写正确得到 $\hat\lambda=n/(n\ln3-\ln\prod X_i)$，未写极大值验证和相合性证明。
- 再次疑惑不知道真实参数如何证明相合性；后来用自己的话概括“把X一bar变成X（利用大数定律）”，需纠正为变成 $E(X)$，不是 $X$。

## Correct Idea｜正确解法

（1）当 $\lambda=3$：

$$
E(X)=\int_0^\theta x\frac{3x^2}{\theta^3}dx=\frac{3\theta}{4}.
$$

令总体矩等于样本矩，得到 $\hat\theta_{MM}=4\bar X/3$。由 $E(\bar X)=E(X)$：

$$
E(\hat\theta_{MM})=\frac43\frac{3\theta}{4}=\theta.
$$

故为无偏估计。

（2）当 $\theta=3$，合法样本均在 $(0,3)$ 内：

$$
\ell(\lambda)=n\ln\lambda+(\lambda-1)\sum\ln x_i-n\lambda\ln3.
$$

$\ell'(\lambda)=n/\lambda+\sum\ln x_i-n\ln3$，$\ell''=-n/\lambda^2<0$，因此

$$
\hat\lambda=\frac1{\ln3-\frac1n\sum_{i=1}^n\ln X_i}.
$$

令 $Y_i=\ln X_i$，仍独立同分布。期望绝对可积，由分部积分：

$$
E(\ln X)=\frac{\lambda}{3^\lambda}
\left[\frac{x^\lambda\ln x}{\lambda}-\frac{x^\lambda}{\lambda^2}\right]_0^3
=\ln3-\frac1\lambda.
$$

因 $\lambda>0$，$x^\lambda\ln x\to0$（$x\to0^+$）。也可令 $Y=\ln(3/X)$，由尾概率直接证明 $Y\sim\operatorname{Exp}(\lambda)$，故 $E(Y)=1/\lambda$。

由辛钦大数定律与连续映射（极限分母 $1/\lambda>0$）：

$$
\hat\lambda\xrightarrow{P}
\frac1{\ln3-E(\ln X)}=\lambda.
$$

所以相合。

## Trigger / Exam Warning｜防错

- 无偏性：计算 $E(\hat\theta)$，不是计算未知参数的均值。
- 相合性：将估计量整理成样本平均的连续函数，利用大数定律 $\frac1n\sum h(X_i)\xrightarrow{P}E[h(X)]$；要求期望绝对存在，外层函数在极限点连续。
- 不能写成 $\bar X=X$ 或 $\bar X=E(X)$；这里是依概率收敛。
- 不需要知道参数的具体数值；第二问真正未知的是 $\lambda$，而 $\theta=3$ 已知。

## Personal Summary｜个人总结

实际疑问：“这个参数的均值应该如何求呢”“这个真实的参数theta怎么得到我都不知道”“所以theta实际上就是把X一bar变成X（利用大数定律）求的”。已讲解正确替换为总体期望，第一问与第二问的估计量均有正确手写证据；相合性证明尚需独立复做。

## Retest｜复测

已知 $E(X^2)=2/\theta$、$\theta>0$，样本独立同分布，证明 $2/(\frac1n\sum X_i^2)$ 相合；再闭卷复做 B7 的对数期望积分。
