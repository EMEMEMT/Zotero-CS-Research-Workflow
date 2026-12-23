---
name: zotero-analytical-writer
description: "使用 Zotero metadata、批注和可访问的全文证据，按当前 Vault 的计算机视觉精读模板创建或更新中文精读笔记，覆盖任务分类、模型架构、模块、公式、训练、实验、消融、开销与复现性，并确保 Zotero 链接、公式与原文引用真实可追溯。"
---

# Zotero Analytical Writer

## Canonical template

Resolve `vault_root` from the user-specified Vault or the current agent workspace that contains the target Note. For every Note creation or content update, first read the current Vault's own 精读模板 when it exists. Otherwise use the bundled fallback at `../../templates/论文精读模板.md`. The selected template is the structural authority for this task. Start a new Note from it; update an existing Note in place rather than introducing a parallel structure. All output paths must be real paths relative to `vault_root`, never machine-specific examples.

Keep the visible section order exactly as follows:

`基本信息（Paper Metadata） → 研究背景（Research Background） → 研究问题（Research Problem） → 研究空白（Research Gap） → 核心贡献（Core Contributions） → 视觉任务定义（Visual Task Definition） → 总体架构（Overall Architecture） → Backbone → 核心模块（Core Modules） → 特征提取（Feature Extraction） → 特征融合（Feature Fusion） → 数学公式（Mathematical Formulation） → 算法（Algorithm） → 损失函数（Loss Function） → 训练策略（Training Strategy） → 数据集（Dataset） → Benchmark → 实验设置（Experimental Settings） → 主要结果（Main Results） → 消融实验（Ablation Study） → 计算开销（Computational Cost） → 局限（Limitations） → 复现性（Implementation & Reproducibility） → 个人分析（Personal Analysis） → 关联精读笔记（Related Papers）`

Keep the template's table, field labels, heading levels, and frontmatter fields. Replace every retained placeholder with verified content; remove unused optional module/formula blocks, surplus result/quote pairs, and placeholder related-note links. Do not add legacy headings such as `一句话摘要`, `研究对象`, `研究方法`, `数据来源`, `研究结论`, `我的判断`, `研究对象与问题`, `整体流程`, `数据与证据定位`, `局限与后续问题`, or `Zotero信息`. Limitations belong in `局限` and `个人分析`; missing experimental details belong in the corresponding section and `复现性`.

## 阅读语料与分析模块

Writer 只负责分析层：`metadata + annotations + MinerU Fulltext + 必要时 PDF → 中文 analytical note`。开始分析前读取本技能的 `references/cv-analysis-modules.md`，按其中的任务分类、论文类型与 18 个模块决定证据检查顺序。

- Fulltext 是原文证据，分析笔记是中文理解层；不得把二者混为一谈。
- 保留现有 `theme`、`study_area`、`data_source`、`methodology`、`core_variable`、`key_finding`、`relevance`、中文逻辑重构、学术垃圾过滤、公式防乱码、Zotero URI 和 Dataview 刷新逻辑。
- 不负责 PDF→MinerU；缺全文时交给 `zotero-fulltext-archiver`，不要自行伪造原文。
- 若已有正式 Fulltext，先复用并校验，不因 Note 模板修整而重新运行 MinerU。
- 论文不是 CV/ML/DL 相关时，不强行套用 CV 术语；若仍是用户的文献笔记对象，保留模板结构但如实写 Not Reported/不适用，并在个人分析说明。

## CV 分类与证据约定

- 先判断论文是否属于 CV 研究，并判定主任务与相关任务、主论文类型与相关类型。任务、论文类型可多标签。
- VLM、多模态或语言模型只作为相关任务/相关模块记录，不得默认成为主任务分类。
- 使用 `references/cv-analysis-modules.md` 中的英文标准名：`cv_tasks`（22 个任务）、`paper_types`（16 个类型）。在 Note frontmatter 中以双引号字符串、分号分隔，例如 `cv_tasks: "Object Detection; Semantic Segmentation"`、`paper_types: "Novel Method; Model Architecture"`。
- 任务分类必须落到论文实际输入输出与设定；不要因为相邻任务相似就合并，也不要为了齐全添加未涉及标签。
- 三类标注必须保留：`【原文】`、`【AI 推导】`、`【研究者判断】`。推导要说明依据；研究判断不进入 `fulltext_verified`。
- 每个技术陈述尽量附证据位置：`§`、`Fig.`、`Table.`、`Eq.`、Appendix，或已核验的 PDF 页码。`page_mapping: unknown` 时不得猜页码。
- 论文未报告的信息写 `Not Reported`；无法定位原文时写“未在当前材料中定位到可核验原文”。不得用常见架构、默认超参数或领域常识补齐。

## 各模块写作要求

- **研究背景 / 问题 / 空白 / 贡献**：区分作者声明与阅读者推断；研究空白逐条对应既有工作的不足；贡献要对应子问题与验证位置。
- **技术创新判断**：不得仅根据摘要判断模型的实际技术创新；必须核对方法、公式、结构与实验/消融，确认贡献在论文中的证据位置。
- **视觉任务定义**：写清输入、输出、任务设定、主/相关任务与评价指标口径。
- **总体架构 / Backbone / 核心模块**：画出或文字描述从输入到输出的数据流、模块位置、输入输出、设计动机；不凭常识补结构。模块数量按论文实际增减。
- **特征提取 / 特征融合**：区分层级、尺度、模态、融合位置与算子；给出效果证据和额外开销。
- **数学公式**：逐条写用途、位置、公式、符号、所属模块、在整体流程中的作用、相邻公式关系、假设与限制；仅保留原文可靠公式，乱码或残片不强行解释。
- **算法**：区分训练与推理；步骤、伪代码、复杂度、关键实现与后处理分开。
- **损失 / 训练 / 数据**：损失写总分项、权重、监督信号与消融；训练写优化器、调度、增强、预训练/微调与缺失项；数据集写规模、划分、标注、预处理、许可与偏差。
- **Benchmark / 实验设置 / 主要结果 / 消融**：比较前核对 backbone、预训练、输入分辨率、额外数据、训练预算、是否集成与评测协议；不可比时不写“优于”。每条数字附图表位置；消融逐模块对应指标变化并说明证据强度。
- **计算开销**：参数、FLOPs、显存、延迟、吞吐、硬件与精度同口径比较；缺项不做完整效率结论。
- **局限 / 复现性**：区分作者承认、实验设置限制、方法假设限制与研究者判断；复现性逐项列出已报告/缺失信息，并记录官方代码仓库、Framework/依赖、Backbone 实现、模型权重、数据可得性、训练与推理配置、复现说明/状态和代码静态分析。严格区分“作者描述 / 官方仓库实际内容 / AI 代码分析 / 实际运行结果”，未实际运行不得标记为已复现。
- **个人分析 / 关联精读笔记**：个人分析只写 `【研究者判断】`；关联笔记只保留真实存在且直接相关的 Note。

## Knowledge handoff contract

The Analytical Note is the structural-library layer for later Knowledge synthesis; it is not a substitute for the Knowledge Page template. Preserve machine-readable fields and make the following handoff explicit whenever the Note will feed Knowledge:

- distinguish author-reported findings, methods, limitations, and the writer's interpretation;
- retain the exact `zotero_key`, `note_path`, `fulltext_path`, formulas, quotations, and PDF/Fulltext entry points;
- record `cv_tasks`, `paper_types`, model/backbone/module/dataset/benchmark/metric fields, and evidence locations;
- record which conclusions were checked against Fulltext and which remain Note-only;
- never mark a Knowledge claim as `fulltext_verified` merely because the Note contains a summary;
- list candidate Knowledge pages (model architecture, dataset/benchmark, technical evolution, research problem, and existing concept/method/theme/relation/controversy/synthesis pages) with claim evidence status;
- if a field or conclusion cannot be located in the Note or Fulltext, write “未在当前材料中定位到可核验原文”，not a reconstructed quote or inferred page number.

When a later Knowledge task asks for “all papers”, the Knowledge Maintainer must read the Note's structured fields and the linked Fulltext independently; the Writer must not collapse the two layers into a single unsupported summary.

## Frontmatter 与稳定身份

Keep the template frontmatter (`title`、`aliases`、`tags`、`created`、`source`、`author`、`year`、`venue`、`doi`、`theme`、`study_area`、`data_source`、`methodology`、`core_variable`、`key_finding`、`relevance`、`cv_tasks`、`paper_types`、`code_url`) and replace its placeholders with verified values. Add the following identity and navigation fields after the template fields when the values are known:

```yaml
type: literature-note
zotero_key: "Q22PFLNV"
pdf_key: "4RMSR7ZR"
doi: "..."
collection: "计算机视觉"
note_path: "02vault/计算机视觉/论文标题.md"
fulltext_path: "03fulltext/计算机视觉/Q22PFLNV.md"
```

New Analytical Notes are written only to `02vault/<collection>/<paper>.md`; new Fulltext records are written only to `03fulltext/<collection>/<zotero_key>.md`. Historical `note/` and `论文库/` files may be read during migration, but are never destinations for new files. Historical `fulltext/` links may be resolved as a read fallback; normalize a path only when updating that same Note.

## 原文引用规则

- “主要结果 + 原文引用”中的原文必须真实出现在 MinerU Fulltext 或 Original PDF。
- 严禁根据中文摘要反向生成英文 quote；定位不到时写“未在当前全文中定位到可核验原句”。
- 引用要保留必要上下文，检查否定、条件、稳健性限定、假设和局限。
- PDF 页码只有在可靠映射或实际 PDF 验证后才写入 `zotero://open-pdf/...?...page=` 或写入“PDF 第 n 页”；否则保留 Fulltext 链接并写“PDF 页码未验证”。不能因为 Fulltext 的 `page_mapping: unknown` 就猜页码，也不能因为页码未知而阻止通过原 PDF 直接核验引文。
- 结果区每一条主要发现都要紧邻至少一条真实原文引用或可核对表/图证据；先在 MinerU Fulltext 定位，再在 Original PDF 核对上下文、否定、条件、稳健性和页码。找不到原句时明确写“未在当前全文中定位到可核验原句”，不得反向生成 quote。

## 内容与格式约束

- `theme` 概括研究问题；`study_area`、`data_source`、`methodology`、`core_variable`、`key_finding`、`relevance` 必须来自真实材料，不复制大段摘要。
- 过滤作者地址、单位、邮编、邮箱、基金号和排版垃圾；数据与方法缺失时如实说明。
- 公式仅在原文可靠时保留；乱码或残片不强行解释，也不为占位符生成符号拆解。
- 写入前检查 YAML、美元符号配对、公式块闭合、`zotero://select/...` 和 PDF/Fulltext 入口。
- 写入前检查标题层级、模板占位符是否清除、结果证据是否成对、编号引用（`Fig.`/`Table`/`Eq.`/`§`）是否指向论文中真实存在的对象。
- `关联精读笔记` 只保留与研究问题、方法或结论存在直接关系的真实 Note；没有可确认的关联时，保留章节说明但移除示例链接。

## 写入与索引

1. 先判定是新建还是更新指定 Note；两种情况都先读取当前 Vault 模板或仓库随附模板。更新时允许重排正文以匹配模板，但不得改变稳定身份或制造重复 Note。
2. 在基本信息区的链接行加入 `全文 Markdown：[[03fulltext/<collection>/<zotero_key>]]`（路径存在时），并保留可验证的 Zotero 入口。
3. 新建论文笔记时才刷新四个根 Dataview 索引；更新既有 Note 不触发全库批量重写，但若标题、路径或索引字段变化，定向刷新受影响索引。
