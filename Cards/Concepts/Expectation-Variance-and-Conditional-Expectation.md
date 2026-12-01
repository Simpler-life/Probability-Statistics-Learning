---
type: concept
subject: Probability and Statistics
topic: [Expectation, Variance, Conditional Expectation]
tags: [Variance, Total Expectation, Covariance]
difficulty: medium
exam_priority: high
status: review
related: []
created: 2026-11-01
updated: 2026-11-01
---
# 期望、方差与条件期望的计算

## 核心结论
- $E[(X-a)^2]=\operatorname{Var}(X)+(E[X]-a)^2$；当 $a\ne E[X]$ 时严格大于方差。
- 全期望公式： $E[Y]=E[E(Y\mid X)]$。
- 独立且二阶矩存在必然推出协方差为零；协方差非零可以直接否定独立性，但协方差为零通常不能推出独立。

## 典型题
- $X\sim U(0,1)$，且 $Y\mid(X=p)\sim B(5,p)$： $E(Y)=E(5X)=5/2$。
- $\operatorname{Var}(\xi)=\operatorname{Var}(\eta)=1$、相关系数 $1/2$，$X=4\xi/3+\eta$、$Y=\xi-\eta$： $\operatorname{Cov}(X,Y)=1/6\ne0$，故不独立。

## Personal Summary｜个人总结
本轮做了条件期望、方差最小化与协方差判断练习。条件期望题的 AI 曾先误报选项 B 后改正为 A；该错误属于 AI，不是用户错题。

## 2026-12-01 增补：方差、协方差与独立性（习题四 B25、B26、B29、B33、B35）

### 一、方差的基本推导与常见分布
- 一般公式：$\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)+2\operatorname{Cov}(X,Y)$，来自展开 $E[((X-E X)+(Y-E Y))^2]$；只有协方差为零时才能直接相加。
- 连续型：$\operatorname{Var}(X)=\int(x-E X)^2f_X(x)\,dx=E(X^2)-[E(X)]^2$。
- $U(a,b)$ 方差 $(b-a)^2/12$ 源于上述积分，不是额外假设。
- 指示变量 $I\in\{0,1\}$ 且 $P(I=1)=p$ 时，$I^2=I$，故 $\operatorname{Var}(I)=p-p^2=p(1-p)$；$n$ 次独立试验计数 $S=\sum I_i$ 的方差为 $np(1-p)$。
- 常数倍方差：$\operatorname{Var}(cX)=c^2\operatorname{Var}(X)$；独立同分布平均值 $\bar X$ 的方差为 $\sigma^2/n$。

### 二、积分拆分 ≠ 随机变量独立
若 $D=[a,b]\times[c,d]$，且被积函数可写为 $g(x)h(y)$，则
$$
\iint_Dg(x)h(y)\,dx\,dy
=\left(\int_a^bg(x)\,dx\right)\left(\int_c^dh(y)\,dy\right).
$$
这是积分区域及函数形式带来的代数拆分，无须随机变量独立。反之，期望乘积公式 $E(XY)=E(X)E(Y)$ 由独立性保证，**不应仅凭矩形区域推出**。

### 三、相关与独立的条件
- 独立且二阶矩存在 $\Longrightarrow \operatorname{Cov}(X,Y)=0$；反向一般不成立。
- **联合二维正态**下，零协方差与独立等价；多维正态的任意子向量仍联合正态。
- 各自正态不等于联合正态（参见 B29）；不能用“两个边际都正态”加“零相关”直接推出独立。
- 协方差双线性：$\operatorname{Cov}(aX+bY,Z)=a\operatorname{Cov}(X,Z)+b\operatorname{Cov}(Y,Z)$，可以计算线性组合矩阵 $ABA^T$。

### 本轮相关原题
- [B25](../Problems/Chapter4-B25-Dependence-and-Squared-Independence.md)
- [B26](../Problems/Chapter4-B26-Dice-Count-Covariance.md)
- [B29](../Problems/Chapter4-B29-Normal-Marginals-Not-Joint-Normal.md)
- [B33](../Problems/Chapter4-B33-Multivariate-Normal-Linear-Transform.md)
- [B35](../Problems/Chapter4-B35-Normal-Sample-Mean.md)

### Personal Summary｜个人总结（本次真实提问追加）
- “这个是怎么求的啊，不是用积分吗”——本人希望知道均匀分布方差公式的积分来源。
- “为什么叫是矩形就把积分拆开，这个积分能拆开不是需要两者是独立没有纠缠的吗”——需明确区分积分运算法则与随机变量独立。
- “老师好像没有给二项分布的方差的公式”——需能从 0-1 变量独立求和自行推导。
- “相关系数是0……不是只能确定不相关吗”——本人能指出一般结论，但需检验能否正确使用联合正态的附加前提。
- 这些是问答中的学习问题而非闭卷测验成绩，暂不能标记为已掌握。
