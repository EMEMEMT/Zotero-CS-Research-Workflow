# CV classification and analysis-module routing

Use this after the paper identity is resolved and before the Analytical Note gate. The vocabulary is shared with [`zotero-analytical-writer/references/cv-analysis-modules.md`](../../zotero-analytical-writer/references/cv-analysis-modules.md); when the two ever differ, the writer reference is the enum authority and this routing file must be aligned rather than inventing new values.

## 1. Classify the paper

Record each decision in the orchestrator run record and pass it to `zotero-analytical-writer` and then `research-vault-knowledge-maintainer`.

1. **Research field / domain**: primary Computer Vision, or a directly related ML/DL method with a genuine visual component. State the evidence (title, abstract, task, data, metric) for the classification.
2. **Visual tasks (`cv_tasks`)**: use the 22 fixed names from the writer reference (`Image Classification` … `Other Computer Vision Tasks`). Multi-select; write the list joined by `;` in Note frontmatter. Name the primary task first. Record adjacent tasks only when the paper actually evaluates them.
3. **Paper types (`paper_types`)**: use the 16 fixed names (`Novel Method`, `Model Architecture`, `Backbone Network`, `Detection Method`, `Segmentation Method`, `Tracking Method`, `Representation Learning`, `Self-supervised Learning`, `Theoretical Analysis`, `Benchmark`, `Dataset`, `Survey`, `Empirical Study`, `Image Generation`, `Image Restoration`, `3D Vision`). Multi-select; `;`-joined. A paper can be both `Model Architecture` and `Detection Method`.
4. **Models / algorithms / techniques**: list the named models, backbones, modules, losses, training strategies, datasets, benchmarks and metrics the paper actually introduces or evaluates. Do not infer a named model from a generic phrase.
5. **Evidence density**: note whether the paper is method/architecture-heavy, benchmark/data-heavy, theory-only, survey, or a reproducibility/implementation report; use it to prioritize modules.

If the classification cannot be resolved from available material, record the best-supported labels and the unresolved item; do not silently default to `Other Computer Vision Tasks` when the paper clearly states a task, and never invent a component.

## 2. Select analysis modules

Start from the task + primary paper type and use the mapping in the writer reference (section 5). Required modules are loaded for the Note's sections; optional modules are used only when the paper actually contains the component. Every template section remains present; unavailable content is `Not Reported`.

- Method/architecture-heavy papers: prioritize tasks, problem/gap/contribution, architecture, feature extraction/fusion, formulas, algorithm, loss, training, experiments, ablation, cost, limitations, reproducibility.
- Dataset/benchmark/survey papers: prioritize task, contribution, dataset/benchmark, experiments, cost/reproducibility, limitations; do not force a full loss/algorithm derivation.
- Theory papers: prioritize problem, assumptions, formulation, theory scope, experiments; do not convert conjectures into theorems.
- VLM-related papers: analyze only the genuine vision portion; the language side or alignment module is a related module and does not redefine the main task.

## 3. Knowledge routing

After the Note passes its gate, hand off the structured result to `research-vault-knowledge-maintainer` with: `cv_tasks`, `paper_types`, model/backbone/module names, datasets/benchmarks/metrics and comparability limits, equations/loss/training/cost, limitations/Not Reported items, and the evidence locations (`§/Fig./Table/Eq.` plus verification state). The Note is `note_supported`/`interpretation` until independently verified in Fulltext or PDF.

Choose the target knowledge page by primary reusable object, using the schema's ten types and 12 optional `cv_category` values:

| Paper content | Preferred page types | Suggested `cv_category` |
|---|---|---|
| New backbone / overall model | `knowledge-model` (+ `knowledge-method` only for a distinct reusable method) | `visual-model` / `backbone` |
| Detection / segmentation architecture | `knowledge-model` + `knowledge-dataset` when a dataset/benchmark is central | `visual-model` / `algorithm-method` |
| Novel training / loss / optimization technique | `knowledge-method` | `loss-function` / `training-technique` |
| Dataset, benchmark, evaluation protocol | `knowledge-dataset` | `dataset-benchmark` |
| Metric or operationalized concept | `knowledge-concept` | `evaluation-metric` |
| Lineage / inheritance of methods | `knowledge-evolution` | `technical-evolution` |
| Unresolved bottleneck across papers | `knowledge-problem` | `research-problem` / `open-problem` |
| Cross-paper comparison or synthesis | `knowledge-relation` / `knowledge-controversy` / `knowledge-synthesis` | `technical-comparison` |
| Durable theme over many papers | `knowledge-theme` | appropriate category or empty |

Only create new pages for durable reusable objects; a paper's one-off variant normally updates an existing method/model page or is left in the Note.

## 4. Duplicate and identity check

Before any new Knowledge page, maintainer searches existing titles and aliases in `01knowledge/` (including `index.md`) for the model/algorithm/dataset/metric. If a canonical page exists, update it; if one object is split across pages, resolve the boundary explicitly or report `MANUAL_REVIEW_REQUIRED`. Do not create synonym pages, and never create empty pages to satisfy links. When a page links a paper, use a real Analytical Note path and keep `zotero_key` only in the identity chain.

## 5. Fair-comparison gate for the handoff

When the paper or a future Knowledge update compares models, carry: task, dataset/train-val-test split, input resolution, backbone, pretraining, training data/budget/epochs, augmentation, evaluation protocol (single/multi-scale, ensemble, extra data), inference hardware/precision, parameters/FLOPs/MACs, and metric definition. If a condition is missing, record `Not Reported`; do not assume a default. A benchmark gain without matched conditions is a conditional/related observation, not a general superiority claim.

## 6. State and resume

The existing workflow states and retry semantics are unchanged. Store the CV routing decision (tasks, types, modules, target pages, duplicate-check result, unresolved items) in the per-paper run record so an interrupted ingest resumes without reclassifying or duplicating Knowledge pages. A classification uncertainty that prevents routing is `MANUAL_REVIEW_REQUIRED`; a schema gap is `SCHEMA_REVIEW_REQUIRED`; neither is a validation pass.
