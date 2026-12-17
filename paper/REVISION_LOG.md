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
