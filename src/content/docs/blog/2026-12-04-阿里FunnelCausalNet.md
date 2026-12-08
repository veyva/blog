---
title: "CIKM｜阿里FunnelCausalNet：面向多档位优惠券分配的漏斗感知的转化与收入联合增益建模"
theme: default
themeName: "默认主题"
draft: false
cover: images/2026-12-04-阿里FunnelCausalNet/20261208211114.png
---

**速览1**：阿里巴巴高德团队提出 FunnelCausalNet，通过转化概率与转化条件下的订单金额进行硬漏斗耦合，构建面向多档位优惠券分配的联合转化增益与收入增益估计框架，并结合保形预测、RCT 锚定和拉格朗日优化实现预算约束下的优惠券分配。

**速览2**：在 Criteo-MT7 上，漏斗耦合使 GMV 效应估计误差降低 18%–48%；在工业级 Hotel-Coupon 多档位 RCT 上，模型在 7/7 个 ΔGMV% 评估锚点取得最高平均 ΔROI。

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261204143927.png)

## 01 论文信息
**标题**：FunnelCausalNet: Funnel-aware Joint Conversion-Revenue Uplift for Multi-tier Coupon Allocation / FunnelCausalNet 面向多档位优惠券分配的漏斗感知的转化与收入联合增益建模

**作者**：Yu Zhang、Zhihan Wang等

**期刊/会议**：CIKM

**发表时间**：2026年8月

**链接**：https://doi.org/10.1145/3799682.38408

## 02 核心问题
**预算约束下的多Treatment收入增益建模问题**。如何在多档位优惠券场景下，利用转化与条件收入之间的漏斗关系，更准确地估计用户在不同优惠券档位下的因果增益，并将估计结果用于具有明确补贴预算约束的优惠券分配。

## 03 核心要点
**利用确定性漏斗关系解决 GMV 零膨胀问题**。将 GMV 建模拆解为转化概率和转化条件下的订单金额，通过两个预测头的乘积构造 GMV 期望，而不是直接把 GMV 作为普通连续变量进行回归。

**同时建模转化增益和 GMV 增益**。模型针对不同 Treatment 分别估计转化和 GMV 的个体处理效应。两种效应分别对应用户购买概率的变化，以及用户收入的变化。论文指出对于预算有限的营销活动，真正需要优化的通常是收入增益与补贴成本之间的关系。

**利用 RCT 锚定缓解 GMV 预测的系统性偏差**。模型虽然可以较好地学习用户之间的异质性，但在 GMV 零膨胀和重尾分布下，预测的绝对收入水平可能存在系统性偏差。论文利用 RCT 各 Treatment 组的平均结果计算加性校准偏移，在模型训练完成后调整预测收入水平，不需要重新训练模型。

**引入 Split Conformal Prediction 进行不确定性评估**。针对转化和 GMV 两个目标，分别构造 CATE 预测区间，再使用 Bonferroni 方法形成两个目标的联合覆盖保证。这些区间主要用于审计、风险监控和合规评估，而不是直接作为分配优化器的输入。

## 04 研究动机
**传统 GMV 回归没有充分利用转化与收入之间的结构关系**。GMV 并不是一个普通的连续响应变量，它具有非常明显的零膨胀特征：用户不购买时，GMV 为零；只有发生转化后，才会产生正向订单金额。直接回归 GMV，需要模型同时处理是否购买和购买后消费多少两个问题，大量零值会使收入预测的统计特征受到影响。

**转化增益和收入增益的用户排序可能不一致**。转化增益最优不代表收入增益最优，当补贴预算有限时，这种排序差异可能直接导致营销资源分配偏离 GMV 优化目标。

**不同优惠券档位具有不同的转化和收入弹性**。实际优惠券营销通常存在多个优惠力度，例如不同面额、不同折扣率的优惠券。不同档位不仅会改变用户的购买概率，还可能改变购买用户的消费金额分布。

**模型估计结果需要与真实业务预算约束衔接**。不同优惠券档位具有不同的补贴成本，业务需要在总预算约束下，综合考虑每个用户的预期增量收入和对应的补贴支出。

## 05 方法思路
### 问题定义
在优惠券 RCT 试验的建模与决策问题中，每条观测样本由用户特征 $X$、离散的券档位分配 $T \in \{0, 1, \dots, K\}$、二元转化结果 $Y_c \in \{0, 1\}$ 以及非负连续成交金额 $Y_g \ge 0$ 组成。整个设定严格遵循漏斗支撑约束：一旦未发生转化（$Y_c = 0$），成交金额必然为零（$Y_g = 0$），因此正 GMV 只在转化发生后成立，条件消费金额也仅在转化人群上具有实际意义。

基于 RCT 的随机分组条件，关注每个非对照档位 $t \in \{1, \dots, K\}$ 相对于对照组的个体条件处理效应（CATE），即转化增益与 GMV 增益定义如下：

$$\tau_c^t(x) = \mathbb{E}[Y_c(t) - Y_c(0) \mid X=x], \qquad \tau_g^t(x) = \mathbb{E}[Y_g(t) - Y_g(0) \mid X=x]$$

利用全期望公式，任意档位 $t$ 的期望 GMV 还可分解为转化率与转化人群条件期望 GMV 的乘积，从而在数学上把全局量级校准与个体异质性排序、估计精度区分开来：

$$\mathbb{E}[Y_g(t)] = \mathbb{E}\Big[Y_c(t) \cdot \mathbb{E}[Y_g(t) \mid Y_c(t)=1, X]\Big]$$

在下游决策层，需要学习一条确定性分配策略 $\pi : \mathcal{X} \to \{0, \dots, K\}$，为每位用户选定对照组或某一具体券档位，同时满足全局补贴预算上限 $\sum_i c(x_i, \pi(x_i)) \le B$（其中 $c(x, k)$ 由券档位条款与业务核算口径共同决定）。策略优化通常围绕最大化期望增量 GMV $\sum_i \mathbb{E}[\tau_g^{\pi(x_i)}(x_i)]$ 或增量投资回报率代理指标 $\Delta\text{ROI}$ 展开：

$$\Delta\text{ROI} := \frac{\sum_i \hat{\tau}_g^{\pi(x_i)}(x_i)}{\sum_i \hat{c}_{i,\pi(x_i)}}$$

### 整体框架和训练目标
FunnelCausalNet 并不是单一的神经网络预测模型，而是由三个主要部分构成的完整方法框架：

**第一部分：Funnel-aware Uplift Estimation**。通过共享表示学习和双预测头，分别估计不同 Treatment 下的转化概率和条件订单金额，并通过硬漏斗组合得到 GMV 期望。

**第二部分：Uncertainty Quantification**。使用 Split Conformal Prediction 分别构造转化 CATE 和 GMV CATE 的预测区间，再利用 Bonferroni 方法控制联合覆盖率，同时利用 Top-K Conflict Screen 识别双目标排序存在冲突的用户。

**第三部分：Budgeted Multi-tier Allocation**。将 GMV Uplift 和补贴成本输入预算约束优化器，通过拉格朗日松弛实现多档位优惠券分配，并利用 RCT 数据对预测 GMV 进行加性校准。

**整体训练目标**：
$$
\mathcal{L}_{total}
=
\mathcal{L}_{conv}
+
\alpha\mathcal{L}_{val}
+
\beta\mathcal{L}_{consist}
+
\gamma\mathcal{L}_{mono}
$$

其中：
- $\mathcal{L}_{conv}$：转化预测损失。
- $\mathcal{L}_{val}$：条件订单金额预测损失。
- $\mathcal{L}_{consist}$：可选的一致性约束损失。
- $\mathcal{L}_{mono}$：可选的单调性约束损失。
- $\alpha$、$\beta$、$\gamma$ 是对应损失项的权重。

### Funnel-aware Uplift Estimation
模型的核心漏斗组合：

$$
\mu_{\mathrm{gmv}}^{(t)}(x)
=
\mu_{\mathrm{conv}}^{(t)}(x)
\mu_{\mathrm{val}}^{(t)}(x)
$$

其中：
- $\mu_{\mathrm{conv}}^{(t)}(x)$：用户在第 $t$ 档优惠券下的转化概率。
- $\mu_{\mathrm{val}}^{(t)}(x)$：用户在发生转化条件下的预期订单金额。
- $\mu_{\mathrm{gmv}}^{(t)}(x)$：用户在第 $t$ 档优惠券下的预期 GMV。

模型通过两个预测头获得前两个结果，然后将二者相乘，得到最终 GMV 预测。用共享表示学习，并针对两个任务分别构建预测头。

第一条分支是 Conversion Head：
- 预测用户在不同 Treatment 下的转化概率。
- 输出对应的转化概率。
- 使用 Bernoulli 类型的分类损失进行训练，默认实现采用 BCE-with-logits。

第二条分支是 Conditional Value Head：
- 预测用户转化后的条件订单金额。
- 只使用发生转化的用户进行训练。
- 在训练过程中使用归一化后的 log(1+GMV) 作为回归目标。
- 推理时将预测结果映射回货币金额，并采用 LogNormal 风格的均值修正。

### Uncertainty Quantification
模型同时预测转化和 GMV 两个目标，两个目标的 CATE 估计都存在不确定性。论文使用 Split Conformal Prediction 分别构建两个目标的区间，具体过程是：
1. 将数据拆分为训练集、校准集和测试集。
2. 在训练集上训练 FunnelCausalNet。
3. 在独立校准集上计算两个目标的保形校准分位数。
4. 分别得到转化 CATE 和 GMV CATE 的预测区间。
5. 通过 Bonferroni 方法形成两个目标的联合覆盖保证。

先回到 FunnelCausalNet 的任务，模型针对每个用户，预测优惠券对两个目标的增量效果：
- Conversion Uplift（转化提升）：发放优惠券后，用户转化概率增加多少。例如：+2%。
- GMV Uplift（收入提升）：发放优惠券后，用户预期 GMV 增加多少。例如：+15元。

这里有一个问题：模型预测的 +2% 和 +15 元究竟有多可靠？如果只输出一个点估计，我们只能知道模型认为效果是多少，却不知道这个预测的不确定性有多大。因此，论文进一步引入预测区间（Prediction Interval）。根据模型预测误差和校准数据，给出一个具有统计覆盖保证的范围。例如：转化提升、收入提升的预测区间分别为[+1.2%, +2.8%]、[+9 元, +21 元]。

**Split Conformal Prediction 分割保形预测**。它是一种不确定性量化方法，核心思想非常直观：不完全相信模型自己给出的预测结果，而是拿一批模型没有训练过的数据，检查模型过去预测得有多不准，再根据这些误差来确定预测区间的宽度。

**Conformal Calibration Quantile 保形校准分位数**。假设模型已经训练完成，现在拿校准集中的样本进行预测。每个样本模型预测值和样本实际观测值之间的差异，就是预测误差，并将预测误差从小到大排序。

如果希望构造一个名义覆盖率为 95% 的预测区间，就需要找到校准误差分布中对应 95% 覆盖要求的分位数。假设最终得到的校准分位数是 1.45。这意味着，在校准数据中，大约 95% 的预测误差没有超过这个阈值。那么，对于一个新的用户，如果模型预测结果为 10，便可以在点预测附近扩展一个由校准误差决定的区间。例如：模型点预测：10，校准误差阈值：1.45，最终预测区间：[8.55, 11.45]。这里的 1.45 就可以理解为保形校准分位数。

FunnelCausalNet 提到使用 CQR（Conformalized Quantile Regression，保形化分位数回归）风格的校准偏移量。CQR 不只是简单地围绕点预测对称扩展区间，而是可以结合模型预测的上下分位数，形成不对称区间。

**联合覆盖保证**。FunnelCausalNet 不是只预测一个目标，而是同时预测两个目标。假设我们分别为这两个目标构造了预测区间，每个目标的覆盖要求都是 95%。虽然两个区间各自都有 95% 的覆盖率，但两个区间各自覆盖真实值，不代表它们一定同时覆盖，因此无法保证两个区间同时覆盖各自真实值的概率也是 95%。

论文采用的方法是，将整体允许的错误概率分配给两个目标。具体来说，整体允许的错误概率 5%，转化目标分配 2.5%，GMV 目标分配 2.5%。因此，两个目标分别需要达到 97.5% 的边际覆盖率。这样做的逻辑是：转化区间没有覆盖真实值的概率不超过 2.5%，GMV 区间没有覆盖真实值的概率不超过 2.5%，两个区间至少有一个没有覆盖真实值的概率，不超过两者错误概率之和，即 5%。因此，两个区间同时覆盖各自真实值的概率至少为 95%。这就是 Bonferroni 联合覆盖保证。

整体回顾下，论文并不是单纯为了让模型多输出两个区间，而是希望将预测不确定性引入营销决策的风险监控中。假设两个用户的GMV Uplift 点预测都为+20元，但两个用户的GMV Uplift 预测区间分别为：[+18, +22]元和[-5, +45] 元。如果只看点预测，两个用户没有区别；加入预测区间之后，就能识别出预测风险较高的用户（预测区间很宽，说明模型对该用户的预测存在较大的不确定性）。

**Top-K Conflict Screen**。除区间估计外，论文还设计了一个双目标冲突检测机制，这个模块的用途是标记需要人工审查或保守处理的用户，论文中说明，这只是一个风险披露和审计工具，并不是一个经过精确校准的业务冲突分类器，主要识别三类情况：
- 转化 CATE 和 GMV CATE 的用户排序不一致。
- 两个目标的预测区间较宽，存在较大的估计不确定性。
- 用户处于预算分配的 Top-K 决策边界附近，排序容易受到预测误差影响。

### Budgeted Multi-tier Allocation
论文考虑两类业务目标：一类是最大化整体增量 GMV；另一类是优化 GMV 增益与补贴成本之间的 ROI 型指标。论文定义的 ROI 型目标为：
$$
\Delta ROI
:=
\frac{
\sum_i\hat{\tau}_{\pi(x_i)}^g(x_i)
}{
\sum_i\hat{c}_{i,\pi(x_i)}
}
$$

其中，分子是所有用户按照最终分配策略所获得的预测增量 GMV，分母是对应的预测补贴成本。该指标用于衡量单位补贴成本能够带来的增量 GMV。

使用拉格朗日松弛处理预算约束。核心思想是引入一个标量对偶变量 $\lambda$，将整体预算约束转化为带有成本惩罚的优化问题。通过更新对偶变量，逐步调整预算约束的紧张程度。当预算比较紧张时，成本惩罚会相应提高，使优化器更倾向于选择单位成本收益更高的 Treatment。其关键优势在于：给定对偶变量后，内层分配问题可以按照用户进行解耦，不需要直接对全部用户构建一个庞大的联合优化问题。

RCT Anchoring。模型预测的 GMV 可能整体偏高或偏低，即使模型对用户之间的效果排序比较准确，也不代表预测出来的 GMV 绝对数值足够准确。论文的做法不是重新训练模型，而是利用 RCT（随机对照试验）中各个实验组的真实平均 GMV，对模型预测的 GMV 水平做加性校准（Additive Shifts），然后再把校准后的增量收益交给优惠券分配优化器。

## 06 结果分析
### 数据集
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261207164319.png)

论文使用三类数据进行实验。

**Criteo-MT7：半合成多 Treatment 数据集**。默认训练集与评估集样本规模各为 10K，包含 8 个优惠券档位（对应折扣率 0%–14%）及 1 个对照组，基线转化率约为 8%。具备真实的反事实真值，可以直接使用 PEHE 衡量个体处理效应的估计误差。为了排除偏向性质疑，论文在后续压力测试中将转化率基线从 $4.6\%$ 扫到 $45.4\%$，覆盖从高零膨胀到较高转化率的不同状态。

**Hillstrom：公开 RCT 数据集**。原始实验包含三个营销分组。论文将其中两个发送营销信息的实验组合并，与不发送信息的对照组共同构成二元 Treatment，并主要采用 AUUC 指标进行评估。

**OTA Hotel-Coupon：工业级酒店优惠券 RCT 数据集**。包含约 4.98M 条总曝光记录和约 2.79M 名独立用户。在实验划分上，每次实验抽取 50K 条记录用于训练，每个置换随机种子保留约 4.93M 条记录作为测试集，并包含多个优惠券 Treatment 档位；模型评估直接采用基于 RCT 日志的期望结果指标来衡量预算分配效果。

论文也在文中阐述了现有公开基准的局限：目前不存在任何一个公开数据集，能同时满足“多档位发券分配 + 连续 GMV 真值 + 严格 RCT 随机化”。
- 非营销/半合成数据集（如 IHDP、News、TCGA、GOTV）：要么只是二元干预，要么与优惠券折扣场景不匹配。
- 主流电商 Uplift 数据集（如 Hillstrom、Lenta、MegaFon、Criteo Uplift、Lazada）：大多是“发 vs. 不发”的单档位二元实验，或对比的是渠道/品类差异而非券力度梯度。
- 多档位或链路数据集（如 Tianchi-O2O、Open Bandit、美团 MT-LIFT）：Tianchi-O2O 属于观测数据且无连续 GMV；最接近的 MT-LIFT 虽然是 5 臂外卖发券 RCT，但只有点击和转化的二元标签，缺少连续消费金额，无法训练条件客单价预测头。

### Baseline和评价指标
**基线列表**：包含 S/T/X-Learner、因果森林、普通双头网络、CFRNet、DragonNet、EFIN、DESCN 风格、ECUP 风格及 RERUM 风格模型。

**多档位扩展规范**：将原有二元处理模型扩展为分策略臂独立预测头，并将原平衡/倾向正则项改造为多臂聚合形式。其中：CFRNet 改用各档位对对照组的成对线性 MMD 均值；DragonNet 改用多分类 Softmax 交叉熵；EFIN 保留意图注意力模块并扩展分臂特征–处理交叉交互。

**排序与校准指标**： 用 AUUC_GMV 和 AUUC_CVR 衡量全数据集的增益排序质量；在具备真值的 Criteo-MT7 上额外报告 PEHE（个体效应估计误差）和 ATE error。

**工业预算前沿指标（EOM）**： 在 OTA 工业日志上，通过在策略匹配子集上使用 Hájek IPW 扫描对偶乘子 $\alpha$，绘制完整的 $(\Delta\text{GMV}\%, \Delta\text{ROI})$ 帕累托前沿以评估实际预算分配收益。

### E1：Uplift 估计质量
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208151111.png)

综合 Criteo-MT7 与 Hillstrom 的实验结果可以看出，不存在全场景通吃的单一最优模型：在多档位合成数据上，显式特征交互（如 EFIN）与漏斗耦合模型（FunnelCausalNet）在增益排序和转化个体效应估计上表现强劲，浅层或均值压缩模型（如 Causal Forest、S-Learner）则在全局 ATE 校准上占优；而在缺乏券力度档位且转化稀疏的二元公开数据 Hillstrom 上，漏斗价值头因有效样本不足而受限，收入排序类模型（RERUM、DualHeadNet）更占优势。

### E2：漏斗约束消融实验
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208151337.png)

论文在 FunnelCausalNet 骨干网络上比较了以下四种消融情况，实验在 10K、20K 和 100K 三种样本规模下开展，每种配置使用五个随机种子。
- A：Direct GMV Regression，直接对 GMV 进行回归。
- B：Soft Funnel，通过惩罚项约束漏斗关系。
- C：Hard Funnel，直接使用转化概率与条件订单金额的乘积构造 GMV。
- D：ZILN-style，使用零膨胀 LogNormal 风格的概率建模路径。

Hard Funnel 在三种样本规模下均取得最低 PEHE_GMV。相比之下，Direct GMV Regression 的漏斗违反率达到 62.4%–71.2%，说明直接回归可能产生不符合实际业务支持关系的预测结果。Soft Funnel 能够显著降低违反率，但仍然存在约 1.2%–1.3% 的漏斗违反。Hard Funnel 则通过结构约束将违反率降至 0%。ZILN 在 100K 样本下逐渐接近 Hard Funnel，但在 10K 样本下表现较差。

这里的Violation（漏斗违背 / 结构违背） 指的是：模型预测结果破坏了业务和数学上的“漏斗因果/逻辑一致性”。例如，模型预测某用户“转化概率极低 / 不转化”，却给出了较高的“预期 GMV”；或者预测“某档位发券后转化率下降了，但 GMV 却莫名升高且缺乏合理条件客单价支撑”。

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208152340.png)

**零膨胀程度压力测试**。论文进一步调整 Criteo-MT7 的基线转化率，验证不同零膨胀程度下的漏斗建模收益。在所有测试的转化率水平下，Hard Funnel 均优于 Direct GMV Regression。其中，转化率为 24.3% 时，PEHE_GMV 降低 48.3%，效果最为明显。在 $\hat{p} = 4.6\%$ 这一档，漏斗组合虽然依然优于直接回归，但相比中间最优档位出现了小幅回落。原因是 $N=20\text{K}$ 下实际转化样本只有约 900 多条（分到各干预档位后更少），导致下游条件价值头（value head）的转化正样本偏稀疏，估计方差随之上升。

### E3：作为审计层的冲突诊断
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208152851.png)

Top-$K$ 冲突筛查：在多目标优惠券排序与分配中，不同优化口径给出的用户优先级排序可能出现分歧。例如：按转化增益排在靠前位置的用户，按GMV增益却排到了后面。冲突筛查就是把这类“不同目标排序不一致、且处于预算截断边界附近”的用户筛出来，供人工审计、策略复核或监控观察使用。

注入相关性 $\rho_{\text{conf}}$：论文在合成压力测试中，人为控制转化增益信号与 GMV 增益信号之间的注入相关系数 $\rho_{\text{conf}}$。注入相关性 $\rho_{\text{conf}}$ 越大，两个目标对用户优劣的排序方向越一致，两者的“打架/冲突”反而越少。

论文通过半合成数据构造可控的冲突场景，检验 Top-K Conflict Screen 的效果。实验通过调整转化增益与 GMV 增益信号之间的注入相关性，观察冲突检测指标。实验中最高 F1 只有 0.246。因此，这个模块更适合作为决策边界附近的风险提示机制，而不是可以直接投入生产的高精度冲突分类器。

### E4：预算约束下的优惠券分配
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208153927.png)

这一实验在 Criteo-MT7 上使用 20K 样本和八个优惠券档位，比较不同的预算分配策略，主要策略包括：
- Random Allocation：随机分配。
- Top-K Allocation：按照预测增益进行排序分配。
- Funnel IP LP：基于漏斗预测结果进行 LP 优化。
- Funnel IP Anchored：结合 RCT 锚定和拉格朗日分配。

在预算比例为 5% 和 10% 时，Anchored 策略均取得最高的 ΔROI。但在预算比例扩大到 50% 时，LP 和 Top-K 在增量 GMV 方面表现更好，Anchored 策略则在 ΔROI 上略低。这说明不同的分配策略存在收益与成本之间的权衡。

### E5：联合保形覆盖率
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208205408.png)

论文分别在 Criteo-MT7 和工业 OTA 数据上验证了两个目标的区间覆盖情况。实验使用三个随机种子，MT7 使用 20K 样本，OTA 使用 50K 样本。结果显示，联合覆盖率整体高于对应的名义覆盖率。相对于理论目标，联合覆盖率超出的幅度约为 3–15 个百分点。

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208205524.png)
在 MT7 上，GMV CATE 区间的平均宽度仍然达到数千至上万货币单位的量级。在较窄的名义显著性水平下，直接使用 GMV 下界作为分配依据，容易导致优化器放弃所有发券机会。因此，论文将保形区间定位为审计和风险监控工具，而不是直接替代点估计参与优化。

### E6：计算效率与可扩展性
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208163553.png)

论文测试了不同样本规模下的模型训练、区间校准和分配优化耗时。样本量从 10K 增加到 1M，模型训练时间从约 30.7 秒增加到 324 秒。保形校准的耗时在 1M 用户时仍然只有 0.338 秒。拉格朗日分配在 1M 用户时耗时约 0.127 秒。LP 分配在 50K 样本时已经需要 11.26 秒，进一步扩大规模时出现内存不足或无法完成的问题。

### E7：工业级 Hotel-Coupon RCT 实验
论文不是只比较模型预测的 AUUC，而是通过 RCT 中随机分配结果与推荐策略的匹配记录，使用 Hájek IPW 估计策略对应的期望结果。通过改变对偶参数，获得一系列不同的预算分配策略，并构建完整的 GMV 增益与 ROI 前沿。
$$
\Delta GMV\%
=
100\frac{V_\alpha-V_{ctl}}{V_{ctl}}
$$

其 ROI 指标定义为：
$$
\Delta ROI
=
\frac{V_\alpha-V_{ctl}}{C_\alpha}
$$

其中：
- $V_\alpha$：对应分配策略下，通过 Hájek IPW 估计的平均 GMV。
- $V_{ctl}$：对照组平均 GMV。
- $C_\alpha$：对应策略下，通过 Hájek IPW 估计的平均补贴成本。
- $\alpha$：分配器使用的对偶参数。

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-04-阿里FunnelCausalNet/20261208163742.png)

FunnelCausalNet 在七个 ΔGMV% 锚点上均取得最高的种子平均 ΔROI。EFIN 在 Criteo-MT7 上取得最高 AUUC_GMV，但在工业级 OTA 的 LP 分配前沿上，FunnelCausalNet 的表现更好。

此外，论文还比较了不同模型的最大可达 GMV 增益如下。这意味着 FunnelCausalNet 不仅在所选的七个评估锚点上取得最高平均 ΔROI，还能够覆盖更激进的 GMV 增益目标区间。
- ECUP：72.2%。
- RERUM：74.7%。
- CFRNet：86.9%。
- DragonNet：83.4%。
- EFIN：61.8%。
- FunnelCausalNet：90.4%。

## 07 局限与展望
**双目标保形区间过于保守**。Bonferroni 联合覆盖与有限样本 CQR 校准带来了较高的经验覆盖率，但同时也使预测区间变宽。在极端零膨胀场景下，直接使用 GMV 的保形下界进行分配，可能导致所有用户都不发券。未来需要进一步研究更适合稀疏转化和重尾 GMV 的不确定性评估及校准方法。

**组件实验尚未实现完整的全因子消融**。论文分别研究了漏斗结构、分配策略等组件，但没有通过完整的全因子实验彻底拆分模型架构、RCT 锚定、保形诊断和分配优化各自的独立贡献。

论文最后明确提出了三个未来研究方向：
- Continuous-dose Extensions：将当前离散优惠券档位扩展到连续优惠力度建模。
- Doubly Robust Calibration：在转化样本稀疏的情况下，探索双重稳健校准方法。
- Broader Public or Online Validation：通过更多公开数据集和线上实验验证模型的泛化能力。

## 论文摘要
优惠券营销活动旨在同时提升用户转化率和收入，但商品交易总额 GMV 继承了转化行为与条件订单金额之间的确定性漏斗结构，通常具有零膨胀和重尾分布特征。论文提出 FunnelCausalNet，一种 Uplift 估计方法，通过漏斗组合关系，将二元转化预测头与非负条件价值预测头进行耦合。

在明确的 RCT 识别、漏斗支持、收敛速率差异以及跨预测头协方差控制假设下，本文推导了一个理想化的渐近领先阶 MSE 比值比较，识别出一种能够通过漏斗组合降低点估计方差的统计条件。需要指出的是，该结论属于特定条件下的机制性启发，并不意味着共享表示神经网络实现必然具有这一优势。在此基础上，本文为两个结果变量的 CATE 分别构建边际 Split Conformal 预测区间，并通过 Bonferroni 联合方法提供双数值联合覆盖保证，将其作为审计和监控区间。同时，本文设计了基于拉格朗日方法的预算约束分配器，利用 RCT 锚定的估计结果进行补贴感知的 ROI 核算。

在具有 Oracle 个体处理效应的半合成多档位 Criteo-MT7 数据集上，FunnelCausalNet 的平均 GMV AUUC 与表现最好的特征交互基线相差不超过一个随机种子的标准差。在受控的漏斗耦合消融实验中，相较于直接 GMV 回归，在不同零膨胀程度下，GMV 效应估计误差降低了 18%–48%。在经过脱敏处理的工业级 Hotel-Coupon RCT 日志上，每个随机种子拥有约 490 万条留出曝光记录。通过符合 RCT 设计的 Expected Outcome Metric 评估并扫描完整 LP 前沿，FunnelCausalNet 在 10%–60% 的七个相关评估锚点上均取得最高的种子平均 ΔROI。作者将这一结果视为描述性的前沿一致性，而不是独立评估点上的统计显著性证据。在正样本稀疏的公开二元消费基准上，以收入为导向的排序模型可能优于 Uplift 曲线代理指标。论文明确指出了 FunnelCausalNet 的适用场景边界。