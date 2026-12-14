---
title: "arXiv｜滴滴Multi-Treatment-DML：个人信贷风险优化中带单调性约束的多维连续处理因果估计"
theme: default
themeName: "默认主题"
draft: false
cover: "images/2026-12-14-滴滴Multi-Treatment-DML/20261214124512.png"
---

**速览1**：滴滴出行团队针对消费信贷中多维连续授信决策存在强混杂偏差与金融单调性约束的痛点，提出结合表征解耦、Tweedie 损失与单调约束的 Multi-Treatment-DML 框架。

**速览2**：该方法在 Twins、Jobs、Lazada 公开基准及滴滴个人信贷数据集上显著提升校准度与增量排序表现，并在覆盖 200 万以上用户的线上信贷系统实现累计利润提升 10%。

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124501.png)

## 01 论文信息
**标题**：Multi-Treatment-DML: Causal Estimation for Multi-Dimensional Continuous Treatments with Monotonicity Constraints in Personal Loan Risk Optimization / 面向个人信贷风险优化中带单调性约束的多维连续处理因果估计

**作者**：Kexin Zhao, Bo Wang 等

**期刊/会议**：arXiv 2025

**发表时间**：2025年08月

**链接**：https://arxiv.org/abs/2508.02183

## 02 核心问题
论文聚焦个人信贷额度、利率与期限多维连续决策场景，研究如何在缺乏随机实验且存在强混杂偏差的观测数据上，同时实现因果纠偏、长尾零膨胀建模与严格风险单调性约束。

## 03 核心要点
**扩展双重机器学习（DML）至任意维度的连续处理空间，并融合三元潜因子解耦。** 论文构建倾向网络将用户干预前协变量解耦为相互正交的工具因子、混杂因子与调整因子，并采用多层正交正则化防止表征重叠，从而在多维连续信贷决策下有效消除由用户信用资质引发的选择偏差。

**引入 Tweedie 分布损失函数与线性敏感度因果网络，攻克零膨胀分布与业务单调性难题。** 针对信贷本金与风险指标高度零膨胀与长尾分布的特性，论文采用 Tweedie 损失替代常规均方误差；同时通过倾向网络动态预测各维度敏感度系数，在因果网络中构造显式线性单调结构，确保额度上调必然不降低风险预测。

**结合交叉拟合实现无偏估计，并在离线基准与超 200 万用户的信贷线上系统验证业务价值。** 论文通过样本哈希划分实现神经网络架构下的双折交叉拟合以降低过拟合偏差，离线在 Twins、Jobs 与信贷实测数据集上表现优异，线上嵌入中长期 LTV 优化闭环后实现累计利润提升 10%。

## 04 研究动机
**信贷场景难以开展随机对照试验，观测日志存在严重内生性混杂。** 在消费金融风控实践中，受限于高额资金损失风险与漫长的还款观察周期，平台无法对用户随机分配授信额度、利率和借款期限。历史额度与定价策略均由风控规则依据用户信用资质定向授出，导致观测样本中的处理分配与潜在风险高度相关，直接建模会严重高估或扭曲真实因果效应。

**传统因果与连续剂量模型大多局限于单维离散设定或依赖无偏假设。** 现有主流方法如元学习器、TARNet、DragonNet 等主要面向二值或离散干预；而 DRNet、VCNet 虽然引入分桶或变系数网络以处理连续剂量效应，但仍主要假设数据来自无混杂的随机实验场景，无法直接适配包含额度、利率、期限等多维连续处理的信贷观测数据。

**现有单调神经网络偏黑盒且缺乏面向金融风控的强可解释性。** 金融监管与风控决策要求模型输出必须严格符合业务常识（例如提高授信额度不应导致违约风险下降），而 UMNN、LMN 等通用单调网络依赖复杂结构或权重约束，可解释性有限，难以直接拆解各授信要素对风险与 LTV 变化的边际贡献。

## 05 方法思路
### 问题定义
论文基于 Rubin 潜在结果框架，在满足 SUTVA、条件独立性与正性假设的个人信贷观测数据集中形式化多维连续因果估计任务。

其中：
- $X \in \mathbb{R}^D$：表示干预前观测到的用户协变量特征（如历史用信成本、逾期次数、累计还款额等）
- $T \in \mathbb{R}^K$：表示 $K$ 维连续金融授信决策向量（如授信额度、利率与期限，典型取值为 $K=3$）
- $Y \in \mathbb{R}$：表示观测到的信贷响应结果（如实际动用本金或风险损失）

在双重机器学习框架下，因果网络通过结合基线预测与经敏感度参数加权的处理残差变化输出最终反事实预测结果：

$$
\hat{Y}_{\text{final}} = f_{\text{linear}}(K, \Delta T) + \hat{Y}
$$
其中：
- $\hat{Y} = \mathbb{E}[Y \mid X]$：由倾向网络根据用户特征预测的基准结果
- $\Delta T = T - \hat{T}$：实际授信向量与倾向网络预测处理均值 $\hat{T} = \mathbb{E}[T \mid X]$ 之间的正交残差向量
- $K$：由倾向网络动态估计的各维度单调敏感度系数向量
- $f_{\text{linear}}(K, \Delta T)$：参数化单调线性映射函数，保证任意处理分量增加时预测结果严格单调非减

### 整体框架
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124503.png)

如图 2 所示，Multi-Treatment-DML 由左侧倾向网络（Propensity Network）、右侧因果网络（Causal Network）与右下交叉拟合模块协同构成。训练样本经哈希划分层拆分为互不重叠的两折子集，分别用于训练倾向网络与因果网络并交换交叉拟合。倾向网络通过共享底层与解耦层抽取出三组正交表征，分别预测多维处理期望、基线结果与敏感度系数；因果网络再将处理残差与敏感度系数相乘并叠加基线预测，输出满足业务单调性约束的最终结果。

图 1 进一步展示了个人信贷场景中协变量、三类潜因子与授信决策及结果之间的因果结构关系：

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124502.png)

### 倾向网络与因子解耦
倾向网络假设全部观测特征可被解耦为三类互不重叠的潜在表征，即仅影响处理的工具因子 $I$、同时影响处理与结果的混杂因子 $C$，以及仅影响结果的调整因子 $A$。模型先用共享底层抽取公共特征，再分别解码出三类潜因子，并以表征层正交正则化（RLO）约束各解码层权重向量的余弦相似度趋近于零：

$$
\mathcal{L}_{\text{RLO}} = \cos(\bar{W}_I, \bar{W}_C) + \cos(\bar{W}_C, \bar{W}_A) + \cos(\bar{W}_A, \bar{W}_I)
$$
其中：
- $\bar{W}_I, \bar{W}_C, \bar{W}_A$：分别对应工具因子、混杂因子与调整因子解码层的权重向量
- $\cos(\cdot, \cdot)$：两个权重向量之间的余弦相似度函数

在因子解耦基础上，模型拼接工具因子与混杂因子 $\omega = \mathrm{Concat}(I, C)$ 经多头预测网络拟合多维连续处理变量，同时拼接混杂因子与调整因子 $\Phi = \mathrm{Concat}(C, A)$ 预测基线结果：

$$
\mathcal{L}_{\text{treatment}} = \frac{1}{N} \sum_{i=1}^{N} \sum_{k=1}^{K} \ell(T_{i,k}, \hat{T}_{i,k})
$$
其中：
- $N$：训练样本总数，$K$ 为连续处理维度数
- $T_{i,k}, \hat{T}_{i,k}$：第 $i$ 个样本在第 $k$ 维处理的真实取值与倾向网络预测值

$$
\mathcal{L}_{\text{outcome}} = \frac{1}{N} \sum_{i=1}^{N} \ell(Y_i, \hat{Y}_i)
$$
其中：
- $Y_i, \hat{Y}_i$：第 $i$ 个样本的真实观测结果与基线结果预测值

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124504.png)

针对信贷数据中本金与风险值在零点大量堆积且右尾极长的分布特征（图 3），常规误差损失难以充分刻画零膨胀分布，论文进一步采用指数参数 $\rho = 1.9$ 的 Tweedie 损失函数训练结果预测分支：

$$
\mathrm{Tweedie} = \frac{1}{N} \sum_{i=1}^{N} \left( Y_i \frac{\hat{Y}_i^{1-\rho}}{1-\rho} - \frac{\hat{Y}_i^{2-\rho}}{2-\rho} \right)
$$
其中：
- $Y_i, \hat{Y}_i$：真实观测结果与模型预测结果
- $\rho$：Tweedie 分布幂指数参数，论文中设为 1.9 以适配零膨胀长尾金融分布

### 因果网络、单调性约束与交叉拟合
因果网络接收倾向网络基于全部三类潜因子拼接特征 $\Upsilon = \mathrm{Concat}(I, C, A)$ 动态预测的敏感度系数 $K$。为避免敏感度膨胀及因子共线性挤占效应，模型对敏感度向量施加 L2 正则化约束，并用 Tweedie 损失监督最终单调叠加预测输出：

$$
\mathcal{L}_{K\text{-reg}} = \frac{1}{N} \sum_{i=1}^{N} \|K_i\|^2
$$
其中：
- $K_i$：第 $i$ 个样本对应的多维处理敏感度系数向量

$$
\mathcal{L}_{\text{final}} = \frac{1}{N} \sum_{i=1}^{N} \ell(Y_i, \hat{Y}_{\text{final}, i})
$$
其中：
- $\hat{Y}_{\text{final}, i}$：因果网络结合基线预测与单调增量后输出的最终结果预测值

联合训练的总损失由倾向处理损失、基线结果损失、最终因果结果损失及两项正则共同构成，并配合两折互不重叠的数据哈希交叉拟合完成两轮训练与结果平均，有效抑制端到端神经网络的过拟合偏差：

$$
\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{treatment}} + \mathcal{L}_{\text{outcome}} + \mathcal{L}_{\text{final}} + \lambda_{\text{RLO}}\mathcal{L}_{\text{RLO}} + \lambda_{K}\mathcal{L}_{K\text{-reg}}
$$
其中：
- $\lambda_{\text{RLO}}, \lambda_{K}$：分别控制表征正交正则与敏感度正则项权重的超参数

## 06 结果分析
### 数据集
实验采用三组公开基准数据集（Twins、JOBS 与 Lazada）以及滴滴个人信贷平台的大规模真实金融数据集。Twins 与 JOBS 为因果推断经典半合成与就业培训基准，Lazada 为电商场景存在强选择偏差的营销数据集；真实信贷数据集包含用户在授信前后的多维特征、连续授信方案（额度、利率、期限）以及本金动用额与风险损失等零膨胀长尾响应变量。

### Baseline与评价指标
论文选取七类经典与前沿基线方法，并在消融实验中进一步对比原生 DML 及其渐进改进变体：

- **S-Learner / T-Learner / X-Learner**：经典元学习器框架，分别通过单模型拼接、双分支分治及反事实残差插补估计处理效应。
- **TARNet / DragonNet**：面向观测数据的经典表征平衡神经网络与联合倾向得分正则化网络。
- **EFIN**：显式特征交互感知的在线营销增量网络。
- **DML / DML-NN / DML-NN-ICA**：消融对比基线，分别对应开源 econml 库原生 DML、神经网络版 DML 以及引入三元解耦的 DML 变体。

评价指标按任务性质划分：在含反事实真值的 Twins 数据集使用 Root-PEHE 与平均处理效应绝对误差；在无反事实真值的 Jobs 与 Lazada 使用政策风险、已处理组平均处理效应误差及 Qini AUUC；在个人信贷工业数据集上额外采用衡量校准度的 PCOC（预测与观测均值比，越接近 1 越好）及 Qini AUUC。

### 公开基准数据集对比结果
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124505.png)

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124506.png)

在 Twins 数据集上，Multi-Treatment-DML（MTDML）取得最优个体与平均估计精度，Root-PEHE 为 0.323 ± 0.002，ATE 误差降至 0.011 ± 0.001，大幅领先所有基线。在 Jobs 数据集上同样取得最低政策风险（0.221 ± 0.009）与最低 ATT 误差（0.064 ± 0.024）。

在 Lazada 数据集上，MTDML 的政策风险（0.993 ± 0.000）与最优区间接近（S-Learner 为 0.990，X-Learner 为 0.985）；在 ATT 误差上为 0.043（优于 TARNet 的 0.075 与 DragonNet 的 0.071，与 X-Learner 持平，但高于 EFIN 的 0.017 及 T-Learner、S-Learner 的 0.042）；在 Qini AUUC 上为 0.018（与 DragonNet 持平，高于 T-Learner、TARNet 与 EFIN 的 0.002，但低于 S-Learner 的 0.099 与 X-Learner 的 0.054），整体表现处于中等且具竞争力的水平；同时只有 MTDML 能够原生扩展至任意维度的连续处理设定。

### 信贷数据集单调性可视化与纠偏分析
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124507.png)

图 4 展示了高信用分群 A 与中等信用分群 B 在不同授信额度变化量下的风险增量曲线。随着额度增量上升，两组用户的风险增量均呈现严格单调递增的线性趋势，且中等信用分群 B 的斜率明显更陡峭（敏感度显著高于高信用人群），与金融风控业务直觉高度一致，印证了模型已有效剥离历史信用混杂偏差。

### 个人信贷消融实验与二值化对比结果
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124508.png)

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124509.png)

线上业务消融实验（表 3）显示，从原生 DML（PCOC 为 1.07，Qini AUUC 为 0.103）逐步升级至神经网络版本 DML-NN（0.165）、加入三元因子解耦的 DML-NN-ICA（0.168），再到引入 Tweedie 损失的完整版 DML-NN-ICA-Tweedie 后，PCOC 精准收敛至 1.002 且 Qini AUUC 跃升至 0.187，证实三大核心模块均带来正向增益。

为与现有仅支持二值处理的基线公平对比，表 4 将信贷额度是否上调简化为二值处理。结果显示，MTDML 的 Qini AUUC 达到 0.243，显著超越所有对比模型（次优 S-Learner 为 0.214、TARNet 为 0.203）；同时其 PCOC 为 1.100，相比普遍低估（0.825 至 0.891）的基线方法更接近理想校准值 1.0。

### 线上信贷决策闭环部署与 A/B 收益
![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124510.png)

![](https://raw.githubusercontent.com/veyva/blog/HEAD/src/content/docs/blog/images/2026-12-14-滴滴Multi-Treatment-DML/20261214124511.png)

团队将该模型上线部署至服务超过 200 万用户的线上信贷决策系统（图 5），通过候选授信方案生成、多维因子建模（联合估计 GMV 与本金损失反事实灵敏度）与三个月中长期 LTV 优化，在保留一定比例流量探索与样本回流迭代的基础上，多个线上实验版本均取得相对基线策略累计利润提升 10% 的稳定业务收益。

## 07 局限与展望
**后续将进一步拓展架构在更复杂金融因果结构中的应用深度。** 论文在结论部分指出，Multi-Treatment-DML 已验证了多维连续处理与单调性约束在信贷风险与长期价值优化中的有效性；未来工作将进一步探索该框架在更广泛金融业务场景中的落地，并持续增强模型对更复杂金融因果结构的建模与应对能力。

## 论文摘要
在个人信贷平台中，优化授信额度、利率与借款期限对于管理借款人风险与生命周期价值（LTV）至关重要。然而，对这些连续、多维度的处理变量进行反事实估计面临着显著挑战：风控限制与漫长的还款周期往往使随机试验无法实施，从而迫使模型依赖存在偏差的观测数据。现有因果方法主要面向二值或离散处理，难以应对连续且多维的设定。此外，金融领域知识明确要求处理与结果之间满足可证明的单调关系（例如风险随授信额度上升）。

为填补上述空白，论文提出了 Multi-Treatment-DML，一种基于双重机器学习（DML）的新型框架，用于：（1）对观测数据进行纠偏以实现因果效应估计；（2）处理任意维度的连续处理变量；（3）在处理与结果之间强制施加单调性约束，确保模型严格符合业务领域要求。在公开基准数据集与真实工业数据集上的大量实验证明了该方法的有效性。此外，在真实个人信贷平台上开展的线上 A/B 测试进一步验证了 Multi-Treatment-DML 在实际信贷运营中的卓越实用价值。
