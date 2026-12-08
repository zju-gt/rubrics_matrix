# RubricMatrix_ARR_March

- [ ] 【qkw】整理文献调研结果，放到notion里面
- [ ] 【qkw】理解实证研究部分的文献调研结果，尤其是bias&rub。
- [ ] 【qkw】把调研结果汇报给师哥（放进notion）
- [ ] 初步**复现**GenRubric论文的实验，关注混淆矩阵实验细节
- [ ] 完成模型，数据集的选择，开始进行初步**实证研究**
  - [ ] 调研bias & rubric实证研究一般是怎么做的
  - [ ] 计划好要做哪些方面的实证研究（计划做哪些实验，例如不同模型家族）
  - [ ] 实现实证研究实验代码并运行实验
- [ ] （不急）搭建**方法**的mvp形式（三种模型，三次采样然后聚合出最好的rubric），并搭建评测脚本

## Introduction

长文写作、专业咨询、医疗问答等开放任务没有唯一答案，难以用规则验证。Rubric 范式把"好回答"拆成可检查的细粒度准则，既能支撑 LLM-as-judge 评测，也能作为 rubric-as-reward 的奖励信号。专家 rubric 质量高但成本高，难以覆盖不断扩张的任务空间，因此由 LLM 自动生成 rubric 成为必然方向，核心问题在于生成的 rubric 能否逼近潜在的真实评价标准。

一份 LLM rubric 往往只刻画了真实标准的一部分，既有遗漏也有幻觉，因此现有工作通过聚合多份 rubric 来补全，例如对同一模型多次采样取并集（xxx et al.）、让同一模型扮演不同角色分别生成（xxx et al.），或在同一模型的多份 rubric 之间交叉评价并选优（xxx et al.）。然而这些视角都来自同一个模型，方法默认它们的误差彼此独立、可以相互抵消。如果这些视角共享相同的偏好与盲区，聚合得到的"共识"就只是模型的自洽，而不是对真实标准更准确的估计。

为检验这一担忧，我们从关联程度不同的多个来源生成 rubric，涵盖同一模型的多次采样、同家族不同规模的模型、同家族的不同版本以及不同模型家族，构建带来源标签的交叉评价矩阵，并以专家评价为质量参照，度量剔除质量差异后仍然存在的同源偏好。结果表明，rubric 系统性地偏爱同源模型诱导出的回答，且偏差强度随来源关联程度递减，呈现"同模型 > 同家族 > 跨家族"的梯度；模型规模扩大与版本迭代虽提升了 rubric 质量，却没有消除家族层面的偏好与盲区。因此，在单一来源内部选优会偏离专家标准，增加同模型采样带来的收益也很快饱和。

这些现象说明，rubric 之间的一致性不等于正确性。一份 rubric 的误差可以分为所有模型共有的部分、来源特有的偏差和单次采样噪声三部分：同源重采样只能消去噪声，来源特有的偏差会在同源视角之间被一致地保留，因而在单一来源内部无法识别。聚合的收益由来源之间的独立程度决定，而不取决于 rubric 的数量。真正逼近真实标准，需要关联程度足够低的异源视角相互校验。

**方法。子矩阵的性质方法，通过子矩阵的分析来作用于rubric的聚合（其实就是通过先验来决定应该怎么挑选rubric，然后套上矩阵的故事）**

**贡献**

## 相关文献

llm-as-judge bias相关实证研究（相关性不算很高） & rubrics相关实证研究论文

| 标题                                                                                        | 链接                                                                 | 内容                                                                                                                      | 实证研究结论 |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------ |
| Learning to Judge: LLMs Designing and Applying Evaluation Rubrics _EACL Findings, 30+ cite_ | [https://arxiv.org/abs/2602.08672](https://arxiv.org/abs/2602.08672) | **1. 问题与动机：** 指出静态人工评分标准易与模型内部质量表征错位，而现有研究普遍未经验证便默认 LLM 自生成标准更可靠一致。 |

**2. 核心框架（GER-Eval）：** 提出将标准设计与应用解耦的两阶段诊断框架。生成阶段在仅任务、附语境及正负对比样例三种提示下，引导模型产出维度名称、描述、量表与评分指令；应用阶段在零/少样本设定下，跨 4 个 NLG 基准与 5 个开闭源模型，系统评估自生成、人工及跨模型标准的打分一致性、人类对齐度与迁移能力。 | **1. 生成对齐随领域分化：** 模型可产出结构化、任务感知的维度，在对话与指令任务中对齐度高（多超 80%），但在生物医学摘要等专业任务中显著下降（常低于 60%）。
**2. 可靠性—有效性权衡：** 内部打分程序稳定（零/少样本一致率 70%–90%），但在事实与知识密集型任务中偏重表层流畅度而非事实准确度，与人类相关性骤降（SumPubMed $\rho < 0.3$）。
**3. 跨模型“评估方言”：** 应用稳定性呈“自生成 > 人工 > 跨模型”；开放对话标准可跨架构迁移（$ICC \approx 0.7\text{–}0.8$），专业领域迁移近乎失效（$ICC < 0.2$）。
**4. 闭源优于开源：** GPT-4o 在标准非冗余度、内部一致性、人类对齐与跨模型泛化上整体优于 Llama 等开源模型。 |
| Self-Preference Bias in Rubric-Based Evaluation of Large Language Models (COLM 2026) | [https://arxiv.org/abs/2604.06996](https://arxiv.org/abs/2604.06996) | **1. 问题与动机：** 指出基于二元评分标准的评估（RB）虽消除了成对比较（PWC）的位置偏置与直接打分（DA）的尺度校准问题，但其是否继承 LLM 裁判的自我偏好偏置（SPB）及同族偏好此前尚无系统研究。

**2. 评测协议与指标：** 定义实例级与标准级的有害自我/同族偏好倾向比（$\text{HSPP-R}_{\text{self}} / \text{HSPP-R}_{\text{fam}}$，衡量失败项上的假阳性过估倍数）；在 5 大家族 12 个开闭源模型上，跨越客观可验证基准（IFEval、LiveCodeBench）与主观医疗基准（HealthBench，以 5 家族旗舰多数投票为参考），系统对比 SR/AR/DA/PWC 四种范式、难度分层控制、多裁判集成及混合效应回归归因。 | **1. 客观与主观标准下 SPB 均普遍存在：** 即便在完全客观可验证标准下，模型仍显著偏袒自身及同族输出，且控制生成难度与模型能力后偏置仍不消失；主观基准 HealthBench 上可造成最高约 10 分偏移，足以影响前沿排名。
**2. 范式与推理开销影响：** RB 的 SPB 显著低于 PWC 但与 DA 相当，且逐条评判（SR）偏置略高于批量评判（AR）；增加裁判推理深度（reasoning effort）虽略微提升准确率，但无法降低甚至可能放大 SPB。
**3. 缓解策略有效但无法根除：** 跨家族裁判集成可同步提升准确率并降低 SPB（主要收益来自高准确度裁判，其次为家族多样性），但因裁判间存在共性假阳性错误而难以彻底消除；过滤低裁判间一致性的评分项可有效识别并削弱高偏置标准。
**4. 偏置诱因与内在机制：** 混合效应回归显示，负向惩罚性标准及沟通、急诊转诊、全球健康等强主观主题显著放大 SPB（明显高于准确性与指令遵循维度）；机制分析表明 SPB 与模型自我识别能力及输出长度正相关，但无法仅由困惑度（熟悉度）解释。 |

现有的rubric generation方法文章

| **标题**                                                                                  | **链接**                                                             | **内容**                                                                                                                             | **评估实验细节** |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| Many Voices, One Reward: Multi-Role Rubric Generation for LLM Judging and Reward Modeling | [https://arxiv.org/abs/2607.01830](https://arxiv.org/abs/2607.01830) | **1. 问题与分析：** 指出单角色评分标准生成存在“维度盲区”这一关键失败模式，并实证分析了其引发的跨领域评判准确率波动及评分钻空子问题。 |

**2. 核心方法（MRRG）：** 提出无需训练与参考答案的多角色评分标准生成框架。通过让模型分别扮演用户、领域专家、教育者、AI 研究者和语言学家五个互补角色，独立生成带重要度权重的二元评分项，经去重合并后加权聚合为标量分，统一用于偏好评判与强化学习奖励建模。 | **1. 偏好验证评估：**

- **评测基准：** RewardBench-2、JudgeBench、PPE
- **Base 模型（生成与评判共用）：** Qwen2.5-3B-Instruct、Qwen2.5-7B-Instruct、Qwen2.5-32B-Instruct、GPT-oss-20b、GPT-oss-120b  
  **2. GRPO 训练实验：**
- **策略 Base 模型：** Qwen2.5-3B-Instruct
- **奖励模型配置：** GPT-4o 生成评分标准，gpt-oss-120b 逐条评判
- **训练数据：** WildChat 中抽取的 2,000 条开放式问题
- **评测基准：** BiGGen Bench、HealthBench-Hard |
  | ConRub-Med: Reinforcement Learning with Consensus Rubrics for Open-Ended Medical Question Answering | [https://arxiv.org/abs/2608.10996](https://arxiv.org/abs/2608.10996) | **1. 问题与分析：** 针对开放式医疗问答缺乏低成本结果验证器的问题，指出单模型生成的评分标准与临床专家存在差距，传统二元评分无法区分信息遗漏与事实错误，且在 GRPO 训练中组内奖励完全相同时会产生零优势、丧失优化方向。

**2. 核心方法（ConRub-Med）：** 提出从标准构建到策略优化的全链路改进：由三个异构模型独立生成原子评分项，经审核模型筛选仅保留三方共识项；引入三态评分（正确 +1、遗漏 0、错误 -1）以惩罚医疗错误；当完整 GRPO 组内最终奖励完全相同时，调用成对裁判进行双向位置交换比较，仅将顺序一致的偏好直接作为序列优势，不引入额外偏好损失。 | **1. GRPO 训练实验：**

- **策略 Base 模型：** Qwen3-4B-Instruct-2507（附录补充 Qwen3-32B 单次训练对比）
- **奖励模型配置：** GPT-5 Mini、Gemini 2.5 Pro、Claude Sonnet 4.5 生成候选标准，DeepSeek-V4-Pro 审核与共识聚类；Qwen3-32B 同时担任三态逐条裁判与双向成对裁判
- **训练数据：** 共 5,166 条问题（70% RaR-Medicine、20% RubricHub Medical、5% RubricHub Chat、5% RubricHub Instruction-Following），含 49,046 条内容标准与 10,332 条全局控制标准
- **评测基准：** 医疗基准为 HealthBench-Hard、MedXpertQA-Text、DiagnosisArena-MCQ、MedMCQA、PubMedQA、MMLU-Medical；泛化与能力保持基准为 WritingBench、GPQA-Diamond、IFEval-Loose **2. 评分标准质量盲评：**
- **评估设置：** 从 RaR-Medicine 抽取 17 个匹配案例，由两位医疗领域专家盲评医学有效性、原子性、临床相关性与非冗余性 |
  | Rubricon: Automated Rubric Generation and Refinement for LLM Evaluation and Training | [https://arxiv.org/abs/2610.38220](https://arxiv.org/abs/2610.38220) | **1. 问题与分析：** 人工构建评分标准成本高，而大模型直接生成的标准往往过于浅显、存在偏差，且难以对更强的未来模型保持区分度；仅靠模型自我批评或集成难以有效实现测试时扩展。

**2. 核心方法（Rubricon）：** 提出无需训练与人工标注的三阶段迭代框架（生成与选择、增补、剪枝）。通过采样强弱模型回答计算对应rubric的强弱边际（Strong-Weak Edge）差异筛选高区分度初稿，通过补缺、需求覆盖及正负向探测扩充遗漏维度，再剪除偏差与浅显项，支持多轮迭代优化。 | **1. 评分标准对齐评估：**

- **评测基准：** ProfBench、PRBench、ACE、HealthBench（专家标准对齐）；RubricBench（人类偏好对齐）
- **生成与验证模型：** GPT-5.1 生成与优化，GPT-5.1 / Llama-3.1-8B-Instruct 作为强弱示例模型，GPT-5 mini 担任验证器
- **被评响应模型：** GPT-5.2 Instant/Thinking、Claude Sonnet/Opus 4.6、Gemini 2.0 Flash-Lite / 2.5 Flash / 3 Flash / 3.1 Pro
  **2. GRPO 训练实验：**
- **策略 Base 模型：** Qwen3.5-9B
- **奖励模型配置：** Rubricon 两轮迭代生成标准，Gemini 3.5 Flash-Lite 担任训练与评测验证器
- **训练与评测数据：** HealthBench（1,204 条训练，500 条留出评测） |
  | The Coverage Selection Gap: Ranking, Not Generation, Limits LLM Rubric Construction | [https://arxiv.org/abs/2611.25557](https://arxiv.org/abs/2611.25557) | **1. 问题与分析：** 针对法律与并购尽职调查等复杂文档场景下的无参考评分标准构建，提出“覆盖-选择差距”概念，指出在有限预算下，限制标准质量的核心瓶颈在于无参考排序与筛选，而非候选生成本身。

**2. 核心方法：** 提出多轴候选生成与无参考排序框架。通过自由探索、合同义务、跨文档实体关联、事实核查与证据回溯精炼五个互补视角构建高覆盖候选池，再利用句子嵌入的局部语义复现度进行无参考排序与过滤。 | **1. 评分标准覆盖与排序评估（无 GRPO 训练实验）：**

- **评测基准：** Harvey LAB 中筛选的 20 个法律与并购尽职调查文档任务（16 个用于开发，4 个留出评测）
- **生成与等价评判模型：** gpt-5.6-sol
- **无参考排序配置：** all-MiniLM-L6-v2 冻结句子嵌入（K=5 近邻语义复现度排序，剔除底部 30%）
- **评测维度：** 基于 LLM 语义等价协议的召回率、精确率、F1、Recall@k 及覆盖-选择差距 |
  | GenRubric: Self-Evolving Rubric Generation for Scalable LLM Evaluation | [https://arxiv.org/abs/2608.29856](https://arxiv.org/abs/2608.29856) | **1. 问题与分析：** 针对人工编写评分标准成本高、现有可训练生成器依赖外部偏好标注（易受限于观察到的回答分布）的问题，探索如何仅从无标注查询中实现评分标准生成器的自我演化。

**2. 核心方法（GenRubric）：** 基于“评分标准诱导的自一致性”原则，提出自演化强化学习框架。对同一查询采样多组候选标准，分别诱导生成回答并交叉评分，结合跨标准全面性、组级区分度及条目级区分度/去冗余奖励，通过 Token 级 GRPO 实现细粒度优化。 | **1. 评分标准对齐评估：**

- **评测基准：** 700 条专家标准集（HealthBench 300 条、PRBench 金融/法律 Hard 各 150 条、ResearchRubrics 100 条），及跨领域集 ProfBench（非金融领域）
- **生成器 Base 模型：** Qwen3-4B-Base、Qwen3-8B-Base、Qwen3-14B-Base
- **评测配置：** 被评响应来自 Qwen3-4B/14B/32B/235B-A22B、Kimi-K2.5、Claude Sonnet 4.6、DeepSeek-V3.2、GPT-5.2；裁判模型为 Qwen3.5-27B（另用 GLM-5.2 复测）

**2. 生成器训练配置（SFT + GRPO）：**

- **冷启动 SFT 数据：** RubricHub 180K + 合成 27K（代码、金融、法律、深度研究）
- **GRPO 训练数据：** 从 HealthBench、PRBench、ReportBench、DeepResearch Bench、LEXam、FinanceBench 抽取的无标注查询 |
  | Deep Research as Rubric for Reinforcement Learning | [https://arxiv.org/abs/2606.01091](https://arxiv.org/abs/2606.01091) | **1. 问题与分析：** 针对开放式推理与长文本生成缺乏自动验证信号的问题，指出静态或纯提示词生成的评分标准局限于模型内部先验，缺乏外部事实依据，容易遗漏知识密集型的关键任务约束。

**2. 核心方法（DR-Rubric）：** 将评分标准构建重构为两阶段证据驱动的深度研究过程：先通过多轮智能体检索收集领域事实、结构约束与常见失败模式，再将其提炼为原子化可验证约束用于 GRPO 优化；同时支持自举（Bootstrap）迭代，由训练中的策略模型自行担任研究与标准生成角色。 | **1. GRPO 训练实验：**

- **策略 Base 模型：** Qwen3-8B-SFT（先在 1K 条 Qwen3-32B-FP8 采样的 ReAct 轨迹上 SFT）；另扩展至 Qwen3-14B、Qwen3-30B-A3B
- **奖励模型配置：** 标准来源涵盖 Benchmark 原生、GPT-5、Gemini 及策略模型自举（BS-1/2/3，基于 DeerFlow 或 ReAct 多轮检索生成），逐条二元评判取均值
- **训练数据：** 1K 条合成查询（ResearchQA 300、RaR-Science 200、HealthBench 200、RaR-Medicine 200、长文写作 100）；自举 3 轮累计 3K 实例
- **评测基准：** 智能体任务为 ResearchQA、DeepResearchBench、LocalSearchBench；专家推理为 GPQA、MMLU-Pro、MMLU（共享 Mock 检索后端，另用 Zhipu 实时搜索验证） |
  | Rubrics from the Task, Verdicts from Evidence: Pointwise Rubric Rewards with Tool-Augmented Judges | [https://arxiv.org/abs/2610.18766](https://arxiv.org/abs/2610.18766) | **1. 问题与分析：** 指出基于候选回答对比生成的评分标准易引入回答偏差、泛化性受限；纯阅读式裁判难以准确核验字数/格式等机械约束；且成对裁判仅输出相对偏好，不利于直接用于策略优化。

**2. 核心方法（ReVeR）：** 提出逐点工具增强的评分标准奖励模型。生成器仅基于指令推理产出硬性规则与分级原则；裁判独立评估单条回答，调用沙盒 Python 解释器验证机械约束、靠推理评估语义维度，并按硬性规则优先、原则打破平局的方式聚合分数；通过标签盲蒸馏构建 ReVeR-Traces 数据集并训练。 | **1. 奖励模型与标准对齐评估：**

- **评测基准：** 偏好准确率评估于 RewardBench、RM-Bench、RewardBench 2、RubricBench、JudgeBench 及 IFEval/IFBench 偏好对；专家标准匹配评估于 RubricBench（Chat 与 IF 子集）；Best-of-N 评估于 IFEval、MulDimIF（采样自 Qwen2.5-7B-Instruct）
- **RM Base 模型与训练数据：** Qwen3.5-4B；由 DeepSeek-V4-Flash 标签盲蒸馏自 HelpSteer3、UltraFeedback、Skywork-Reward、Magpie 及 IFEval-like 数据，得到 ReVeR-Traces（30K 标准轨迹 + 61K 评判轨迹）用于 SFT；生成器 RL（G-RL）在 HelpSteer2（7,118 条）上用 GRPO 训练
  **2. 下游策略训练实验（DPO & GRPO）：**
- **策略 Base 模型：** Qwen2.5-7B-Instruct
- **奖励模型配置：** ReVeR (SFT) 与 ReVeR (G-RL)（均基于 Qwen3.5-4B）
- **训练数据：** HIR-16K + 4,998 条开放式对话（来自 UltraChat、UltraFeedback、WildChat）
- **评测基准：** IFEval、IFBench、MulDimIF、Arena-Hard v1 |
  | MatrixReward: Reward from Rubric Matrix for Open-Ended Generation | [https://arxiv.org/abs/2610.00389](https://arxiv.org/abs/2610.00389) | **1. 问题与分析：** 指出开放式生成中逐点评分缺乏稳定锚点、难以体现组内相对优劣；静态先验权重无法保证对当前采样的区分度，且高相关标准易造成重复计分；线性加权聚合会使不同维度的优劣相互抵消，掩盖回答质量差异。

**2. 核心方法（MatrixReward）：** 对同一查询的组内采样回答按每条评分标准两两比较，构建“回答-标准”胜率矩阵；依据列离散度与列间相关性计算数据驱动权重，通过博弈论最小二乘法与先验权重融合；在加权归一化后的多维空间中以观测极值定义正负理想解，按到正负理想解的欧氏距离相对接近度构造标量奖励用于 GRPO 优化。 | **1. GRPO 训练实验：**

- **策略 Base 模型：** Qwen3-8B（附录补充 Qwen2.5-7B-Instruct）
- **奖励模型配置：** DeepSeek-V4-Flash 离线为每题生成 3–5 条带权评分标准；Qwen3.6-35B-A3B 担任在线成对裁判（含显式逐条与隐式单次调用两种协议）
- **训练数据：** UltraFeedback 中抽取的 2,560 条查询
- **评测基准：** AlpacaEval 2、Arena-Hard v2、WildBench、WritingBench（均使用 Qwen3.6-35B-A3B 评判） |
  | RubricHub: A Comprehensive and Highly Discriminative Rubric Dataset via Automated Coarse-to-Fine Generation | [https://arxiv.org/abs/2601.08430](https://arxiv.org/abs/2601.08430) | **1. 问题与分析：** 指出已有评分标准数据集面临人工构建难以扩展、领域覆盖窄，以及标准过于粗糙导致高水平模型得分饱和（监督上限效应）三大瓶颈。

**2. 核心方法与数据构建（Coarse-to-Fine & RubricHub）：** 提出“从粗到细”三阶段自动生成框架：基于参考回答与元原则生成候选标准，聚合多异构前沿模型以消除单源偏见，再对比高分回答进行难度演化、提炼细粒度区分项；据此构建约 110K 跨领域数据集 RubricHub，并配合拒绝采样微调（RuFT）与强化学习（RuRL）两阶段后训练流程。 | **1. 后训练实验（RuFT + RuRL / DAPO）：**

- **策略 Base 模型：** Qwen3-4B-Base、Qwen3-14B-Base
- **数据与奖励配置：** 多异构前沿模型（如 GPT-5.1、Gemini 3 Pro Preview）生成标准；RuFT 从 GPT-5.1 采样的 6 条候选中按评分阈值筛选 30K 条用于 SFT；RuRL 在全量约 110K RubricHub 数据上分五大领域独立使用 DAPO 训练；采用规则评分器（可验证项）与 LLM 评分器（语义项，主实验为 gpt-oss-120B，另测 Qwen2.5-7B-Instruct、Qwen3-30B-A3B、Qwen3-235B-A22B）进行纯正向二元加权评分
- **评测基准：** 医疗（HealthBench、LLMEval-Med）、指令遵循（IFEval、IFBench）、写作（WritingBench、Create Writing-V3）、科学（GPQA-Diamond、ResearchQA）、对话（Arena-Hard-V2 及内部对话评测）
  **2. 评分器人机一致性验证：**
- **评估设置：** 在 940 条标准上评估 7B–235B 不同规模 LLM 评分器与人类评分的一致性 |
  | iRULER: Intelligible Rubric-Based User-Defined LLM Evaluation for Revision | [https://arxiv.org/abs/2602.12779](https://arxiv.org/abs/2602.12779) | **1. 问题与分析：** 指出大模型文本反馈常存在泛化、推理不透明及缺乏可操作性的问题；现有评分标准方法多依赖静态预设标准，忽略了非专家自定义标准时的质量缺陷及评估过程中的标准漂移。据此总结出“具体、脚手架化、可解释、可操作、可质检、可迭代”六项反馈设计准则。

**2. 核心方法（iRULER）：** 提出递归式双层评分标准评估与精炼框架，将“标准质检”与“内容修改”统一为两阶段条件生成：在元层，引入元评分标准（Rubric-of-Rubrics）从标准对齐度、等级区分度、描述性语言三维度对用户草拟的评分标准进行质检与优化；在应用层，使用优化后的多等级加权标准对文本逐项打分并加权聚合。两层均通过统一模板生成 **Why / Why Not** 归因解释及 **How To** 反事实修改示例（文本采用最小改动原则，标准采用整体结构修订），在应用与修订间形成迭代闭环。 | **1. 评分器技术验证与专家对齐（无模型训练/GRPO 实验）：**

- **核心模型：** OpenAI GPT-4.1（temperature=0，单篇重复运行 5 次检验内部稳定性与专家一致性）
- **评测数据与指标：** ICNALE Edited Essays（640 篇 ESL 议论文，采用 ESL Composition Profile 的内容、结构、词汇、语言使用四维度）；另从实验产出抽样 96 篇由 2 位专业写作导师盲评，以 Krippendorff's $\alpha$ 与 QWK 验证评分机制与人类专家的对齐度
  **2. 交互式对照评测（简述）：**
- **实验设置：** 基于 GPT-4.1 开展写作修改（ICNALE 议论文）、评分标准构建（社交媒体广告文案与公开演讲，采用元评分标准）及端到端闭环评测 |
  | Can LLMs Write Reliable Rubrics? A Meta-Evaluation for Experiment Reproduction | [https://arxiv.org/abs/2607.12835](https://arxiv.org/abs/2607.12835) | **1. 问题与分析：** 针对论文实验复现评测中直接对比易产生幻觉、人工编写评分标准成本高难以扩展的问题，首次系统开展大模型生成复现评分标准的元评估；并指出模型生成的标准普遍存在过细偏冗长、以代码实现为中心、高分偏置及对论文领域优先级自适应不足等局限。

**2. 核心方法：** 将评分标准重构为“原子准则 + 重要度分值”的清单式格式，设计四级递进增强生成配置（直接提示、上下文示例、智能体脚手架、强模型单篇提炼的流程技能蒸馏），并从内在（词法与语义匹配）和外在（诱导代码库评分相关性）双维度进行元评估。 | **1. 评分标准元评估实验（无 GRPO 训练实验）：**

- **评测基准：** PaperBench（20 篇机器学习论文，涵盖语言模型对齐、视觉与多模态、强化学习、概率与数学机器学习四大类）
- **生成与蒸馏模型：** Claude-Sonnet、GPT-5.4 担任标准生成器（智能体脚手架采用 Claude Code）；Claude-Opus 用于流程技能蒸馏
- **被评代码库与评判配置：** 5 套候选复现仓库由 PaperCoder（DeepSeek-V3、Qwen3-Coder-480B）与 HiRAS（Claude-Sonnet、DeepSeek-V3、Qwen3-Coder-480B）生成；ChatGPT-4o-mini 担任裁判（每条标准检索 Top-10 文件进行二元评判）；Qwen3-Embedding-8B 用于内在语义匹配（$\tau=0.7$）
- **评测维度：** 外在对齐（仓库级得分的 Spearman/Pearson 相关性）与内在对齐（ROUGE-1/L 及语义匹配精确率/召回率/F1） |
  | | | | |

## 老师Feedback

1. 实证研究：拓展加入大小模型之间、不同模型家族之间、同模型家族不同版本的分析
2. 现在的力气着重放在实证研究上

## 我的感想

1. 可以去探究在开源模型上进行训练的方法，是不是真正的有效
2. 可以follow一些bias工作的实证研究方法
3. 可以去探究rubric生成在不同领域和专家的一致性，比如“在对话与指令任务中对齐度高，但在生物医学摘要等专业任务中显著下降”
