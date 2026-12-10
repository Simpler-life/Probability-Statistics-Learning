---
type: problem
subject: Probability and Mathematical Statistics
chapter: Chapter 6
topic: [Sampling distributions]
tags: [normal, sampling-distribution]
difficulty: medium
exam_priority: high
status: review
source: ["教材习题六 B2, pp. 218–220"]
related: []
created: 2026-12-10
updated: 2026-12-10
---

# 习题六 B2

## 题意与参考解法

正态总体 $N(\mu,\sigma^2)$，独立同分布样本容量9，$\bar X,S^2$ 为样本均值与方差。八问：

| 统计量 | 分布 |
|---|---|
| $3(\bar X-\mu)/\sigma$ | $N(0,1)$ |
| $3(\bar X-\mu)/S$ | $t(8)$ |
| $\sum_{i=1}^9(X_i-\bar X)^2/\sigma^2$ | $\chi^2(8)$ |
| $\sum_{i=1}^9(X_i-\mu)^2/\sigma^2$ | $\chi^2(9)$ |
| $9(\bar X-\mu)^2/\sigma^2$ | $\chi^2(1)$ |
| $9(\bar X-\mu)^2/S^2$ | $F(1,8)$ |

第1问标准化；第2、3问使用正态样本均值与方差的抽样定理；第4问为9个独立标准正态平方和；第5、6问分别是第1、2问平方。

第7问：$2(X_1-X_2)^2/[(X_3-X_4)^2+(X_5-X_6)^2]$。三个差独立且均为 $N(0,2\sigma^2)$；分别标准化平方后构成独立卡方 $U\sim\chi^2(1),V\sim\chi^2(2)$，原式即 $(U/1)/(V/2)\sim F(1,2)$。

第8问：令 $Y_1=(X_1+X_2+X_3)/3,Y_2=(X_4+X_5+X_6)/3$。求两组离均差平方和之比。各组离均差平方和除以 $\sigma^2$ 后分别服从 $\chi^2(2)$，且独立，因此比值服从 $F(2,2)$。

## 复习任务

遮住参考解法，独立重做；说明所用分布的条件、独立性及自由度。

## Personal Summary｜个人总结

个人学习反馈另存私人学习报告；本卡仅保留技术解法。
