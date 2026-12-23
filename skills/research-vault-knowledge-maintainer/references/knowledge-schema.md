# ResearchVault Knowledge Schema (Frozen, CV Edition)

This reference is the single source of truth for Knowledge Wiki structure. The CV edition extends the original schema with four page types, one optional logical-classification field, and claim-ID prefixes. It is a backward-compatible extension: existing pages keep their types and fields, and pages without `cv_category` remain valid. Do not invent further page types or fields; if evidence cannot be represented, report `SCHEMA_REVIEW_REQUIRED`.

## Scope and page types

The only supported `type` values are:

- Original six: `knowledge-theme`, `knowledge-concept`, `knowledge-method`, `knowledge-relation`, `knowledge-controversy`, `knowledge-synthesis`
- CV additions: `knowledge-model`, `knowledge-dataset`, `knowledge-evolution`, `knowledge-problem`

Knowledge pages synthesize across papers. A `knowledge-model` page can describe a reusable model/backbone/architecture, a `knowledge-dataset` page a dataset or benchmark protocol, a `knowledge-evolution` page a technical lineage, and a `knowledge-problem` page a testable visual research problem. Do not create paper, author, journal, raw-key, or other page types without a schema migration.

## Common frontmatter

Every page has: `type`, `title`, `aliases`, `status`, `evidence_count`, `source_notes`, `related`, `last_updated`, and `evidence_status`.

- `evidence_count` is a distinct-source coverage count, never a count of support for every claim.
- `source_notes` contains only `[[REAL_ANALYTICAL_NOTE_PATH|HUMAN_READABLE_SHORT_NAME]]` links.
- `related` contains Knowledge navigation links, not paper evidence.
- `evidence_status` is the page-level summary: `fulltext_verified`, `note_only`, or `mixed`.

Relation pages additionally require `subject`, `relation`, `object`, and `agreement`. Controversy pages require `agreement`. Synthesis pages may use `agreement` only when it has a defined meaning. The new page types (`knowledge-model`, `knowledge-dataset`, `knowledge-evolution`, `knowledge-problem`) require only the common fields; optional structured content belongs in their visible template sections, not in invented frontmatter fields.

### Optional `cv_category`

`cv_category` is an optional logical classification field available to all page types. It is a cross-page navigation aid and does not replace `type` or change physical directories. Allowed values (empty/omitted is valid):

`research-problem`, `visual-model`, `backbone`, `algorithm-method`, `feature-extraction-fusion`, `loss-function`, `training-technique`, `dataset-benchmark`, `evaluation-metric`, `technical-evolution`, `technical-comparison`, `open-problem`.

## Frozen enumerations

| Field | Allowed values |
| --- | --- |
| `status` | `emerging`, `developing`, `established`, `conditional`, `contested` |
| `agreement` | `strong`, `mixed`, `conflicting`, `insufficient` |
| Claim evidence role | `direct`, `mechanism`, `conditional`, `contextual`, `related` |
| Claim verification state | `fulltext_verified`, `note_supported`, `interpretation` |
| Gap provenance | `evidence-backed`, `interpretive` |
| `cv_category` (optional) | see the 12 values above; empty/omitted also valid |

`conditional` describes dependence on task definition, dataset/split, input resolution, model/pretraining, training budget, evaluation protocol, or deployment setting; it does not itself mean `contested`. `conflicting` requires comparable evidence with genuinely opposing directions after accounting for those conditions.

## Claim record

Use natural section titles in Markdown. Store metadata for important claims in `01knowledge/.meta/claims/<claim_id>.json`; Markdown itself contains only the human-readable claim.

```markdown
**结论**：…

- **证据**：[[02vault/.../完整论文标题|可读短名]]
- **证据类型**：直接证据
- **验证**：全文已核验
```

`direct` tests the target relation or question; `mechanism` supports a pathway; `conditional` supports a modifier or dependency; `contextual` supplies a task, dataset, metric, scenario, or other setting; and `related` is relevant but not any stronger role. `fulltext_verified` requires the chain Knowledge → Analytical Note → `fulltext_path` → Fulltext. `interpretation` must visibly say `interpretation` or `解释` and cannot be presented as an author-level result.

Claim IDs are unique and permanent. Use `REL-`, `CON-`, `SYN-`, `MOD-`, `DAT-`, `EVO-`, or `PRB-`, a readable uppercase topic token, and a two-digit sequence:

`^(REL|CON|SYN|MOD|DAT|EVO|PRB)-[A-Z0-9]+(?:-[A-Z0-9]+)+-\d{2}$`

`MOD` = model architecture, `DAT` = dataset/benchmark, `EVO` = technical evolution, `PRB` = research problem. Do not reuse retired IDs.

Each claim sidecar contains `claim_id`, `page_path`, `section_heading`, `normalized_statement`, `statement_hash`, `evidence_role`, `verification_state`, and `source_notes`. Claim IDs, role enums, and verification states must not be embedded in Knowledge Markdown. The validator treats embedded HTML and Obsidian comments as errors after migration.

## Gap record

Store each gap in `01knowledge/.meta/gaps/` and its index; do not embed a marker in Markdown.

```markdown
{"gap_provenance": "evidence-backed"}
```

An `evidence-backed` gap explicitly says it is limited to current Vault coverage. An `interpretive` opportunity visibly labels itself `interpretation`; it is a research direction, not a claim that the entire field lacks work.

## Source identity and metadata

A human-readable short name is an alias, not an identity. Resolve source identity through the linked Analytical Note and its `zotero_key`; never display a raw key in normal Knowledge prose or properties. Never create an empty note to satisfy a link.

Machine metadata belongs only in `01knowledge/.meta/`; it must not be linked from ordinary Knowledge pages or listed in the Knowledge Index.

## CV evidence comparison contract

For model, dataset, relationship, controversy, and synthesis pages that compare performance or efficiency:

- record the visual task, dataset and split, input resolution, backbone/pretraining, training budget, evaluation protocol, and inference setting (hardware/precision) when reported;
- never label a result as better than another without comparable settings;
- treat controlled ablation, benchmark comparison, theory, and observational association as distinct evidence strengths;
- if a setting is missing, write `Not Reported` rather than assuming a default.

## Templates

Use the ten canonical user templates in [`../../../templates/知识库模板/`](../../../templates/知识库模板/):

- original: `主题模板.md`, `概念模板.md`, `方法模板.md`, `关系模板.md`, `争议模板.md`, `综合模板.md`
- CV additions: `模型架构模板.md`, `数据集 Benchmark 模板.md`, `技术演进模板.md`, `研究问题模板.md`

Read `README_知识库模板说明.md` for field rules, examples, naming, and minimum completion standards. Do not maintain a second copy under the Skill references directory.
