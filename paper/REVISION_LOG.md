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
