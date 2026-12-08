# Assembled Rubrics：实证研究表格（Table 1–4 + Figure 1）

> 单元格留空处待填实验结果；模型名、领域名为示例，按最终设置替换。Figure 1 当前为合成数据示意图，仅用于确定版式。

---

## Table 1: Quality of generated rubrics across model settings and domains

**Caption.** Rows vary one factor at a time: model scale (same family and version), model version (same family and scale), post-training (same base model), and model family. Recall: fraction of expert atomic criteria covered by the generated rubric; Hall.: fraction of generated criteria judged hallucinated or incorrect; Pref. Acc: accuracy of the rubric-based judge in selecting the preferred response on annotated preference pairs. † denotes an anchor model that appears in multiple groups. The expert-rubric row gives the reference level.

| Group | Rubric generator | Chat/IF Rec.↑ | Chat/IF Hall.↓ | Chat/IF Pref.↑ | Medical Rec.↑ | Medical Hall.↓ | Medical Pref.↑ | Finance/Law Rec.↑ | Finance/Law Hall.↓ | Finance/Law Pref.↑ | Research Rec.↑ | Research Hall.↓ | Research Pref.↑ | Avg. Rec.↑ | Avg. Hall.↓ | Avg. Pref.↑ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Scale (same family & version) | Qwen3-8B | | | | | | | | | | | | | | | |
| | Qwen3-14B | | | | | | | | | | | | | | | |
| | Qwen3-32B† | | | | | | | | | | | | | | | |
| Version (same family & scale) | Qwen2.5-32B | | | | | | | | | | | | | | | |
| | Qwen3-32B† | | | | | | | | | | | | | | | |
| Post-training (same base) | Qwen3-8B (Instruct) | | | | | | | | | | | | | | | |
| | Qwen3-8B (Thinking) | | | | | | | | | | | | | | | |
| | Trained rubric generator | | | | | | | | | | | | | | | |
| Family (scale-matched) | Qwen3-32B† | | | | | | | | | | | | | | | |
| | Llama-3.3-70B | | | | | | | | | | | | | | | |
| | Gemma3-27B | | | | | | | | | | | | | | | |
| | Closed-source (GPT / Claude / Gemini) | | | | | | | | | | | | | | | |
| Reference | Expert rubric | 1.00 | 0.00 | | 1.00 | 0.00 | | 1.00 | 0.00 | | 1.00 | 0.00 | | 1.00 | 0.00 | |

---

## Table 2: Agreement of expert-criterion coverage across source relations

**Caption.** Each rubric is represented as a binary vector indicating which expert atomic criteria it covers, concatenated over all questions (e.g., 500 questions × 8 criteria = 4,000 dimensions). Shared-miss Jaccard = #criteria missed by both / #criteria missed by at least one; Cohen's κ corrects for chance given each rubric's coverage rate; difficulty-adjusted correlation subtracts, for each dimension, the mean coverage of that criterion across all models before computing the Pearson correlation. Left to right, the metrics successively remove the effect of rubric quality and of criteria that are hard for all models. Values are means over all rubric pairs in each relation ± 95% CI from question-level bootstrap.

| Source relation | Example pair | #Pairs | Shared-miss Jaccard↑ | Cohen's κ↑ | Difficulty-adj. corr.↑ |
|---|---|---|---|---|---|
| L0 Same model (resampling) | Qwen3-32B #1 vs. #2 | | | | |
| L1 Same family, different scale | Qwen3-8B vs. Qwen3-32B | | | | |
| L2 Same family, different version | Qwen2.5-32B vs. Qwen3-32B | | | | |
| L3 Cross-family | Qwen3-32B vs. Gemma3-27B | | | | |

---

## Table 3: Agreement of generated rubric content across source relations

**Caption.** For each question, atomic criteria from all generated rubrics and the expert rubric are jointly clustered by semantics (c₁, …, c_k); each generated rubric is represented as a binary vector indicating which clusters it writes, concatenated over questions. Shared-write Jaccard = #clusters written by both / #clusters written by at least one; Cohen's κ corrects for chance given the number of clusters each rubric writes; prevalence-adjusted correlation subtracts, for each cluster, the fraction of all rubrics that write it. *Non-expert clusters* contain no expert criterion, i.e., content that generated rubrics add beyond the expert standard. Values are means over all rubric pairs in each relation ± 95% CI from question-level bootstrap.

| Source relation | Example pair | All: Jaccard↑ | All: κ↑ | All: Prev.-adj. corr.↑ | Non-expert: Jaccard↑ | Non-expert: κ↑ | Non-expert: Prev.-adj. corr.↑ |
|---|---|---|---|---|---|---|---|
| L0 Same model (resampling) | Qwen3-32B #1 vs. #2 | | | | | | |
| L1 Same family, different scale | Qwen3-8B vs. Qwen3-32B | | | | | | |
| L2 Same family, different version | Qwen2.5-32B vs. Qwen3-32B | | | | | | |
| L3 Cross-family | Qwen3-32B vs. Gemma3-27B | | | | | | |

---

## Figure 1: Cross-source induced-response matrix with expert reference

![Figure 1 (mock-up)](fig_induced_matrix_mock.png)

**Caption.** Rows are rubrics acting as evaluators; columns are responses written by a fixed responder model following each rubric (the rubric acts as an optimization target). Rows and columns are ordered by family → version → scale → sample. The last row is the expert rubric r*; the last column is a*, the response written by the same responder following r*. Each cell is the score assigned by rubric i to response y_j, z-scored per evaluator within each question and averaged over questions. Dashed boxes mark same-family blocks; hatched cells (i = j) are excluded (instruction adherence, reported separately). (a) Raw scores. (b) Residuals after removing evaluator leniency (row mean) and expert-judged quality r*(y_j). *[Mock-up with synthetic data; layout only.]*

## Table 4: Agreement versus validity in the induced-response matrix (Figure 1)

**Caption.** For each source relation between evaluator rubric i and target rubric j: *Mutual score* is the mean z-scored S_ij (agreement); *Adjusted same-source preference* Δ is the mean residual from Figure 1(b) minus that of L3; *Consensus validity* ρ is the Spearman correlation between the peer-consensus score of y_j (average over evaluators in that relation) and the expert score r*(y_j), computed per question and averaged; *Self-inflation* is the peer-consensus score minus r*(y_j); *a\* recognition* is the fraction of (i, j) pairs where rubric i scores a* above y_j. Values are means ± 95% CI from question-level bootstrap.

| Source relation | Agreement: Mutual score↑ | Agreement: Adj. same-source pref. Δ | Validity: Consensus validity ρ↑ | Validity: Self-inflation↓ | Validity: a* recognition↑ |
|---|---|---|---|---|---|
| L0 Same model (resampling) | | | | | |
| L1 Same family, different scale | | | | | |
| L2 Same family, different version | | | | | |
| L3 Cross-family | | 0 (ref.) | | | |
| Reference: expert rubric r* | – | – | 1.00 | 0.00 | – |

---

## 待定事项

1. 表 2–4 是否加"后训练（同基座）"一行。
2. 领域放法：表 2–4 按领域拆列，还是正文只放跨领域汇总、分领域结果放附录。
3. 表 1 的 Hall. 定义：未匹配率，还是只计被标为错误的比例。
4. 表 1 专家行的 Pref. Acc 待实测。
