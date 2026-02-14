# Memory Management Comparison: mira-OSS vs Athena-Public

> **Date**: 2026-02-12  
> **Method**: Athena side is based on direct repository inspection. mira-OSS side is based on the prior-chat summary provided by user (not re-validated in this repo).

---

## 1) Athena memory management profile (evidence-backed)

### A. Storage model: persistent file memory + vector index

Athena uses a dual memory substrate:

1. **Filesystem as canonical long-term memory** (session logs, protocols, case studies, profiles in Markdown)
2. **Supabase/pgvector as semantic access layer** for fast retrieval

This is explicit in architecture and retrieval docs and reinforced by sync/index code.

### B. Write path and lifecycle

Athena’s memory lifecycle is operationally organized around `/start` and `/end`:

- `/start` creates a new session log and primes semantic memory connectivity.
- During work, checkpoints are appended to session logs.
- `/end` closes the session and optionally triggers semantic sync.

Semantic indexing is performed by `athena.memory.sync`:

- Reads Markdown sources
- Computes file hash
- Skips unchanged files via a manifest (`.agent/state/sync_manifest.json`)
- Generates embeddings
- Upserts rows into table-specific Supabase collections keyed primarily by `file_path`

### C. Retrieval path

Athena retrieval is **hybrid and parallel**, but not BM25-based in the current implementation:

- Canonical keyword line matching
- Tag-index grep lookup
- Vector retrieval over multiple collections via Supabase RPCs
- Optional GraphRAG subprocess retrieval
- SQLite and filename fallback collectors

Results are fused via **Weighted RRF**, with per-source weights (e.g., canonical, protocol, case_study, graphrag, etc.), then optionally reranked by a cross-encoder.

### D. Reinforcement/update signals

Athena currently reinforces memory primarily through:

- Session/log accumulation over time
- Re-indexing content on file changes (hash manifest)
- Retrieval ranking constants and optional reranker inference

What is *not* present in inspected Athena code:

- No explicit memory-decay formula
- No access-count/mention-count feedback loop written back to memory records
- No explicit importance score evolution based on graph centrality/use frequency

### E. Durability and performance controls

Observed controls include:

- Thread-local Supabase clients to avoid parallel connection-state corruption
- Persistent local embedding cache (`.agent/state/embedding_cache.json`) with atomic swap writes
- Parallel collection and parallel sync
- Search cache with exact and semantic hits (embedding-based)

---

## 2) Side-by-side comparison (mira profile from prior summary)

| Dimension | mira-OSS (from prior summary) | Athena-Public (repo-inspected) |
| --- | --- | --- |
| Core memory philosophy | “Earn Their Keep”: memories decay unless reinforced; separate non-decaying doc memory | Persistent markdown-first memory + vector index; no explicit decay policy in inspected code/docs |
| Importance scoring | Explicit SQL importance formula integrating expiration, access decay, links, mention counts, recency | Weighted RRF for retrieval fusion; thresholds and reranker scores, but no persistent per-memory importance evolution model |
| Decay behavior | Activity-day semantics + expiration trailoff | No built-in decay/forgetting mechanism observed |
| Retrieval stack | Hybrid vector + BM25 rerank, oversampling, graph expansion | Triple-path retrieval (vector + tag + keyword), optional GraphRAG, weighted RRF, optional cross-encoder rerank |
| Memory graph role | First-class linked memory traversal | GraphRAG exists, but primarily as an optional retrieval source, not as central per-memory reinforcement graph dynamics |
| Closed-loop reinforcement | Retrieval side-effects update access stats | No direct retrieval-side writeback of access statistics observed |
| Consolidation/refinement | Dedicated LT memory refinement/consolidation pipeline | Sync pipeline and lifecycle workflows exist; no explicit long-term consolidation scorer/refiner pipeline in inspected `src/athena/memory` |
| Processing split | Real-time vs heavier memory processing clearly separated | Practical split exists (search vs sync/index jobs), but less formalized around scored memory lifecycle transitions |

---

## 3) Practical conclusion

Athena is strongest in:

- **Sovereign persistence** (Markdown as source of truth)
- **Operational reliability** (`/start`-`/end` lifecycle + sync manifest + parallel retrieval)
- **Broad-context retrieval robustness** (triple-path + RRF + rerank)

mira (per the provided summary) appears stronger in:

- **Explicit long-term memory governance** (importance scoring, decay, reinforcement signals)
- **Closed-loop adaptive memory economics** (usage-driven survival)

So the difference is less “which is better” and more:

- **Athena** = robust persistence OS + retrieval fabric
- **mira** = explicit memory-economy engine with lifecycle math

---

## 4) If you want Athena to match mira-style memory economics

High-leverage additions for Athena:

1. Add a per-record `importance_score` model (materialized column or view).
2. Track retrieval-side usage telemetry (`access_count`, `last_accessed_at`, `query_match_count`).
3. Introduce optional decay/retention policy (activity-day aware) with protected classes (canonical/profile/system docs).
4. Add asynchronous consolidation jobs (compress redundant session facts into canonical memory).
5. Use graph/link features (GraphRAG/entity links) as reinforcement signals in ranking/retention.


---

## 5) Workstream A — Port Athena-style agentic decomposition + provenance into mira

### Goal

Improve complex-query recall and explainability by layering decomposition/provenance on top of mira’s existing retrieval stack.

### Why this pattern is compatible

Athena’s `agentic_search` is retrieval-orchestration logic (decompose → parallel retrieve → validate → provenance), not a replacement for the underlying retriever. In practice, this can sit above mira’s hybrid retriever and feed it better sub-queries.

### Minimal implementation plan

1. **Planner (deterministic)**: split multi-intent queries into 2–4 sub-queries.
2. **Retriever fan-out**: run mira retrieval per sub-query in parallel.
3. **Merger + dedupe**: keep best-scored hits and boost multi-subquery co-occurrence.
4. **Provenance envelope**: attach `found_by_subqueries`, `multi_source`, and optional `validation_score`.
5. **Fallback guardrail**: always include original query as sub-query for recall.

### Suggested telemetry

- `subquery_count`
- `result_overlap_ratio`
- `hit_rate_by_subquery`
- `final_result_diversity`

### API-call impact

- **Embedding/search calls**: usually **increase** for complex queries (N sub-queries).
- **Answer quality impact**: often better first-pass relevance and fewer user retries.
- **Net effect**: modest call increase can be offset by lower repeated-turn search churn.

---

## 6) Workstream B — Add asynchronous consolidation (mira-style memory economics)

### Goal

Reduce memory redundancy while preserving salient facts by compressing repeated/overlapping session facts into durable canonical memory artifacts.

### Trigger strategy (to control cost)

Run consolidation only when one of these is true:

- Redundancy threshold crossed (e.g., many near-duplicate notes in a time window)
- Topic burst detected (same entity/theme touched repeatedly)
- Off-peak scheduled batch window

### Pipeline outline

1. **Candidate selection**: cluster similar session snippets.
2. **Consolidation pass**: summarize into canonical fact blocks.
3. **Conflict check**: compare against existing canonical memory.
4. **Writeback**: store consolidated artifact with lineage to source snippets.
5. **Re-index**: sync only changed artifacts (hash-manifest preserves delta behavior).

### API-call impact

- **Short term**: typically **increases** calls (extra summarization + embedding).
- **Medium/long term**: can **reduce** total calls if it lowers retrieval noise and repeated re-query loops.
- **Cost-safe design**: cap consolidations/day, cap tokens/consolidation, and skip low-yield clusters.

### Recommended budget controls

- Daily consolidation call budget
- Per-run max clusters processed
- Minimum novelty threshold before writing consolidated memory
- Backoff when retrieval quality metrics are already stable

---

## 7) Combined rollout (recommended)

Implement both as staged experiments:

- **Phase 1 (2 weeks)**: agentic decomposition/provenance only; measure relevance lift vs added calls.
- **Phase 2 (2 weeks)**: add consolidation in off-peak batches with strict budgets.
- **Phase 3**: tune using shared KPI dashboard.

### KPI set

- Retrieval quality: MRR@k / precision@k
- Cost: API calls per user turn, calls per successful answer
- Efficiency: repeated-query rate, follow-up clarification rate
- Memory health: duplication ratio, stale-fact incidence

**Expected outcome**: decomposition improves front-door retrieval quality; consolidation improves backend memory hygiene. Together they tend to improve answer quality while keeping call growth bounded by policy.
