# Implementation Plan — Porting Selected Athena Patterns to mira-oss

## Objective
Implement the recommended execution order to improve retrieval quality and cost-efficiency while preserving mira-oss memory economics.

## Scope (from recommended order)
1. Embedding cache with atomic writes
2. Delta sync via hash manifest
3. Semantic query cache (thread-safe + atomic persistence)
4. Agentic decomposition/provenance behind feature flag
5. Weighted RRF (conditional; only if benchmarks show fusion gap)

## Principles
- Keep mira’s decay/reinforcement model unchanged.
- Introduce each feature behind flags where possible.
- Ship in independent slices so multiple developers can work in parallel.
- Use measurable gates: quality, latency, and API-call cost.

## Delivery Phases

### Phase 0 — Baseline (required before feature work)
- Capture current metrics: MRR@k, precision@k, p95 latency, API calls/query, cache hit rate (if any), duplicate-indexing rate.
- Freeze benchmark corpus and query set.

### Phase 1 — Cost/infra quick wins
- Ship embedding cache + delta sync.
- Expect immediate reduction in redundant embedding and indexing calls.

### Phase 2 — Retrieval acceleration
- Add semantic query cache with exact + semantic lookup.
- Require thread safety and crash-safe persistence before default enablement.

### Phase 3 — Retrieval quality lift
- Add agentic decomposition/provenance layer behind flag.
- Roll out to staged traffic and compare quality/cost deltas.

### Phase 4 — Fusion optimization (optional)
- Add weighted RRF only if benchmark evidence justifies complexity.

## Team Split (parallelization)
- **Team A (Infra):** embedding cache + delta sync
- **Team B (Retrieval Core):** semantic query cache
- **Team C (Orchestration):** agentic decomposition/provenance
- **Team D (Evaluation):** benchmark harness + dashboards + acceptance gates

## Acceptance Gates per phase
- No regression in correctness tests.
- API-call budget impact within agreed thresholds.
- Latency change documented and accepted.
- Feature flags + rollback path validated.

## Risks and mitigations
- **Race conditions in caches** → locking + atomic file writes + concurrency tests.
- **Call explosion from decomposition** → hard limits on subqueries + staged rollout.
- **Overfitting RRF weights** → train/validation split for query benchmarks.

## Rollback policy
- Each feature flag must support runtime disable.
- Data format changes must include backward-compatible readers.

