# Databricks architecture reconciliation

The production architecture has advanced beyond the original library-level
diagram. This page records the corrections used in the public architecture
without publishing workspace-specific notebook, pipeline, or catalog details.

## Production corrections applied to the new diagram

| Topic | Earlier repository diagram | Verified production architecture |
| --- | --- | --- |
| Ingestion | Notebook-oriented page extraction | Lakeflow serverless pipeline with Auto Loader and streaming Delta |
| Source table | Direct Volume reads | Auto Loader-backed raw file records |
| Live output | Four normalized processing tables | A governed streaming Delta chunk table as the live RAG source |
| Corpus | 16 documents / 1,257 chunks during 0.2.2 validation | 20 documents / 2,380 chunks / 336 pages on 0.2.6 |
| Retrieval | Dense/lexical hybrid could imply a production vector dependency | Production is BM25 plus `retrieval_role`; vector narrative is optional and injected |
| Revision monitoring | Library function and notebook | Scheduled generic detect/extract/compare/brief/alert loop |
| Revision persistence | Notebook-level run and changes | Governed revision-pair and revision-change Delta tables |
| Automation | Manual release examples | Weekly job plus daily SQL alert |
| Evaluation | Benchmark capability | Release gate, A/B reports, format study, and deployment verification |
| Economics | Not represented | AI/BI ROI dashboard and measured revision-ring cost |
| Family inference | Generic API documented | Document families are inferred; no domain family is hardcoded |

## Verification approach

Public production claims are limited to deployed behavior and measured results.
Workspace-specific object IDs, notebook implementation, internal file paths, and
catalog identifiers remain private.

Runtime behavior can be verified from the packaged implementation for:

- `adaptive_ocr_min_chars=50`
- the `< 50 chars` plus embedded-image fallback condition
- lazy optional dependency boundaries
- generic logical-document-family inference

Deployment topology and live counts should be independently verified from the
target workspace during a private evaluation rather than inferred from public
names.

## Deliverable

The presentation PNG is
[`databricks_production_architecture.png`](./databricks_production_architecture.png).
It is designed for portfolio README use, interviews, and architecture review.
