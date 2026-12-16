---
type: mistake
subject: Probability and Mathematical Statistics
chapter: Chapter 7
topic: ["矩估计、极大似然估计"]
tags: [moments, MLE, integration, symmetry, boundary]
difficulty: medium
exam_priority: high
status: review
source:
  - "黄炜等《概率论与数理统计》（第二版），习题七，P253–254；2026-12-10 作业，2026-12-16 学习对话"
related:
  - Cards/Concepts/Expectation-Variance-and-Conditional-Expectation.md
created: 2026-12-16
updated: 2026-12-16
---

# 习题七 A3｜矩估计与极大似然估计的三类错误

## Original Problem｜原题

设 $X_1,\ldots,X_n$ 是来自下列总体 $X$ 的简单随机样本，求各总体中未知参数 $\theta$ 的矩估计量和极大似然估计量，并对所获得的样本值求参数的矩估计值和极大似然估计值。

（1）

$$
f(x;\theta)=\begin{cases}2^{-\theta}\theta x^{\theta-1},&0<x<2,\\0,&\text{其他},\end{cases}\quad\theta>0.
$$

样本：0.45, 0.2, 0.5, 0.47, 0.35, 1.63, 0.14, 0.06, 0.89, 0.34。

（2）

$$
f(x;\theta)=\frac{1}{2\theta}e^{-|x|/\theta},\quad x\in\mathbb R,\ \theta>0.
$$

样本：-0.05, -0.47, 0.01, -0.03, -0.18, 1.65, -0.64, -1.05, 0.41, -0.19。

（3）

$$
f(x;\theta)=\begin{cases}(2-\theta)^{-1},&\theta\le x<2,\\0,&\text{其他},\end{cases}\quad\theta<2.
$$

样本：0.95, 0.63, 1.69, 1.97, 0.84, 1.81, 0.53, 0.35, 1.34, 0.82。

## Wrong Idea｜真实作答与疑问

- （1）首次计算一阶矩得到 1，无法反解参数；具体首次积分未展示，漏乘 $x$ 是可能原因而非已证实的错误。提示后正确计算 $E(X)$ 并反解。
- （1）手写似然把 $\prod x_i^{\theta-1}$ 写成 $x^{n(\theta-1)}$；取对数把 $-n\theta\ln2$ 写成 $-n\theta$；关于 $\theta$ 求导时又把 $n\ln x$ 写成 $n$。
- （1）反解后不知道如何处理 $\sum\ln x_i$，以为估计量需要化成样本矩 $A_k,B_k$。
- （2）识别指数分布的思路有价值，但将正负半轴的一阶矩错误相加得到 $2\theta$，未利用奇函数抵消；MLE 的连乘、取对数、求导已正确写出。
- （3）用户表示已做完并请求完整答案，但未展示手写过程，不推断具体错误。

## Correct Idea｜正确解法

### （1）一阶矩与内部极值

$$
E(X)=2^{-\theta}\theta\int_0^2 x^\theta\,dx=\frac{2\theta}{\theta+1}.
$$

$$
\hat\theta_{MM}=\frac{\bar X}{2-\bar X}.
$$

$$
L(\theta;x)=2^{-n\theta}\theta^n\prod_{i=1}^n x_i^{\theta-1}.
$$

$$
\ell(\theta)=-n\theta\ln2+n\ln\theta+(\theta-1)\sum_{i=1}^n\ln x_i.
$$

令 $\ell'=-n\ln2+n/\theta+\sum\ln x_i=0$，且 $\ell''=-n/\theta^2<0$，得到

$$
\hat\theta_{MLE}=\frac{n}{n\ln2-\sum_{i=1}^n\ln X_i}.
$$

样本和为 5.03，均值 0.503；矩估计值 0.336005，MLE 值 0.577244。

### （2）对称分布与二阶矩

$f$ 为偶函数，$xf(x)$ 为奇函数，$E(X)=0$，不能识别参数。$|X|\sim\operatorname{Exp}(1/\theta)$，故 $E(X^2)=2\theta^2$。

$$
\hat\theta_{MM}=\sqrt{\frac{1}{2n}\sum X_i^2}.
$$

$$
\ell(\theta)=-n\ln(2\theta)-\frac{\sum |x_i|}{\theta}.
$$

其导数为 $(\sum |x_i|-n\theta)/\theta^2$，先正后负，因此

$$
\hat\theta_{MLE}=\frac1n\sum |X_i|.
$$

样本平方和 4.6956，绝对值之和 4.68；矩估计值 0.484541，MLE 值 0.468。

### （3）参数控制支撑集

$X\sim U(\theta,2)$，故 $E(X)=(\theta+2)/2$，$\hat\theta_{MM}=2\bar X-2$。

对合法样本，

$$
L(\theta;x)=\begin{cases}(2-\theta)^{-n},&\theta\le x_{(1)},\\0,&x_{(1)}<\theta<2.\end{cases}
$$

非零范围内 $\ell'(\theta)=n/(2-\theta)>0$，因此 $\hat\theta_{MLE}=X_{(1)}=\min_i X_i$。

样本和 10.93，矩估计值 0.186，MLE 值 0.35。

## Trigger / Exam Warning｜防错

- 总体矩是 $\int x^kf(x)\,dx$，不是密度归一化积分；一阶矩不含参数则换高阶矩。
- 样本值不同，不能把连乘写成单个样本的幂；$\ln\prod a_i=\sum\ln a_i$，$\ln a^b=b\ln a$。
- MLE 是样本的函数即可，不要求写成样本矩；求导时样本固定。
- 支撑集含参数时先写非零范围，再判断内部或边界最大值。

## Personal Summary｜个人总结

实际疑问：“theta都被消掉了，怎么反解啊”“里面的x的那一坨我不知道怎么处理”。已讨论一阶矩失效、样本函数的形式及边界极值；（2）的 MLE 手写结果正确。（3）未核验个人推导。

## Retest｜复测

闭卷重新完成三小问，尤其重新计算对称密度的一、二阶矩并解释为何均匀分布不能只令导数为零。
