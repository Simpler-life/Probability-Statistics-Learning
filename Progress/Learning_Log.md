# Learning Log

复制以下日期段，记录当天真实的学习过程。

## YYYY-MM-DD

### Topic

### What I Learned

### What I Got Wrong

### New Insight

### Cards Updated

### Still Confused

### Next Step

## 2026-10-18｜B27 高斯积分与正态分布标准化（2026-11-01 整理入库）

### Topic

- 教材 B27：高斯型密度函数的归一化常数及右尾概率。

### What I Learned

- 已讨论高斯积分全轴公式、积分平方转二重积分、圆对称曲面与薄圆环累积体积的解释。
- 第二问已讲解识别 \(X\sim N(0,1/2)\) 并化为 \(1-\Phi(1/\sqrt2)\)；尚未确认独立掌握。

### What I Got Wrong / Knowledge Gap

- 用户表示：“这个B27我不会积分。”
- 用户表示：“我不能理解这个积分为什么是这样做的，这一点也不形象，跟我之前学的各种换元法不一样。”
- 未提供独立手写解答，不能据此认定有具体计算错误。

### New Insight

- 当前采用的直观解释是：将一元积分平方解释为三维曲面下体积，借圆对称改为同心圆薄环的求和，所得 \(r e^{-r^2}\) 再用熟悉的换元法计算。

### Cards Updated

- 已有概念卡：Cards/Concepts/Gaussian-Integral-Geometric-Intuition.md
- 新增题目卡：Cards/Problems/B27-Gaussian-Density-Normalization-and-Tail-Probability.md（含完整 B27 原题）

### Still Confused

- 尚需确认真正理解：两个一元积分的乘积为什么对应一个二重积分/体积。

### Next Step

- 用常数函数、长方体等简单例子建立乘积积分的几何直觉；随后尝试独立重做 B27。

## 2026-11-04｜第一次小测冲刺：第 1—2 章复习与大考风险标记

### 已通过本轮独立复测（不标记为未掌握）

- B1：三问独立作对；曾把互斥与独立混淆，此次已能利用 $A\subseteq C$、$BC=\varnothing$ 正确推出事件关系，书写可进一步压缩。
- A22：独立写出全概率 + 贝叶斯公式，结果 $51/128$ 正确；曾划去相反的条件方向后改正。
- A8：独立写对 CDF 四段、端点归属及 $P(1\le X<3)=0.5$，书写通过。

### 本轮首问没有思路或出错：列入大考重点

- **B18**：第（1）问一开始不知道根据连续型 CDF 在断点连续列方程，需讲解后才会；第（2）问写对分段密度，但曾错误写 $F'(1)=0$，实际上该处不可导；第（3）问独立算对 $5/8$。状态 `review`，大考先无提示重做。
- **B27**：再次明确表示不会高斯积分、找不到公式位置；本次未交独立解答，仍需复测正态密度参数匹配和尾概率标准化。状态 `learning`，最高复测优先级。

### 方法与开卷定位

- B18：教材 §2.3—2.4，重点记连续型 CDF 连续、PDF 可在分界处不连续；解题先列连续方程再分段求导。
- B27：教材 §2.4 约 58—60 页，往年 PPT 第二章 PDF 第 66、71—73 页；优先识别正态密度与标准化，高斯积分特殊结论不与普通换元混淆。
- 大考优先复测清单：`Views/Final-Review/Quiz-2026-11-04.md`。

### 仍待检测

- 当前会话尚未进行第二章全章抽查、第三章全章抽查和最终模拟测验；不能按已掌握处理。

### 2026-11-04 后续补记：§2.5 绝对值函数分布首次做错

- 用户明确反馈“把这道题放入GitHub，我第一次做错了”，题为 $X\sim U(-1,2),Y=|X|$ 求概率密度函数。
- 已创建 `Cards/Problems/Absolute-Value-of-Uniform-Variable-Piecewise-Density.md`，保存完整题意、分段 CDF/PDF 的标准书写、换段依据及期末无提示复测任务。
- 用户尚未给出第一次具体错误过程，不臆测其所错步骤。
- 大考清单 `Views/Final-Review/Quiz-2026-11-04.md` 已加入该题。
- B27 后续独立手写两问正确，已不属于“完全不会”，但需再做参数变式。

### 2026-11-04 §2.5 补记：平方变换 CDF/PDF 漏写完整分段

- 原题：$X\sim U(-2,2)$、$Y=X^2$，用户独立算对支持区间和中间公式，但只给出了区间内的 CDF/PDF，未直接补全其他分段。
- 用户明确确认错因：“没有直接写完所有情况”。此外 PDF 中的 $1/(4\sqrt y)$ 仅适用于 $0<y<4$。
- 已新增 `Cards/Mistakes/Squared-Uniform-Variable-Incomplete-Piecewise-Answer.md` 并加入大考索引。下次重点查最终答案是否完整，而非反复讲已会的变换与求导。


### 2026-11-04｜第二章综合抽查：CDF/PDF 规则再次混淆

- 第 1、2、3 题独立做对；第 4 题 $X\sim U(0,2),Y=(X-1)^2$ 的值域、中间 CDF 和 PDF 计算正确。
- **再犯同一书写错误：** 最终 CDF 只写 $\sqrt y$（$0\le y\lt1$）和“其他为 $0$”，把 $y\ge1$ 的分布函数误写为 $0$，正确应为 $1$。PDF 的“其他为 $0$”才适用。
- 用户再次明确要求存入 GitHub，表示“真的太容易错了”。已合并入原有 Mistake Card，而非重复创建。
- 今后要求连续两题不同变换的完整分段 CDF/PDF 无提示正确，才视为稳定修复。


### 2026-11-04｜第三章历年小测：二重积分换序的上下限写错

- 原题联合密度在 $y^2\lt x\lt4$ 区域取常数 $c$。
- 本人手写图形基本正确，但把 $x$ 的上下限 $y^2,4$ 放在外层，同时让内层 $y$ 从 $-2$ 到 $2$；误以为交换积分顺序不需重新调整积分界限。
- 真实疑问：“怎么这个积分好像有点问题啊，但是这个先算后算不是应该是一样的，可以交换的吗？”
- 已记录完整原题当前练习部分、两种合法积分写法、结果 $c=3/32$、考试检查规则和变式训练；新增 Cards/Mistakes/Curved-Region-Double-Integral-Order-and-Limits.md。
- 第（2）问 $f_Y(y)$ 仍待本人无提示完成，不能提前标为掌握。


### 2026-11-04｜第三章历年题第（2）问：边际密度遗漏非零积分区域

- 第（1）问已重新独立计算正确，得到 $c=3/32$。
- 第（2）问先写对 $f_Y(y)=\int_{-\infty}^{+\infty}f(x,y)\,dx$，但代入时忽略 $f(x,y)$ 只在 $y^2\lt x\lt4$ 非零，错误地得出常数 $3/8$。
- 正确应为 $f_Y(y)=\frac3{32}(4-y^2)$（$-2\lt y\lt2$），其他为 $0$。
- 已在原有曲线区域错题卡中单独标注第二个错误点；尚未独立复测通过。

### 2026-11-05｜第一套历年小测五问完成并归档

- 新建 `Cards/Problems/Past-Quiz-Curved-Region-Five-Part-Comprehensive.md`，整理完整题目、标准步骤、个人实际错误及开卷定位。
- 第（4）问混合型分布从无思路到独立正确；第（5）问仅凭表达式出现 X 误判不独立，仍待复测。
- 第三章 §3.4 系统梳理、第二套历年题模拟及最终测验仍待完成。


## 2026-12-01｜补录 11 月下旬习题四 B25/B26/B29/B33/B35 与习题五 B4 问答

### Topic
- 第四章：联合密度、方差/协方差、相关与独立、联合正态、正态样本均值；第五章：最大次序统计量依概率收敛。
- 已将教材原题要点、计算步骤、使用条件保存为六张题目卡，链接见下。

### What I Asked（真实学习疑问）
- 从方差定义推导 $\operatorname{Var}(X+Y)$ 与协方差项。
- B25：均匀分布方差为何能直接用 $(b-a)^2/12$，是否应该积分；矩形积分区域分离是否暗含随机变量独立。
- B26：没有预先记忆二项分布方差时，如何用 0-1 随机变量推导 $np(1-p)$。
- B33：协方差为 0 为什么能够判断 $X_2,X_3$ 独立；是否有老师讲授过的联合正态性质可直接用。
- B29：结合特殊乘积 $\xi=XY$ 分辨边际正态与联合正态。
- B35 与第五章 B4 已得到完整讲解，但未提交个人无提示解答。

### Evidence and Status
- 真实证据仅为提问、辨析和 AI 完整讲解；**无本轮独立闭卷答题、得分或复测结果**，均暂列待复测；不得据卡片数量判断已掌握。
- 相关概念卡增补：[Expectation-Variance-and-Conditional-Expectation](../Cards/Concepts/Expectation-Variance-and-Conditional-Expectation.md)（保留原 Personal Summary）。

### Cards
- [习题四 B25](../Cards/Problems/Chapter4-B25-Dependence-and-Squared-Independence.md)
- [习题四 B26](../Cards/Problems/Chapter4-B26-Dice-Count-Covariance.md)
- [习题四 B29](../Cards/Problems/Chapter4-B29-Normal-Marginals-Not-Joint-Normal.md)
- [习题四 B33](../Cards/Problems/Chapter4-B33-Multivariate-Normal-Linear-Transform.md)
- [习题四 B35](../Cards/Problems/Chapter4-B35-Normal-Sample-Mean.md)
- [习题五 B4](../Cards/Problems/Chapter5-B4-Uniform-Sample-Max-Convergence.md)

### Next Step / Review
- 最小复测：不看笔记，独立推导 0-1 分布方差与 B26 协方差，并解释 B25 的两类“拆分”以及 B33 的联合正态前提。
- 建议在 2026-12-02 做首次短测；若完成后再安排 +3/+7 天变式复测。考试/作业 DDL 未从本轮核实。
