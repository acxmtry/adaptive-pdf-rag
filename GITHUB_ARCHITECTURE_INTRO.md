# Zero-GPU Incremental RAG Document Extraction on Databricks Serverless

**A CPU-native, incremental architecture for reducing repeat parsing, GPU startup
overhead, external document egress, and incompatible PDF-library dependencies in
enterprise RAG ingestion.**

> **Private implementation.** This page publishes architecture notes, design
> trade-offs, and measured Databricks Serverless telemetry. It does not publish
> source code, compiled wheels, document corpora, or customer data.
>
> Enterprise platform teams can request a private shadow-test evaluation in
> their own workspace. See [Private evaluation](#private-evaluation).

![Adaptive PDF RAG on Databricks](./databricks_production_architecture.png)

---

## Why enterprise RAG ingestion becomes expensive

Document ingestion that looks simple in a prototype creates four compounding
problems at production scale:

1. **The repeat-reading tax.** Stateless parsers frequently reprocess an entire
   corpus when a folder re-syncs, a pipeline retries, or chunking changes.
2. **Cold-start and GPU overhead.** Layout models can require large weight
   downloads, GPU capacity, or long initialization windows for event-driven
   micro-batches.
3. **Data perimeter friction.** External parsing services can require sensitive
   PDFs to leave the customer's cloud boundary.
4. **Licensing constraints.** Some popular Python PDF libraries have licenses
   that may be unsuitable for proprietary enterprise distribution or embedding.

The goal is not merely faster parsing. It is a lower-cost, auditable ingestion
system that extracts each useful page once, preserves provenance, and emits only
new or changed evidence.

## Architecture: incremental, CPU-native extraction

`adaptive_pdf_rag` is being developed around four production principles:

### 1. CPU-native extraction

The core extraction path uses a custom C++ wrapper around PDFium, originally
packaged as a precompiled `x86_64` Python wheel. When that build proved
incompatible with the target Databricks Serverless CPU architecture, we added a
native `aarch64` build. The Databricks deployment described here is therefore
validated on the ARM64 wheel; the x86_64 wheel remains available for compatible
x86 CPU targets. Native PDF text and geometry are extracted without requiring a
GPU, a vision model, or an external parsing API.

The native wrapper is intentionally thin: it exposes the PDFium operations
needed by the extraction pipeline while keeping document parsing, rendering, and
native memory handling behind the wheel boundary. The public architecture
repository does not publish the wrapper source, ABI implementation, or binary.

Image-backed or sparse pages can enter an adaptive OCR path. In version 0.2.6,
the fallback trigger is verified directly from the packaged implementation:

```text
native_chars < 50
AND page contains embedded images
AND adaptive_ocr is enabled
```

Explicit deep-OCR mode remains available for visual-heavy documents.

### 2. Architecture-aligned distribution

The project maintains custom prebuilt x86_64 and ARM64 PDFium wheels. The
x86_64 build was the starting point; Databricks Serverless exposed its native
architecture mismatch, which drove creation of the ARM64 build. The production
validation uses the ARM64 wheel so serverless workers do not compile C++ at
runtime or download model weights. The application wheel and OCR dependencies
are installed from a governed Unity Catalog package volume.

### 3. Incremental, digest-aware ingestion

Documents, runs, chunks, and revision pairs carry deterministic identities and
content fingerprints. The deployed pipeline uses idempotent replacement keyed by
the source file and keeps document/version provenance in Delta.

Revision monitoring compares an old and new document using:

- logical document-family inference
- old and new SHA-256 values
- page and table provenance
- structured table rows and numeric values
- prose changes
- deterministic change IDs and confidence scores

The design avoids re-emitting unchanged document evidence and keeps downstream
consumers attributable to source revisions.

### 4. Composable integration

The same extraction and chunk contract supports local evaluation, Databricks
Spark Connect, LangChain-compatible retrieval, and custom embedding backends.
An injected embedding object allows hosted environments to evaluate retrieval
without requiring a local Ollama server.

## End-to-end Databricks workflow

```text
Unity Catalog PDF Volume
  -> Auto Loader / file discovery
  -> digest and idempotency gate
  -> Lakeflow Serverless pipeline
  -> isolated page-range work on CPU workers
  -> native PDFium text and geometry
  -> conditional image-page OCR
  -> deterministic reconstruction
  -> cross-page table stitching
  -> Delta streaming chunks

New revision
  -> logical-family pairing
  -> table/numeric/prose revision diff
  -> evidence-backed Markdown briefing
  -> SQL alert and governed revision tables

Retrieval
  -> BM25 + retrieval-role weighting in production
  -> optional injected vector path
  -> Databricks Genie with source provenance

Every release
  -> corpus regression
  -> paired benchmark
  -> format-sensitivity study
  -> promotion gate
```

For the full topology, see the
[production architecture reconciliation](./databricks_architecture_reconciliation.md).

## Measured Databricks Serverless results

Validated on version **0.2.6**:

| Measure | Result |
| --- | ---: |
| Corpus | 20 PDFs |
| Corpus pages | 336 |
| Streaming RAG chunks | 2,380 |
| Deployed extraction version | 0.2.6 |
| Revision-change records | 10,993 during production backfill |
| Extraction regression | 0 version-normalized content differences across 0.2.2-0.2.6 |
| A/B benchmark | 59/59 adaptive vs 55/59 plain-text baseline |
| Image-only benchmark | 4/4 adaptive vs 1/4 baseline |
| Cold measured revision cycle | approximately 92 seconds |
| 49-page revision pair | extract 27s, diff 59s, write 5s, briefing 0.4s |
| Extracted-page rate for the paired processing test | approximately 1.8 pages/s |

The image-only baseline result is intentionally treated cautiously: the single
baseline pass was identified as external or world-knowledge leakage rather
than evidence recovered from the document.

## Databricks runtime and DBU observations

The production environment reported:

- **Full multi-task job:** approximately 224.7 seconds for an uncached
  installation and monitor run.
- **Warm extraction of two filings / approximately 49 pages:** approximately
  27 seconds.
- **Warm full pair cycle:** approximately 68-76 seconds, including revision
  diff, Delta writes, and briefing generation.
- **Cold incremental update:** approximately 92 seconds, including Serverless
  provisioning and a 25-page filing.
- **25-page incremental run:** approximately 0.10-0.30 DBU.
- **Validation-day total:** 7.09 DBU across 11 pipeline updates.

These are measured observations from this environment, not universal service
guarantees. DBU consumption varies with workload shape, serverless provisioning,
document complexity, regional pricing, OCR use, and job configuration.

## Why incremental processing changes the economics

Stateless ingestion prices and compute are usually proportional to every page
submitted on every run. Incremental extraction is proportional to changed input:

| Dimension | Stateless behavior | Incremental behavior |
| --- | --- | --- |
| Unchanged file | Reparsed | Skipped by digest/run identity |
| Revised filing | Entire document reparsed | Evidence compared by page/table/provenance |
| Chunking/retrieval rerun | Re-emits prior chunks | Reuses governed evidence |
| Vector embedding | Duplicate embeddings are possible | Net-new or changed chunks only |
| Data boundary | May require external service egress | Runs inside the customer's Databricks boundary |
| GPU dependence | May be required for layout models | Not required for extraction, OCR fallback, BM25, or diff |

The companion AI/BI model illustrates a worked enterprise scenario of 55 million
skipped pages, approximately **$827.5K annual savings**, and **840% ROI**.
These values are scenario outputs, not a guarantee and should be recalculated
with the customer's page volume, retry rate, DBU rate, OCR mix, and embedding
costs.

## Why not use LlamaParse or `ai_parse_document`?

LlamaParse and Databricks `ai_parse_document` can be useful for ad-hoc
prototyping, complex visual transcription, or workloads where their operational
model matches the use case. The distinction is architectural rather than a
claim that one parser is universally more accurate.

| Architectural factor | LlamaParse | Databricks `ai_parse_document` | Incremental CPU-native PDFium architecture |
| --- | --- | --- | --- |
| Processing location | External LlamaCloud service | Databricks-managed AI runtime | Databricks Serverless CPU workers or local compatible CPU environments |
| Data movement | Documents are submitted to an external SaaS | Remains within the Databricks perimeter | Remains inside the customer's Databricks boundary |
| Incremental behavior | Depends on application-side orchestration; parsing is normally submitted per request | Application must manage whether a row is submitted again | Digest-aware runs and revision comparison can reuse unchanged evidence |
| Billing shape | Service/API usage | Databricks-managed AI usage | Incremental CPU processing and governed Delta writes |
| Spark integration | REST/API calls and rate limits remain part of the design | Native Databricks runtime integration | Page-range CPU work distributed with Spark Connect or `mapInPandas` |
| Portability | Requires the external API | Databricks-specific interface | Extraction wheel and Python package can be evaluated outside Databricks on compatible CPU architectures |
| GPU dependency | Service-managed, outside the workspace | Depends on the managed AI/runtime configuration | Not required for extraction, adaptive OCR fallback, BM25, or revision diff |

### When the managed parsers can be a better fit

- The document set is small and API economics are acceptable.
- External SaaS egress is permitted.
- A document requires visual-language reasoning beyond deterministic layout
  extraction and OCR.
- A team prefers Databricks-managed parsing over owning native package and
  compatibility governance.

### When the CPU-native incremental path is a better fit

- The corpus is large and repeatedly synchronized.
- The data must remain inside the customer's Databricks boundary.
- Per-request API costs would scale with unchanged pages.
- GPU startup or managed AI runtime overhead is disproportionate to ordinary
  text-layered PDFs.
- The deployment needs traceable page/table provenance and net-new or changed
  evidence.
- The same extraction behavior is needed in Databricks and another compatible
  CPU environment.

This comparison is about deployment and operating characteristics. Accuracy
should always be measured on the customer's document mix with the same
question set, gold evidence, and release gate.

## Evaluation and release controls

The architecture treats benchmark evidence as a release artifact:

### Corpus regression

- fixed document corpus
- per-document chunk-count checks
- version-normalized content comparison
- digest and distinct-ID verification
- deployed-version verification

### Paired retrieval benchmark

- plain-text control and layout-aware treatment
- fixed manifest, model, seed, budget, question set, and judge policy
- source PDF digests and package versions
- warm/cold cache declaration
- JSON and Markdown artifacts

### Judge format-sensitivity study

Version 0.2.6 quantified a common evaluation failure:

- strict grading: **58.3% accuracy**, 10 false rejects
- tolerant normalization: **95.8% accuracy**, one false reject
- false accepts: **0** in the labeled control set

The recommended policy is:

1. Detect abstention.
2. Accept exact deterministic matches.
3. Apply conservative scale, unit, date, and rounding normalization.
4. Use an LLM judge only for remaining semantic disagreements.
5. Report strict, tolerant, and judge outcomes separately.

## Security and licensing posture

The architecture keeps PDF extraction and derived data inside the customer's
Databricks boundary and uses the custom C++ PDFium wrapper rather than a hosted
vision/parsing service. The native PDFium path avoids introducing a Python PDF
library dependency with incompatible strong-copyleft terms into the core
extraction path.

PDFium has permissive project licensing roots. Implementations and redistributed
native binaries should still be reviewed for the exact upstream version,
compiled components, notices, and redistribution obligations. A production
release should include an SBOM and customer-specific legal review rather than
making a blanket license claim.

## Private evaluation

A private evaluation is designed for a customer's own Unity Catalog Volume and
serverless configuration. It can include:

- private ARM64 and x86_64 PDFium wrapper wheels plus the `adaptive_pdf_rag`
  evaluation package
- a side-by-side extraction and chunk-quality study
- DBU and latency telemetry from the customer's `system.billing.usage`
- document/page digest verification
- incremental revision-diff testing
- paired plain/layout retrieval evaluation
- security, dependency, and licensing review artifacts

To request a shadow-test pilot, provide:

1. cloud provider and Databricks region
2. approximate monthly PDF/page volume
3. document mix: native, scanned, mixed, tables, or schematics
4. compliance and deployment constraints
5. whether the primary goal is accuracy, latency, DBU reduction, or all three

Contact:

- **Email:** `[contact-email]`
- **GitHub Discussions:** enable Discussions on the public architecture
  repository and open a private-evaluation thread.

---

## Status

The architecture and benchmark claims on this page reflect the 0.2.6 validation
state. The current public repository is documentation-only; implementation
details, native binaries, production notebooks, internal corpora, credentials,
and trial infrastructure are intentionally not published.
