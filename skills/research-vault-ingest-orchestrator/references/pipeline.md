# Production ingest pipeline

## Entry condition

Accept a paper only when the user identifies it by Zotero item, `zotero_key`, a Zotero URI, collection plus an unambiguous item, or another resolvable explicit reference. This workflow does not discover papers.

## Stages

1. **State inspection** — inspect existing Note, Fulltext, Knowledge source coverage, sidecars, prior log entries, and Note conformance to the active Vault template or bundled fallback without writing.
2. **Identity resolution** — use `zotero-data-fetcher` to resolve parent `zotero_key`, PDF `pdf_key`, and a currently usable attachment reference or path. A conflict becomes `MANUAL_REVIEW_REQUIRED`.
3. **Fulltext gate** — reuse a valid formal Fulltext first; otherwise use `zotero-fulltext-archiver` with a converter actually available in the current environment.
4. **CV classification and module routing** — use `references/cv-routing.md` to identify the research field, multi-label `cv_tasks` (22 fixed names), multi-label `paper_types` (16 fixed names), named models/algorithms/techniques, and selected analysis modules. If the paper has no genuine CV content, keep the original workflow. Record the decision in the per-paper run record.
5. **Analytical Note gate** — reuse a valid formal Note only if its identity, source links, and structure conform to the canonical template; otherwise use `zotero-analytical-writer` in create or same-path template-repair mode after sufficient source material is available. Pass `cv_tasks`, `paper_types`, and the module selection; the writer keeps the full CV template structure and writes `Not Reported` for unavailable content.
6. **Pair validation** — require reciprocal Note/Fulltext paths and matching `zotero_key` and `pdf_key`; validate image links where Fulltext exists.
7. **Knowledge decision** — call `research-vault-knowledge-maintainer` only with the completed Note and evidence state. It decides whether existing Knowledge is strengthened, conditioned, bounded, challenged, newly supported, or unchanged; it checks duplicate titles/aliases and chooses among the ten page types (including model, dataset/benchmark, evolution, research problem) by primary reusable object.
8. **Final validation and log** — validate Note-template conformance, quotation/page evidence, reciprocal links, images, and CV comparison conditions; run a project Knowledge validator when one exists, otherwise perform and report the manual checks, then append the human-readable log event only if the applicable contract passes.

## Delegation map

| Stage | Owner | Must not be duplicated here |
| --- | --- | --- |
| Zotero identity/PDF lookup | `zotero-data-fetcher` | Zotero database queries and attachment discovery |
| PDF to formal Fulltext | `zotero-fulltext-archiver` | Converter installation, machine-specific runners and image migration code |
| CV classification/module routing | `research-vault-ingest-orchestrator` | Inventing task/paper-type enums or writing the Note |
| Structured paper understanding | `zotero-analytical-writer` | Note template and writing logic |
| Cross-paper synthesis | `research-vault-knowledge-maintainer` | Frozen schema, templates, claims and gaps |
| Later user questions | `research-vault-literature-retrieval` | Ingest execution |

## CV handoff contract

The orchestrator passes the writer: tasks, types, selected modules, named components, and any classification uncertainty. The writer returns: `cv_tasks`, `paper_types`, model/backbone/module names, datasets/benchmarks/metrics, comparison conditions, equations/loss/training/cost, limitations and `Not Reported` items, and evidence locations. The maintainer receives the same fields plus the Note's verification state; it must independently verify precise claims against the linked Fulltext before marking them `fulltext_verified`.
