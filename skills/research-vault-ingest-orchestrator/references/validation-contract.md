# Validation contract

Run only the checks applicable to the observed state; never convert an omitted stage into a pass.

## Identity and artifact checks

- Parent `zotero_key` is resolved and unique.
- `pdf_key` is resolved when a PDF/Fulltext is required.
- Note exists when the workflow claims a Note result.
- Note uses the active Vault's template, or the bundled fallback when the Vault has none, when strict template compliance is requested; no stale template placeholders or legacy headings remain.
- Note frontmatter preserves the stable identity and required source fields, including `zotero_key`, `pdf_key`, `fulltext_path`, and `note_path` when available.
- Formal Fulltext exists when the workflow claims a Fulltext result.
- Note → Fulltext and Fulltext → Note paths resolve when both artifacts exist.
- `zotero_key` and `pdf_key` agree across Note and Fulltext.
- All Fulltext image links resolve; no missing image target is accepted.
- Every conclusion that claims a finding has a directly located source quotation; PDF page numbers are present only when verified against the Original PDF or a reliable page mapping.
- For CV papers, Note frontmatter `cv_tasks` and `paper_types` contain only fixed enum names (semicolon-separated, multi-label); the selected CV template sections are present and unavailable items are `Not Reported`, not silently omitted or fabricated.
- Every CV-only factual section (architecture, formulas, algorithms, losses, training, datasets, results, ablation, cost, reproducibility) traces to a source location in the paper; paper-abstract-only inferences are not labeled `fulltext_verified`.
- Performance/efficiency comparisons record task, dataset/split, input resolution, backbone/pretraining, training budget, evaluation protocol and hardware/precision when reported; missing settings are `Not Reported` and block unconditional ranking.

## Knowledge checks

When Knowledge is updated or re-evaluated, run the project's Knowledge validator if one is available and require its documented success result. This skill package does not require a private validator script. If no automated validator is available, perform the checks below with the current agent's available file-reading/search tools and report that automated validation was not run. Inspect:

- Knowledge source links, claim/gap sidecars and statement drift;
- source mismatch, embedded machine metadata, raw key leakage and template/schema compliance;
- evidence counts, identity resolution, duplicate/alias conflicts and relation calibration;
- for CV knowledge pages, `type` is one of the ten frozen page types, optional `cv_category` is one of the 12 schema values or empty, and no template-only field leaked into frontmatter; model/dataset/evolution/problem claims carry scoped conditions and evidence rather than unsupported generality.

Claim-level `fulltext_verified` remains invalid unless the particular claim has the chain Note → declared `03fulltext/...` `fulltext_path` → targeted Fulltext verification. Page-level `evidence_status` uses only `fulltext_verified`, `note_only`, or `mixed`. A failed contract yields `VALIDATION_FAILED`, not success.
