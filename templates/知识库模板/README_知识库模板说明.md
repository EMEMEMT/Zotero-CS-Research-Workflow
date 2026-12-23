# ResearchVault 知识库模板说明（计算机视觉版）

本目录用于 `01knowledge` 中不同类型知识页的结构化写作。模板服务于 CV / ML / DL 研究，但写作原则同样适用于其他实验型研究主题。

## 模板类型

| 模板 | 页面类型 | 适用对象 | 核心任务 |
|---|---|---|---|
| `主题模板.md` | `knowledge-theme` | 宏观研究主题 / 综合议题 | 汇总证据、形成阶段性综合判断 |
| `概念模板.md` | `knowledge-concept` | 概念、指标、变量、模块术语 | 明确定义、边界、测量与混淆项 |
| `方法模板.md` | `knowledge-method` | 算法、损失、训练策略、后处理 | 说明用途、假设、参数、诊断与误用 |
| `关系模板.md` | `knowledge-relation` | A→B、A→M→B、性能/效率关联 | 组织方向、强度、非线性、异质性与归因证据 |
| `争议模板.md` | `knowledge-controversy` | 文献结论冲突 / 技术路线争议 | 对照竞争观点并解释分歧来源 |
| `综合模板.md` | `knowledge-synthesis` | 多个主题、关系或争议的成熟综合 | 跨页综合并保留 claim 级证据边界 |
| `模型架构模板.md` | `knowledge-model` | 模型、Backbone、检测/分割/生成架构 | 记录结构、模块、特征流、损失、训练与开销 |
| `数据集 Benchmark 模板.md` | `knowledge-dataset` | 数据集、Benchmark、评测协议 | 记录规模、划分、指标、结果与局限 |
| `技术演进模板.md` | `knowledge-evolution` | 技术路线的谱系与转折 | 记录前序方法、关键改进、后续与开放问题 |
| `研究问题模板.md` | `knowledge-problem` | 可检验的视觉研究问题 | 记录背景、现有方案、瓶颈与研究方向 |

> 向后兼容：既有 Vault 中的 6 类知识页无需迁移或改写；新页面按内容选择 10 类中的最合适类型。没有 `cv_category` 的旧页仍然有效。

## 12 个逻辑分类（可选 `cv_category`）

`cv_category` 是可选字段，用于跨页面检索与组织，不改变 Vault 物理目录，也不强制页面只能属于一个类型。建议值：

| 逻辑分类 | 建议 `cv_category` | 常见页面类型 |
|---|---|---|
| 01 研究问题 | `research-problem` | `knowledge-problem`、`knowledge-theme` |
| 02 视觉模型 | `visual-model` | `knowledge-model`、`knowledge-synthesis` |
| 03 主干网络 | `backbone` | `knowledge-model`、`knowledge-method` |
| 04 算法方法 | `algorithm-method` | `knowledge-method`、`knowledge-concept` |
| 05 特征提取与融合 | `feature-extraction-fusion` | `knowledge-method`、`knowledge-model` |
| 06 损失函数 | `loss-function` | `knowledge-method`、`knowledge-relation` |
| 07 训练技术 | `training-technique` | `knowledge-method`、`knowledge-concept` |
| 08 数据集与 Benchmark | `dataset-benchmark` | `knowledge-dataset`、`knowledge-controversy` |
| 09 评价指标 | `evaluation-metric` | `knowledge-concept`、`knowledge-relation` |
| 10 技术演进 | `technical-evolution` | `knowledge-evolution` |
| 11 技术比较 | `technical-comparison` | `knowledge-relation`、`knowledge-controversy`、`knowledge-synthesis` |
| 12 开放问题 | `open-problem` | `knowledge-problem`、`knowledge-theme` |

字段名与页面类型是两套不同维度：例如 `knowledge-method` 页面可以记录 `loss-function`、`feature-extraction-fusion` 或 `training-technique` 类内容。`cv_category` 留空或省略均合法。

---

## 一、统一写作原则

### 1. 先写“判断”，再堆“文献”
知识页不是文献摘要集合。正文优先回答：

- 目前能确定什么？
- 证据在哪些条件下成立？
- 哪些内容还不能推广？
- 下一步缺什么证据？

### 2. 区分证据状态
页面级 `evidence_status` 只使用冻结 Schema 定义的：

- `fulltext_verified`：关键结论已由全文核验。
- `note_only`：页面来源目前为 Analytical Notes，尚未全文定向核验。
- `mixed`：页面同时包含以上两类证据。

`note_supported` 和 `interpretation` 是 claim-level verification state，不能填入页面级 `evidence_status`。

### 3. 区分证据角色
关系、争议与主题页中建议标记：

- `direct`：研究直接检验该结论。
- `conditional`：结论依赖特定任务、数据、模型、训练或评测条件。
- `mechanism`：主要支持机制链中的某一环。
- `contextual`：提供背景或外部有效性证据。
- `related`：相关但不承担更强的直接、机制或条件支持。反向证据仍使用合适的角色，并通过正文和 `agreement: conflicting` 表达冲突；不得新增 `counter` 角色。

### 4. 不跨越证据边界
以下情形不得自动写成一般规律：

- 单数据集 / 单划分 → 跨数据域规律
- 单一 Baseline 比较 → 广泛技术优越性
- 观察性相关 → 机制或因果
- 消融性能提升 → 模块设计被证明为唯一原因
- 单一输入分辨率 → 任意分辨率结论
- 单一硬件或精度设置 → 通用效率结论
- 预训练模型/外部数据结果 → 同条件训练结论
- 模型解释变量重要性 → 真实机制确认

### 5. 页面保持“两层阅读”
每页都应允许：

- **30 秒阅读**：顶部摘要卡 + 当前判断。
- **深入阅读**：证据矩阵、边界条件、来源与研究空白。

### 6. 知识准入与最小科研粒度

只创建可复用的科研知识单元：一个研究问题、概念、模型架构、方法、数据集/评测、技术演进、方向性关系、机制或明确争议。新节点必须至少能支持研究问题、假设、方法选择、模型选择、实验设计、结果解释、边界条件、跨研究比较或研究空白中的一项；否则保留在 Analytical Note。

不要把高频宽泛词直接做成最终节点。`计算机视觉`、`深度学习`、`目标检测` 可作为导航或父级标签，但应优先落到“模型—任务—数据—条件—结果”明确的单元。

### 7. 计算机视觉研究的默认检查框架

对 CV 研究页，检查视觉任务、输入输出、数据域与数据划分、Backbone、模块与特征流、损失与训练策略、评测指标与协议、输入分辨率、额外数据、计算开销与部署条件。结论只在特定条件下成立时，明确写为“条件依赖”，不得绝对化。

### 8. 模板中的字段说明、填写规范与示例

每个模板顶部都提供字段说明、填写规范与示例；示例仅演示格式，正式页面必须替换为 Vault 内可追溯证据。模板中的 `{{title}}`、`{{date:YYYY-MM-DD}}`、空表与示例内容在正式页面中必须替换或删除。

### 9. Claim ID 前缀

知识页中 claim 的 ID 使用以下前缀（后接主题 slug 与两位序号）：

| 前缀 | 适用页面 |
|---|---|
| `REL` | 关系页 |
| `CON` | 争议页 |
| `SYN` | 综合页 |
| `MOD` | 模型架构页 |
| `DAT` | 数据集 / Benchmark 页 |
| `EVO` | 技术演进页 |
| `PRB` | 研究问题页 |

---

## 二、建议文件命名

保持短、稳定、可链接：

- 主题：`小目标检测`
- 概念：`mAP 评价指标`
- 方法：`非极大值抑制`
- 关系：`模型容量—小目标性能`
- 争议：`预训练数据是否决定迁移性能`
- 模型：`FPN 特征金字塔`
- 数据集：`COCO 数据集`
- 技术演进：`CNN 到 Vision Transformer`
- 研究问题：`小目标检测`

尽量避免把年份、作者名、单篇论文题名写入知识页文件名。

---

## 三、建议 Knowledge Page 的最低完成标准

一页只有在满足以下条件后才建议标记为稳定知识页：

1. 有明确的“当前判断”；
2. 结论与证据来源可追溯；
3. 至少说明一个边界条件；
4. 没有把相关、消融或基准比较写成因果或普适结论；
5. 页面级 `evidence_status` 与 claim-level verification state 没有混淆；
6. 研究空白来自证据缺口，而非泛泛而谈；
7. 能与其他概念 / 方法 / 模型 / 数据集 / 关系页形成双向链接；
8. 对关系、争议、模型、数据集与综合页，来源可由 `source_notes` 追溯到正式 Analytical Note 与 `zotero_key`；
9. 不将预测、归因或单数据集结果表述为领域规律；
10. 性能/效率比较记录任务、数据集、输入、模型、训练预算与评测协议，或明确标注不可比较。
