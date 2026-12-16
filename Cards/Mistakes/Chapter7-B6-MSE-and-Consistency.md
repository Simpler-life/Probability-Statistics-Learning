---
type: mistake
subject: Probability and Mathematical Statistics
chapter: Chapter 7
topic: ["均方误差最优化、相合性"]
tags: [MSE, bias, variance, consistency, LLN]
difficulty: medium
exam_priority: high
status: review
source:
  - "黄炜等《概率论与数理统计》（第二版），习题七，P257；2026-12-10 作业，2026-12-16 学习对话"
related:
  - Cards/Concepts/Modes-of-Convergence.md
created: 2026-12-16
updated: 2026-12-16
---

# 习题七 B6｜均方误差优化与相合性

## Original Problem｜原题

设总体 $X$ 的密度函数为

$$
f(x;\theta)=\begin{cases}\theta^{-1}e^{-x/\theta},&x>0,\\0,&\text{其他}.\end{cases}
$$

其中 $\theta>0$ 未知，$X_1,\ldots,X_n$ 是来自总体 $X$ 的简单随机样本。

（1）证明：样本均值是 $\theta$ 的矩估计量，也是极大似然估计量。

（2）在形如 $c\sum_{i=1}^nX_i$ 的估计中求 $c$，使其在均方误差准则下最优。

（3）判断由（2）得到的估计量是否为 $\theta$ 的相合估计量。

## Wrong Idea｜真实首次作答

- 不理解第二问是选择估计量的系数，而非再次寻找总体参数的 MLE。
- 手写 MSE 时将偏差平方写成 $[E(T)-T]^2$，误把估计量当成真实参数；正确是 $[E(T)-\theta]^2$。
- 提示后独立完成期望、方差代入、对 $c$ 求导，得到 $c=1/(n+1)$。
- 第三问写出依概率收敛定义的起步式，但认为不知道真实 $\theta$ 就不能证明相合性。
- 第一问照片上可见正确的样本均值结论；完整证明未全部展示。

## Correct Idea｜正确解法

$X\sim\operatorname{Exp}(1/\theta)$，$E(X)=\theta,\operatorname{Var}(X)=\theta^2$。

（1）矩方程 $\theta=\bar X$；对数似然 $\ell=-n\ln\theta-\sum x_i/\theta$，导数先正后负，最大点 $\hat\theta_{MLE}=\bar X$。

（2）设 $T_c=c\sum X_i$，独立性给出 $\operatorname{Var}(T_c)=c^2n\theta^2$，期望线性给出 $E(T_c)=cn\theta$。

$$
\operatorname{MSE}(T_c)=E[(T_c-\theta)^2]
=\theta^2[nc^2+(nc-1)^2].
$$

固定 $n,\theta$，对 $c$ 优化。令 $g(c)=nc^2+(nc-1)^2$，则

$$
g'(c)=2n(n+1)c-2n,\quad g''(c)=2n(n+1)>0.
$$

$$
c^*=\frac1{n+1},\qquad T_n=\frac{\sum X_i}{n+1}.
$$

（3）辛钦大数定律给出 $\bar X\xrightarrow{P}\theta$，因此

$$
T_n=\frac{n}{n+1}\bar X\xrightarrow{P}\theta.
$$

也可由 $\operatorname{MSE}(T_n)=\theta^2/(n+1)\to0$ 及 Markov 不等式应用于平方误差：

$$
P(|T_n-\theta|\ge\varepsilon)\le\frac{\operatorname{MSE}(T_n)}{\varepsilon^2}\to0.
$$

## Trigger / Exam Warning｜防错

MSE 最小不等于无偏；本题 $E(T_n)=n\theta/(n+1)$，有限样本有偏但相合。真实参数是固定未知常数，无需知道数值即可证明符号极限。

## Personal Summary｜个人总结

实际疑问：“这个第二问是什么意思啊”“我不知道这个theta的真实值，我怎么去证明这个相合呢”。应把 MSE 优化变量 $c$ 与被估计参数 $\theta$ 区分开；证明相合是证明极限等于真实参数，而不是求真实值。

## Retest｜复测

从 MSE 定义开始不看答案复做第二、三问；再判断 $\sum X_i/(n+2)$ 的无偏性及相合性。
