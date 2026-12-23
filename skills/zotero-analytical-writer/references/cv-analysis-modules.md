# Computer Vision Analysis Modules

本参考文件定义 `zotero-analytical-writer` 在计算机视觉（CV）/ 机器学习（ML）/ 深度学习（DL）论文中的分析模块、分类字段、证据要求与模板章节映射。它是写作方法的补充，不覆盖 Vault 模板；模板决定章节与字段，本文件决定“分析什么、依据什么、如何标注”。

## 1. 适用边界与基本原则

- 默认对象是 CV 研究及其直接相关的 ML/DL 方法。论文以语言模型或其他模态为主时，只有当视觉视觉模块、视觉 backbone、视觉特征或跨模态视觉对齐构成论文不可分割的一部分时才纳入 CV 分析；否则不强行按 CV 模板填充。
- VLM、多模态、视觉-语言模型不默认作为主任务分类；仅在论文真实涉及且与视觉任务直接相关时，作为“相关任务/相关模块”记录，不改写主任务。
- 任务、论文类型均为多标签；主任务与相关任务、主类型与相关类型分开写。
- 先判定“论文实际报告了什么”，再判定“论文属于什么类型”。不要因为论文标题含某个词就升级其证据等级。
- 证据优先级：Original PDF / MinerU Fulltext > 可核对的图、表、公式与附录 > Zotero 批注 > 阅读者判断。Zotero metadata 只能证明身份与书目信息，不能单独证明方法或结论。
- 无法定位：写“未在当前材料中定位到可核验原文”或 `Not Reported`。不得补写公式、架构、参数量、实验数字或引用。
- 可复现性依赖具体信息；缺失项要显式列出，不用常识补齐。

### 1.1 三类标注

| 标记 | 含义 | 使用要求 |
| --- | --- | --- |
| `【原文】` | 作者明确写出，或可由原文图表直接核对 | 附 `§/Fig./Table/Eq./Appendix` 或已核验页码 |
| `【AI 推导】` | 基于原文结构、公式、实验设置的逻辑推导 | 写出推导依据；不得伪装成作者结论 |
| `【研究者判断】` | 阅读者的评价、延伸或研究想法 | 与作者声明分开；不进入 `fulltext_verified` 证据链 |

## 2. 视觉任务分类（cv_tasks）

任务列表固定如下，Note frontmatter 的 `cv_tasks` 使用英文名、分号分隔。至少选择主任务，可多选；不要为了“覆盖全”添加论文未涉及的标签。

| # | 视觉任务 | 常见评测指标（按论文实际口径选择） |
| --- | --- | --- |
| 1 | Image Classification | Top-1 / Top-5 accuracy |
| 2 | Object Detection | AP、AP50、AP75、mAP、FPS |
| 3 | Semantic Segmentation | mIoU、mAcc、IoU |
| 4 | Instance Segmentation | mask AP、box AP |
| 5 | Panoptic Segmentation | PQ、SQ、RQ |
| 6 | Object Tracking | MOTA、IDF1、ID switch |
| 7 | Multi-Object Tracking | MOTA、IDF1、HOTA |
| 8 | Pose Estimation | OKS-AP、PCK、AUC |
| 9 | Action Recognition | Top-1 / Top-5 accuracy、clip accuracy |
| 10 | Image Retrieval | mAP、Recall@K |
| 11 | Image Generation | FID、IS、CLIPScore、人工评价 |
| 12 | Image Restoration | PSNR、SSIM、LPIPS |
| 13 | Super-Resolution | PSNR、SSIM、LPIPS |
| 14 | Image Registration | Dice、TRE、NCC、配准误差 |
| 15 | 3D Reconstruction | Chamfer distance、PSNR、SSIM、F-score |
| 16 | Depth Estimation | RMSE、AbsRel、δ 阈值准确率 |
| 17 | Optical Flow | EPE、F1 |
| 18 | Visual Representation Learning | linear probe、kNN、fine-tune、迁移结果 |
| 19 | Self-Supervised Learning | linear eval、fine-tune、label efficiency |
| 20 | Few-shot Learning | 1-shot / 5-shot accuracy、N-way K-shot |
| 21 | Domain Adaptation | target-domain accuracy / mIoU |
| 22 | Other Computer Vision Tasks | 按论文定义记录指标；不得省略口径 |

指标必须记录名称、取值范围、统计口径与比较条件（单尺度/多尺度、是否集成、是否使用额外数据或模型）。

## 3. 论文类型分类（paper_types）

`paper_types` 使用以下英文名，分号分隔，可多选。论文类型影响分析重点，不改变模板章节。

| 论文类型 | 分析重点 |
| --- | --- |
| Novel Method | 新问题设定、方法组件、与基线差异、消融 |
| Model Architecture | 整体结构、模块、数据流、参数量与计算量 |
| Backbone Network | 特征提取、层级、感受野、预训练与迁移 |
| Detection Method | 框/掩码表示、标签分配、匹配、后处理、检测指标 |
| Segmentation Method | 像素级表示、上下文/边界、损失、mIoU |
| Tracking Method | 时序建模、数据关联、身份保持、MOTA/IDF1 |
| Representation Learning | 预训练目标、线性探针、迁移与泛化 |
| Self-supervised Learning |  pretext task、正负样本、数据增强、标签效率 |
| Theoretical Analysis | 假设、证明、界、适用条件；不把猜想写成定理 |
| Benchmark | 数据/协议/指标、可比性、排行榜与复现 |
| Dataset | 规模、类别、标注、划分、偏差、许可 |
| Survey | 分类体系、覆盖范围、综述结论与作者评价 |
| Empirical Study | 实验问题、控制变量、统计、稳健性 |
| Image Generation | 生成模型、采样、条件控制、FID/IS 与人工评价 |
| Image Restoration | 退化建模、重建质量、感知质量、效率 |
| 3D Vision | 几何表示、相机/点云/网格、重建或定位指标 |

## 4. 18 个分析模块

| # | 模块 | 模板章节 | 必答问题 |
| --- | --- | --- | --- |
| 1 | Computer Vision Task Classification | 视觉任务定义 | 主任务/相关任务、输入输出、设定、指标 |
| 2 | Research Problem Analysis | 研究问题 | 要解决什么、约束、为何困难 |
| 3 | Research Gap Analysis | 研究空白 | 既有工作不足、作者声称的空白、类型 |
| 4 | Core Contribution Analysis | 核心贡献 | 贡献清单、对应子问题、验证位置、边界 |
| 5 | Visual Representation Analysis | 总体架构 / 特征提取 | 表示对象、层级、几何/语义信息 |
| 6 | Model Architecture Analysis | 总体架构 / Backbone / 核心模块 | 总体 pipeline、模块分工、数据流 |
| 7 | Feature Extraction Analysis | 特征提取 | 层级、算子、尺度、预训练特征 |
| 8 | Mathematical Formulation | 数学公式 | 公式用途、符号、模块、假设、相邻关系 |
| 9 | Algorithm Analysis | 算法 | 输入输出、步骤、训练/推理差异、复杂度 |
| 10 | Loss Function Analysis | 损失函数 | 分项、权重、监督信号、行为、消融 |
| 11 | Training Strategy Analysis | 训练策略 | 优化器、调度、增强、预训练/微调、正则 |
| 12 | Dataset Analysis | 数据集 | 规模、标注、划分、预处理、偏差、许可 |
| 13 | Benchmark Analysis | Benchmark | 协议、指标、基线、可比性、报告方式 |
| 14 | Experimental Design Analysis | 实验设置 | 硬件、超参数、基线公平性、重复性 |
| 15 | Ablation Study Analysis | 消融实验 | 设计、结果、模块贡献、交互、限制 |
| 16 | Computational Cost Analysis | 计算开销 | 参数、FLOPs、显存、延迟、训练成本、权衡 |
| 17 | Limitations Analysis | 局限 | 作者承认、设置导致、假设导致、泛化风险 |
| 18 | Implementation & Reproducibility Analysis | 复现性 | 官方仓库、Framework/依赖、Backbone 实现、模型权重、数据可得性、训练/推理配置、复现说明与状态、代码分析、缺失项 |

此外，模板中的“研究背景”“核心模块”“特征融合”“主要结果”“个人分析”“关联精读笔记”需要从上述模块的证据中组织，不另立一套独立字段。

## 5. 模块选择与章节映射

| 场景 | 必读模块 | 可按论文补充 |
| --- | --- | --- |
| 图像分类 | 1–7、9–18 | 特征融合（若有多分支/多尺度融合） |
| 目标检测 / 分割 | 1–18 | 核心模块、特征融合、数学公式、算法（匹配/后处理） |
| 跟踪 / 动作识别 | 1–11、13–18 | 时序特征提取、特征融合、算法（关联/解码） |
| 姿态估计 / 深度 / 光流 / 配准 / 3D | 1–18 | 几何公式、坐标变换、投影/采样、数据集细节 |
| 图像生成 / 复原 / 超分 | 1–18 | 生成/退化模型、采样算法、感知指标、计算开销 |
| 自监督 / 表征 / 少样本 / 域适应 | 1–11、13–18 | 预训练目标、数据增强、迁移协议、标签效率 |
| Benchmark / Dataset / Survey | 1、3、4、12–18 | 分类体系、统计口径、可复现性与偏差 |
| 理论分析 / 实证研究 | 1–4、8、12–18 | 定理假设、证明范围、统计检验、稳健性 |
| VLM 相关 | 仅纳入论文中真实的视觉部分 | 语言侧、对齐模块作为相关模块；不默认改写主任务 |

选择原则：先按主任务与主论文类型选必读模块；再按论文实际包含的组件补充。模板章节全保留，但内容写 `Not Reported` 而非删除空章节。

## 6. 证据与写作要求

1. **任务与问题**：任务类别、输入输出、评价指标必须和论文原文一致；不要把相邻任务（如语义分割与全景分割）混写。
2. **架构与模块**：写清模块输入输出、位置、数据流与设计动机；图号不能替代文字描述。原文没有的结构不得凭“常见做法”补齐。
3. **公式**：逐条记录用途、位置、符号、所属模块、在流程中的作用、相邻公式关系、假设与限制。公式只保留可核对的；乱码或残片不作解释。
4. **算法**：区分训练与推理；伪代码、步骤、复杂度和后处理分开写。
5. **损失**：写清总损失与分项、权重、监督对象；不把损失名称当成作用解释。
6. **训练与数据**：区分论文明确报告、作者未说明、阅读者推断；数据划分与评测协议单独写，避免和训练设置混淆。
7. **实验与结果**：任何数字都附 `Table./§/Fig.`；比较前核对 backbone、预训练、输入分辨率、训练数据、epoch、是否集成、评测协议。不可比时不写“优于”。
8. **消融**：模块 ↔ 指标变化要逐项对应；注意单数据集/单 seed 的证据强度。
9. **开销**：参数量、FLOPs、显存、延迟、吞吐、硬件与精度必须同口径；缺一项就不做完整效率优劣判断。
10. **局限**：区分作者承认、实验设置限制、方法假设限制、研究者判断。
11. **复现性**：列出缺失细节，而不是用常见默认值补齐。
12. **研究空白与个人分析**：研究空白先写作者声明；研究者的延伸判断放“个人分析”并标注 `【研究者判断】`。

## 7. 向 Knowledge 的交接字段

Writer 完成后应提供（供 Maintainer 读取）：

- `cv_tasks`：英文任务名分号列表。
- `paper_types`：英文论文类型分号列表。
- 主要模型/方法名、backbone、关键模块名。
- 数据集、benchmark、指标与可比性限制。
- 公式编号、损失、训练策略、计算开销。
- 官方代码仓库、模型权重、训练/推理配置与复现状态（未实际运行不得写已复现）。
- 局限、未报告项与复现性缺口。
- 可创建/更新的知识页类型：模型架构、数据集/benchmark、技术演进、研究问题，或既有概念/方法/主题/关系/争议/综合页。
- 每个知识页 claim 的证据位置（`§/Fig./Table/Eq.` 及核验状态）。

交接时不得把 Note 的概述自动升级为 `fulltext_verified`；需要 Fulltext 独立核验。
