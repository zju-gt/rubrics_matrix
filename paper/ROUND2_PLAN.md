# Round 2 实验与修订执行计划（目标：冲刺 ARR 3.5–4.0+）

> **前置背景**：Round 1（commit `d88114d`）已清零首轮三家族审稿（Gemini / ChatGPT / DeepSeek）提出的全部 P0 代码 Bug、数学表述与统计口径问题（R0-1 至 R0-7）。本计划聚焦剩余的 **R0-8（需 GPU / `ext14` 完成）** 及若干高价值 P1 补强项，目标是彻底关闭审稿人关于“模型池偏小、缺 SOTA 基线、单裁判耦合”的最后三道防线。

---

## 服务器现状（2026-12-17 18:52 实测）

- `metamind` 全部 6 张 A100 正在运行本组 `worker_expand14_gptoss.py`（扩充 4 个新模型：`llama31-8b`、`mimo-7b-sft`、`mistral-nemo-12b`、`mistral7b-v02`）。
- 新模型进度：`d1_rubrics`（551/551 × 2 采样）、`d2a_matches_ext14`（4 域 ~99%）、`d5_pref_ext14`（2,364 行）**已基本完成**，当前正在收尾 `d4_matrix_ext14`。
- 本地可用大权重（`/sde/llm_weights/`）：`gpt-oss-120b`、`Qwen3-Next-80B-A3B-Instruct`、`Qwen3-32B-FP8`、`Qwen3.5-27B`、`bge-m3`。

---

## 任务清单与执行顺序

### Task 2.1：14 模型 / 6 家族大池全量复现（Offline + Online）
- **回应审稿点**：10 模型池实质只有 3 个强稠密家族（$B=3$ 偏简单），Mistral 仅 1 个模型。
- **新模型池（14 模型，6 家族）**：
  - Qwen (5): `qwen35-4b/9b/27b`, `qwen36-27b`, `qwen38-27b`（+ 可选 `qwen35-27b-think` 构成 15 模型池）
  - Gemma-4 (3): `gemma4-e2b/e4b/31b`
  - **Mistral (3)**：`mistral7b-v02`, `mistral-nemo-12b`, `mistral24b`（新增 3 模型规模轴！）
  - **Llama (1)**：`llama31-8b`；**MiMo (1)**：`mimo-7b-sft`；**GLM (1)**：`glm47-flash`
- **执行步骤**：
  1. 等任意 1 张卡空闲后，用 `bge-m3` 对 14 模型全量 `d1_rubrics` 重跑聚类（$\tau \in \{0.75, 0.80, 0.85\}$，约 20 秒）；
  2. 一键运行 **Offline 14 模型主表**（$B \in \{2, 3, 4, 5\}$，对齐校准调用量，含 `Top-B-ActiveSize`、`KnownFam-TopActive`、`P1`、`P1-U2`、`μ-Filter+P1`、`P4`、`P4-Soft`（原始原子条款无硬聚类版）、`Oracle-Cal`）；
  3. 运行 **Online-StableCover-UCB 14 模型三场景流式验证**（平稳冷启动、跨域流、动态池热插拔）。

### Task 2.2：同预算前沿 SOTA 基线直接对照（MRRG & Rubricon）
- **回应审稿点**：必须正面对比“单模型多角色（MRRG）”与“单模型迭代精炼（Rubricon）”，证明跨模型选源的不可替代性（以及与精炼的正交性）。
- **MRRG 对照（`2607.01830`）**：
  - 在最强单模型（`mistral24b` 与 `qwen38-27b`）上各跑 **$B=3$ 互补角色**（领域专家、批判性审稿人、实用用户），覆盖全部 488 题；
  - 用相同的 `gpt-oss-120b` 匹配器与 RubricBench 偏好打分器评测 All4 / W-Pro3 / Hall% / PrefAcc。
  - *预估耗时*：1 张 A100，约 25 分钟。
- **Rubricon 风格精炼对照（`2610.38220`）**：
  - 在分层 200 题（每域 50 题）上，控制每题总生成调用 $=3$ 次：对比 ① `Single + Refine`（单模型初稿 $\to$ 补缺 $\to$ 精炼剪枝）、② `P4: StableCover`（3 家族并集）、③ **`P4 + Refine`**（验证跨源选源与精炼互补）。
  - *预估耗时*：1 张 A100，约 35 分钟。

### Task 2.3：缓解单裁判耦合（第二跨家族裁判 + 小规模人工双标）
- **回应审稿点**：`gpt-oss-120b` 同时承担 R / J / 匹配 / 四分类，需验证结论不依赖单一裁判。
- **第二独立跨家族裁判复验**：
  - 选用池外/异族大模型（如 `Qwen3-Next-80B-A3B-Instruct` 或外部 API）在分层 160 题（每域 40 题）上复测：
    1. 实证表 4 核心对比（`SameModel` vs `CrossFamily`，固定 $k=1$ peer）；
    2. 方法表 8 核心排序（`P4` vs `P1` vs `KnownFam-TopActive` 的 `Pref` 与 `RhoNT`）。
  - *预估耗时*：1 张 A100，约 30 分钟。
- **人工盲评抽检包（~30 分钟人工标注）**：
  - 导出分层 **150 条盲评样本**（100 条专家匹配判定 + 50 对 `$a^*$ vs $y_j$` 偏好判定），由团队双盲标注并报告 Human–LLM Cohen's $\kappa$。

### Task 2.4：P1 细节补强（纯 CPU，可随时跑）
1. **实证图 3（饱和曲线）多起点全排列重算**：对全部 10 个起始锚点与随机跨家族顺序取均值 $\pm$ SD，彻底消除“固定 Qwen 起点 + 优先加 Mistral”的混杂。
2. **对抗性“稳定废话模板模型”测试**：在 14 模型池中注入一个每题稳定输出 15 条通用格式条款的合成模型，定量测试 `P4` 的失效边界与极简长度/特异性惩罚的修复效果。
3. **补全论文参考文献 `.bib` 与附录**（Prompt 模板、模型精确 Checkpoint、解码参数、全部超参表）。

---

## 验收与复审门（Round 2 出口标准）

完成 Task 2.1–2.4 并更新 [sec_empirical_zh.tex](sections/sec_empirical_zh.tex) 与 [sec_method_zh.tex](sections/sec_method_zh.tex) 后：
- 严格通过 `/home/hexay/.bashrc.d/fast-claudecode.bash`（`ccds`）与 `/home/hexay/.bashrc.d/fast-codex.bash`（`cxsb`）+ 独立 Gemini Agent 发起 **Round 2 跨家族无上下文复审**；
- 目标：**三家跨家族审稿评分全部 $\ge 3.5 / 5$**，无新增 P0 级漏洞。
