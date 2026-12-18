# 论文迭代与跨家族审稿修改记录（Revision Log）

> 本文档按轮次（Round）完整记录论文草稿在多家族无上下文审稿（DeepSeek / ChatGPT / Gemini）与自审中发现的问题、对应的验证实验与修订动作，并与 git commit 一一对应。

---

## Round 0（2026-12-17）：Method 初稿落盘与首轮 3 家族无上下文审稿

### 本轮产出
- 新增 [sections/sec_method_zh.tex](sections/sec_method_zh.tex)（Offline `StableCover` + `StableCover-Soft` + Online `Online-StableCover-UCB` 方法与实验），接入 [main_zh.tex](main_zh.tex) 并编译 [main_zh.pdf](main_zh.pdf)。
- 委派 3 个无上下文跨家族审稿人独立审阅 `sec_empirical_zh.tex` 与 `sec_method_zh.tex`：
  - **Gemini**：2.5 / 5（Confidence 4/5）
  - **ChatGPT (`cxsb`)**：2.0 / 5（Confidence 4/5）
  - **DeepSeek (`ccds`)**：2.0–2.5 / 5（Confidence 4/5）

### 汇总发现的问题清单（按优先级分级）

| ID | 优先级 | 提出审稿人 | 问题描述 | 状态 |
| :--- | :---: | :--- | :--- | :---: |
| **R0-1** | **P0** | 三家共识 | 表 7 中 `ConRub-Med == KnownFam-Strong`、表 8 中 `MajVote == KnownFam-TopActive` 下游分数完全相同（脚本误用模型级分数平均而非真正交集/多数票 rubric 评分） | 待修复（Round 1） |
| **R0-2** | **P0** | 三家共识 | 式 (4) `Online-StableCover-UCB` 边际公式依赖顺序、非良定义集合次模函数，且“次线性遗憾”无证明、缺少超参 $(c_\mu, c_\rho, \alpha, K_{\max})$ 说明 | 待修复（Round 1） |
| **R0-3** | **P0** | 三家共识 | 正文数字与表格矛盾（Split 0 Bootstrap 差值 `+8.84~+10.91 pp` vs 表 7 十次均值差 `+7.6/+10.5 pp`）；2,000 次 Bootstrap 误写 `p < 0.0001`；正文“全面压制/全线胜出”过度包装（忽略 `$a^*$Pro` 0.391 < Mistral 0.461 等权衡） | 待修复（Round 1） |
| **R0-4** | **P0** | DeepSeek | 实证表 4 存在 **Peer 集合大小混杂**（同模型平均 2 份 vs 跨家族平均 6–9 份），需固定等量 peer（如 2 peers）重算验证背离是否依然成立 | 待验证（Round 1） |
| **R0-5** | **P0** | DeepSeek | 方法因果归因消融缺失：需补 **`μ 过滤（去弱模型）+ P1 SetCover`** 与 Pool B 完整对照，验证增益究竟来自“可复现核 $\times$ 跨源并集”还是仅仅“剔除 GLM + SetCover” | 待验证（Round 1） |
| **R0-6** | **P0** | Gemini / DeepSeek | §2.1 可复现性公理漏报 `style_format`（37.0%）与 `generic_redundant`（33.3%）；式 (3) `StableCover-Soft` 外层对未去重多重集 $\mathcal{U}_q$ 求和违背抗不均衡性且对 $(s_0, s_1)$ 不对称 | 待修复（Round 1） |
| **R0-7** | **P1** | 三家共识 | 口径与符号清理：统一 `551/488/471/469/401/408/368` 样本流转说明；消除内部代号（`Oracle-d2a`, `d5_pref`, `Clean a*`）；消除 $\rho$ 三重重载；修正表 2 CI 重叠、表 4 非严格单调、§1.5 “2×–4×” 实为 2× 等细节 | 待修复（Round 1） |
| **R0-8** | **P1** | 三家共识 | 单裁判 `gpt-oss-120b` 耦合（需补人工双标 $\kappa$ 与第二跨家族裁判复验）、缺少同预算 SOTA 基线（MRRG / Rubricon）及 14 模型 / 6 家族池扩充 | 待空闲 GPU / `ext14`（Round 2） |


---

## Round 1（2026-12-17）：P0 核查实验、Bug 根除与数学/统计严谨化修订

### 本轮补跑的 P0 核查实验（`metamind: round1_p0_checks.py`）
1. **R0-4（实证表 4 等量 Peer 控制，$k=1$ 单评判器，$n_q=360$）**：
   - 严格控制每条件仅随机抽 $k=1$ 个评判器（5 次重复平均）：跨家族相对同模型的专家相关性 $\rho_S$ 仍提升 **+32%**（`0.114 → 0.150`）；自我膨胀（`+0.286 → +0.149 → +0.010 → -0.032`）与 $a^*$ 识别胜率（`0.358 → 0.411 → 0.432`）对评判器数量完全不变。证伪了“纯均值降噪伪影”质疑，同时诚实披露全 peer 平均确实放大了 $\rho_S$ 的绝对增幅。
2. **R0-5（因果归因消融：`μ-Filter + P1` vs `P4: StableCover`，对齐 800 次校准调用）**：
   - 在 $B=3$ 下，即便先用复现度 $\mu$ 彻底剔除 `GLM4.7-Flash` 再运行 `P1`，其仍 10/10 选入条数多且较噪的 `Gemma4-E2B`（Noise `18.60%`、Hall `1.10%`、Pref `0.571`、RhoNT `0.242`）；而 `P4` 将可复现核嵌入覆盖目标后 9/10 自动选出 `Gemma4-31B`，将 Noise 压低 **-3.67 pp**（`14.93%`）、Hall 降至 `0.83%`，并全面提升 Pref（`0.605`）、RhoNT（`0.259`）与 $a^*$NT（`0.406`）。
3. **R0-1（修正表 7/8 中交集与多数票基线的真实下游 `PrefAcc`）**：
   - 按真正交集/多数票保留的语义簇重算 Chat/IF 偏好准确率：3/3 交集（`103/103` 空标准）`Pref = 0.500`；$\ge 2/3$ 多数票（`61/103` 空标准）`Pref = 0.515`；真正去重并集 `KnownFam-TopActive` `0.578` vs `P4` **`0.597`**。

### 本轮文稿修订清单（`sec_empirical_zh.tex` & `sec_method_zh.tex`）
- **R0-1 ✅ 已修复**：表 7/8 中跨源交集与多数票的 `Pref` 改为真正去重条款重算值，未在矩阵重评的 `Rho / a*` 如实标为 `--`；拆分表 8 中误合并的 `Top-B-ActiveSize / KnownFam-TopActive` 与 `P1 / P1-U2` 行。
- **R0-2 ✅ 已修复**：撤回式 (4) 关于“严格单调次模”与“次线性遗憾”的错误/无证宣称，诚实定位为“启发式在线贪心 UCB 策略”，补全全部超参（$c_\mu=0.20, c_\rho=0.10, \alpha=2.5, n_0=3, K_{\max}=8$）与探测轮记账说明。
- **R0-3 ✅ 已修复**：正文相对 `SameMod` 的增益统一对齐表 7 十次均值（`+7.6 / +10.5 pp` All4，`+9.8 / +10.1 pp` Pro3）；2,000 次 Bootstrap 改为合法分辨率 `p < 0.001`；删除“全面压制/全线胜出”等过度措辞，正面讨论 $B=2$ 召回权衡、$a^*$Pro 低于单模型 `Mistral-24B`（0.461 vs 0.391）以及距人类专家（Pref 0.770）的残余鸿沟。
- **R0-4 ✅ 已修复**：在 `sec_empirical_zh.tex` §1.4 补充等量 $k=1$ 单评判器控制结果，并明确区分图 2（家族块平衡）与表 4（未加权归零差值）的口径。
- **R0-5 ✅ 已修复**：在表 8 与 §3.2 补入 `μ-Filter + P1` 因果归因消融结果。
- **R0-6 ✅ 已修复**：§2.1 完整报告全部 5 类条款的重测复现率（含 `style_format 37.0%` 与 `generic_redundant 33.3%`）并讨论其边界；式 (3) `StableCover-Soft` 对 $(s_0, s_1)$ 对称化并明确参考集 $\mathcal{V}_q$ 经去重/模型逆密度平衡；去掉“零超参”过度表述。
- **R0-7 ✅ 已修复**：补充全文样本量口径流转说明（551/488/471/469/401/360）；消除 $\rho$ 三重重载（$\rho_S$ 表 Spearman、$q_m^{(s)}(c)$ 表连续自复现度、$o_{m\to a}$ 表条件重叠率）；清除内部代号（`Oracle-d2a` $\to$ `Oracle-Cal`、`d5_pref` $\to$ `RubricBench 偏好评测集`）；修正表 2 CI 边界重叠、表 4 非严格单调、§1.5 “2×” 预算节约与“三角色解耦”措辞。
- **R0-8 ⏳ 待 Round 2（需空闲 GPU / `ext14` 完成）**：14 模型 / 6 家族池复现、MRRG / Rubricon 同预算直接对比、人工双标 $\kappa$ 与第二跨家族独立裁判复验。


---

## Round 2 预备（2026-12-17）：零等待 CPU 补强、150 条人工盲评包与 GPU 脚本就绪

### 本轮完成项（`metamind: r2_cpu_tasks.py`, `run_r2_14models.py`, `run_r2_mrrg_baseline.py`）
1. **Task 2.4a（实证图 3 多起点随机顺序稳健性复验）**：
   - 双起始锚点（`Qwen3.5-27B` & `Gemma4-31B`，$n_q=484$）× 随机跨家族排列及族内随机抽样（10 次平均）：即便包含弱模型 GLM，$N=3$ 时随机顺序跨家族仍领先同模型重采样 **+5.23 pp / +7.35 pp**（$N=4$ 达 **+7.09 pp / +9.52 pp**；剔除 GLM 后 $N=3$ 达 **+7.66 / +9.94 pp**），已写入 `sec_empirical_zh.tex` §1.5。
2. **Task 2.4b（稳定废话模板模型对抗测试 + 最小跨源互证护栏）**：
   - 注入每题稳定输出 $k_{\mathrm{adv}} \in \{3,5,10,15\}$ 条独有废话模板的合成模型时，朴素 `P4` 会被误导；加入极轻护栏（要求可复现核跨模型互证率 $\ge 10\%$，真实模型最低 23.0%，合成废话模型 0%）后 100% 免疫且对真实模型零影响，已写入 `sec_method_zh.tex` §3.4。
3. **Task 2.3b（150 条双盲人工抽检包导出）**：
   - 已导出至 `metamind:/sdb/wangyucheng/matrix_rubric/empirical_v1/outputs/round2_prep/`：
     - `human_audit_100_expert_match_BLIND.csv`（100 条 4 域分层专家匹配盲评）+ 密封真值 `KEY.json`
     - `human_audit_50_astar_pairs_BLIND.csv`（50 对专业三域 $a^*$ vs $y_j$ 盲评）+ 密封真值 `KEY.json`
4. **Task 2.1 & 2.2 脚本就绪**：
   - 已在 `metamind` 写好 `run_r2_14models.py`（14 模型 / 6 家族全量 `bge-m3` 聚类 + Offline 主表）与 `run_r2_mrrg_baseline.py`（`mistral24b` & `qwen38-27b` 3 角色 MRRG 基线），待 `ext14` 释放空闲 GPU 后即可一键执行。


---

## Round 2: GPU 实验全部完成与论文集成（2026-12-18）

1. **Task 2.1（14 模型 / 6 家族全量压力测试，`eval_r2_14models_full.py`）**：
   - 在有效交集 $n_q=448$ 上完成 14 模型全指标评测（新增 `mistral7b-v02`, `mistral-nemo-12b`, `llama31-8b` [Noise 36.25%], `mimo-7b-sft` [Hall 3.90%, Repro 7.9%]）。
   - 主预算 $B=3$：`P1(80×1)` 9/10 折被高噪/高幻觉模型劫持（Noise 20.37%, Hall 1.85%, Pref 0.559, RhoNT 0.212）；`P4: StableCover(40×2)` 8/10 折零监督选出 `[gemma4-31b, mistral24b, qwen36-27b]`，四项质量与下游指标全部第一（Hall **0.62%**, Pref **0.615**, RhoNT **0.295**, $a^*$NT **0.433**）；14 模型 `Online-StableCover-UCB` 取得 Pref **0.625**, Hall 0.87%。
2. **Task 2.2（同预算 $B=3$ SOTA 对照：MRRG & Rubricon，`run_r2_mrrg_rubricon_gen.py` + `run_r2_eval_mrrg_rubricon.py`）**：
   - 修复了 `last_json` 遇到裸 JSON 列表 `[{...}]` 时误抓单条字典的解析 bug，完成 `qwen36-27b` & `mistral24b` MRRG（3 角色）与 Rubricon（200 题迭代精炼，解析率 99–100%）。
   - `MRRG-Mistral24B` 虽凭 29.8 条冗长条款拉高原始召回（All4 0.663），但下游 Pref 暴跌至 **0.515**（低于单次调用 0.560，落后 P4 0.602 达 **8.7 pp**）。
   - `Rubricon` 无法突破单家族视角盲区（All4 0.363–0.402，落后 P4 0.532 达 **13.0–16.9 pp**）。
   - **正交叠加**：同预算 `P4 + MRRG Roles`（3 次/题）以 24.8 条将 All4 推高至 **0.626**（W-Pro3 **0.583**），同时保住 Pref 0.558。
3. **Task 2.3a（独立跨家族第二裁判 `Qwen3-32B-FP8`，`run_r2_second_judge.py`）**：
   - 重评全部 `d5_pref`（2,606 次调用，99.96% 解析）与 120 题分层 `d4_subset`（4,765 次调用，99.66% 解析）。
   - 核心排序完全复现：`P4`（Pref **0.534** / RhoNT 0.346 / $a^*$NT **0.572**）全面优于 `μ-Filter+P1`（0.514 / 0.302 / 0.572）、`P1-10m`（0.486 / 0.332 / 0.549）与 `P1-14m`（Pref 0.481）。
4. **论文更新与编译**：
   - 将表 `tab:r2_14models` 与 `tab:r2_sota`（含独立第二裁判结果）及分析写入 `paper/sections/sec_method_zh.tex` §3.5，更新局限性段落，重新编译 `paper/main_zh.pdf`（13 页，0 错误）。


---

## Round 2 三家族无上下文复审汇总（2026-12-18）

- **原始审稿报告**：
  - DeepSeek (`ccds`): `scratch/review_r2_deepseek.md` — **Overall 2.0/5** (Soundness 2, Excitement 3, Conf 4)
  - ChatGPT (`cxsb`): `scratch/review_r2_chatgpt.md` — **Overall 2.0/5** (Soundness 2, Excitement 3, Conf 4)
  - Gemini (`research` 子代理): **Overall 2.5/5** (Soundness 2.5, Excitement 3.5, Conf 4)

### 三家族共识 P0 问题（Round 3 必改项）
- **R2-1（人工审计闭环）**：150 条双盲人工审计包（`human_audit_100_expert_match_BLIND.csv` + `human_audit_50_astar_pairs_BLIND.csv`）需团队完成标注并回填 Cohen's $\kappa$；在人工校验完成前，所有结论须严格限定为代理裁判协议下的实证观察，不可过推为“坐实目标错位/因果根源”。
- **R2-2（缺失论文骨架与引用）**：补齐摘要、引言、相关工作、结论与完整 `\cite{}` 参考文献（RubricBench, HealthBench, PRBench, ResearchRubrics, ConRub-Med, MRRG, Rubricon, bge-m3 等）。
- **R2-3（固定回答池“无重叠”口径冲突 — ChatGPT 独抓）**：`FIXED_TARGETS_NONTOP` 含 `Gemma4-E2B` 与 `GLM4.7-Flash`，而 `P1` / `μ-Filter+P1` 会选中它们，因此不能宣称“与所有强基线完全无重叠”；须改述为“固定共同非头部回答池”或另行在严格无重叠池上复报。
- **R2-4（同行数量混杂显性化 — Gemini 独抓）**：将 Round 1 已算好的 $k=1$ 单同行对照 $\rho_S$（`0.114 → 0.150`）直接并入表 4（`tab:matrix_validity`）单独一列，并修正表 4“严格单调”与“不足三分之一（3/8=37.5%）”两处笔误。
- **R2-5（方法表加粗错误、幽灵基线与统计不确定性）**：
  - 修正表 `tab:r2_sota(C)` 误加粗 `0.534`（低于 `KnownFam` `0.543`），改称 `Qwen3-32B-FP8` 为“独立于主裁判家族的第二裁判”（而非“完全独立于生成器池”）。
  - 在 `tab:r2_sota(A)` 补出 $n=356$ 上纯 `P4` 基线行，并正面讨论 `tab:r2_sota(B)` 中 `Rubricon-Qwen36`（`Pref 0.717` vs `P4 0.641`, $n=46$）的权衡。
  - 删除或补齐 `sec_method_zh.tex` 中的幽灵基线（`Pool B`, `P2a/P2b`, `P3`）。
  - 补充“样本量漏斗总表”以及全部方法表的题目级配对 Bootstrap 95% CI / $p$ 值。


---

## Round 2 精准硬伤修复（2026-12-18）

聚焦三家族复审抓出的实质技术/口径硬伤（刻意忽略缺引言/相关工作/BibTeX 等成文期要求与范围蔓延）：
1. **固定回答池口径**：将“与所有强基线完全无重叠”修正为“固定共同非头部 6 模型回答池（消除候选池漂移）”，明确标注 `P1`/`μ-Filter+P1` 选中模型位于该池内。
2. **表 4（`tab:matrix_validity`）与实证笔误**：直接并入 $k=1$ 等同行数对照 $\rho_S$ 列（`0.114 → 0.150, +32%`），修正“全部三项严格单调”（注明 $\rho_S$ 在跨尺度处 `0.221 → 0.197`）与“不足三分之一”→“不足四成（3/8）”，收敛专业三域目标错位表述。
3. **表 `tab:r2_sota` 与幽灵基线**：修正（C）面板误加粗 `0.534`（改加粗 `KnownFam` `0.543`/`0.351`），将 `Qwen3-32B-FP8` 准确限定为“独立于主裁判家族的第二裁判”；在（A）面板补齐 $n=356$ 纯 `P4` 行，在（B）面板正面讨论 `Rubricon-Qwen36`（`Pref 0.717` vs `P4 0.641`）的长度–精度权衡；删除未展示结果的幽灵基线（`Pool B / P2a / P2b / P3`）并统一交代样本量口径与 40/80 题前缀划分。
4. **配对 Bootstrap 95% CI**：补入 14 模型池 $B=3$ 核心 `RhoNT` 增益的配对 Bootstrap 检验（`P4 vs P1-14m: +0.097 [+0.036,+0.162], p=0.002`；`vs P1-10m: +0.101, p<0.001`；`vs μ-Filter+P1: +0.078, p=0.002`；`vs KnownFam: +0.044, p=0.022`）。


---

## 方法与实验章节可读性重构（2026-12-18）

基于无上下文独立读者/编辑子代理的可读性审计，按顶会演绎式叙事重构了 `sec_method_zh.tex`（并微调 `sec_empirical_zh.tex` 衔接）：
1. **彻底清零内部代号与实验室简称**：`P4 → \textsc{StableCover}`、`P1 → \textsc{SetCover}`、`P1-U2 → \textsc{SetCover-Union}`、`μ-Filter+P1 → \textsc{RepFilter+SetCover}`、`Pool A → 10 模型核心子池`、`[q36,g31,m24] → 完整可读模型名`、`RhoNT/$a^*$NT → Rank $\rho_S$/$a^*$ Win\%`、`All4/W-Pro3 → Rec-All/WRec-Pro`、`Clean $a^*$ → 专家锚定回答 $a^*$`。
2. **消除探索编年史与表格冲突**：
   - 将 **14 模型 / 6 家族主池**提拔为实验第一张主表（§3.2 `tab:main_14models`），无缝承接第 1 节，彻底消除 `14→10→11→14` 的池子跳跃；
   - 合并原两张口径冲突的 10 模型表为单一规范的同预算消融表（§3.3 `tab:ablation_10models`）；
   - 将单模型多调用范式（MRRG/Rubricon，§3.4 `tab:sota_single_model`）与独立第二裁判（§3.6 `tab:second_judge`）拆分为职责单一的独立章节与表格；
   - 显式建立实证→方法的双层桥接，并清理 `Limitations` 中的内部进度 TODO。


---

## 原版 MRRG（arXiv:2607.01830）忠实复现与集成（2026-12-18）

- 逐字提取本地 `2607.01830/acl_latex.tex`（L1569–1873）全部 5 个角色模板（`User`, `Domain Expert`, `Educator`, `Linguist`, `AI Researcher`）与 `Rubric Consolidation` 合并模板，完整复现 7 次调用/题（1 样例回答 + 5 角色 + 1 合并 $\le 20$ 条）与 Eq.(1) 1–3 分加权打分。
- 在 300 题分层集（含全部 150 对 `Chat/IF` 偏好题 + 专业三域各 50 题，共同有效交集 $n=291$ / Pref $n=146$）上完成 `Mistral-24B` 与 `Qwen3.6-27B` 双骨干复现（合并解析率均 300/300，`gpt-oss-120b` 评测解析率 100%）。
- 结果（写入 `sec_method_zh.tex` 表 `tab:sota_single_model` 面板 A）：
  - `MRRG (Mistral-24B, 7 calls)`：`Rec-All 0.486, Rec-Pro 0.326, Pref(W) 0.545`
  - `MRRG (Qwen3.6-27B, 7 calls)`：`Rec-All 0.561, Rec-Pro 0.371, Pref(W) 0.558`
  - **`\textsc{StableCover}` ($B=3$, 3 calls)**：`Rec-All 0.631`（+7.0 至 +14.5 pp, $p<0.001$）、`Rec-Pro 0.486`（+11.5 至 +16.0 pp, $p<0.001$）、`Pref 0.606`（+4.8 至 +6.2 pp）；`$B=5$`（5 calls）进一步升至 `Rec-All 0.696, Rec-Pro 0.537, Pref 0.606`。
- 明确了与 `ConRub-Med`（依赖参考答案）及 `Rubricon`（正交的高测试时算力回答驱动精炼层）的准确学术定位。


---

## 基线与上界估计全面审计与补全（2026-12-18）

一次性修复 7 处基线与上界估计漏洞（`eval_r3_baseline_oracle_audit.py`，纯 CPU 验证）：
1. **14 模型主表补齐监督上界与全池理论天花板**：加入 `Oracle-Cal (Max-Recall, 80q)`（Rec-All 0.555, 但 Noise 22.03%, Rank $\rho_S$ 0.265）与 364 组穷举单项理论天花板 `Pool Ceiling`（Rec-All 0.562, Hall 0.46%, Pref 0.711, Rank $\rho_S$ 0.306, $a^*$ Win% 0.445），证实 `\textsc{StableCover}` 在 Rank $\rho_S$ 与 $a^*$ Win% 上分别达到全池天花板的 **96.4%** 与 **97.3%**。
2. **消除 `OracleFam-TopActive` 平局运气偏差**：补充对三个 27B Qwen 平局项取均值的 `Tie-Avg`（Pref 0.606, Rank $\rho_S$ 0.279, $a^*$ Win% 0.426），`\textsc{StableCover}` 仍在五项指标上占优。
3. **补回经典外部无标签集合选择基线**：`Pure-Geometry DPP`（9/10 被离群弱模型劫持，Hall 3.25%, Rec-All 0.465）与 `Cross-Model Corroboration`（10/10 被 5-Qwen 劫持，WRec-Pro 0.376, Rank $\rho_S$ 0.192）。
4. **补齐强在线基线（`ETC-40` 与 `Online-SetCover-UCB`）**：诚实揭示静态封闭池上 `ETC-40` 即可胜任（Rec 0.520, Hall 0.65%, Pref 0.623），而动态开放池（$t=150$ 接入 `Mistral-24B`）中 `ETC-40` 选中率 0.0%、`Online-SetCover-UCB` 幻觉升至 1.10% / Pref 跌至 0.591，唯有 `\textsc{Online-StableCover-UCB}` 兼顾新模型自适应与最低幻觉（0.72%）/ 最高 Pref（0.616）；并澄清表 10“离线参考”为全量离线 `\textsc{StableCover}` 稳态表现而非监督 Oracle。
5. **表 9 MRRG 条款去重口径对齐**：标明 `\textsc{StableCover}` ($B=3$) 经 `bge-m3` 去重后为 **20.1 个唯一语义簇**（与 MRRG-Mistral 的 18.8 条对齐），且去重单份 rubric `Pref = 0.597`。


---

## ACL 主会文风重写与方法总览流程图（2026-12-18）

1. **矢量方法总览图**：绘制并视觉核验双栏矢量 PDF 流程图 `paper/figures/fig_method_overview.pdf`（三阶段离线流水线 + 4.0× 重测复现率柱状图 + 底部在线冷启动与动态池支线），嵌入第 2 节 `fig:method_overview`。
2. **ACL 主会文风定稿**：采纳无上下文 ACL 写作子代理的 RQ1–RQ4 演绎式重写稿，并补回 3 处防挑刺精确说明（表 8 $B=4$ 两行同值、表 10“离线参考”非监督 Oracle、第二裁判与 Qwen 生成器同族），替换 `paper/sections/sec_method_zh.tex` 并重新编译 `paper/main_zh.pdf`（14 页，0 错误）。
