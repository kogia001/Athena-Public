# Detailed Implementation Tasks and Test Plan

This document provides a developer-parallel task breakdown following the recommended order.

---

## Task 0 — Baseline & Harness (Owner: Team D)

### Deliverables
- Stable benchmark corpus and query set checked into repo.
- Metrics pipeline that reports:
  - MRR@k, precision@k
  - p95 retrieval latency
  - API calls per query
  - cache hit rates
  - indexing skip ratio

### Step-by-step
1. Identify current benchmark entry points in mira-oss and lock dataset version.
2. Add a script/target to run all retrieval benchmarks with machine-readable output (JSON).
3. Add a comparison script that diffs candidate vs baseline metrics.
4. Document pass/fail thresholds used by all feature tasks.

### Tests
- Unit: metrics parser correctness.
- Integration: benchmark command produces deterministic JSON schema.
- Regression: repeated benchmark runs on same revision stay within tolerance.

---

## Task 1 — Embedding Cache with Atomic Writes (Owner: Team A)

### Deliverables
- Persistent embedding cache utility with:
  - key hashing
  - in-memory lock
  - atomic disk writes (`tempfile` + replace)
  - configurable max size/TTL (if desired)

### Step-by-step
1. Add a cache module in mira retrieval/embedding layer.
2. Insert cache lookup before external embedding API call.
3. Insert cache set after successful API response.
4. Ensure initialization happens once per process and is safe under concurrency.
5. Add observability counters: hit, miss, write, write-fail.

### Tests
- Unit: cache get/set roundtrip.
- Unit: hash stability for equivalent normalized text.
- Unit: atomic-write behavior (no partial file on interruption simulation).
- Concurrency: parallel readers/writers do not corrupt cache file.
- Integration: repeated same embedding request triggers one upstream API call.

### Exit criteria
- Embedding API calls reduced on repeated workloads.
- No corruption in stress test.

---

## Task 2 — Delta Sync via Hash Manifest (Owner: Team A)

### Deliverables
- Sync manifest file storing file hash by relative path.
- Indexer skips unchanged files and processes changed/new files.

### Step-by-step
1. Add manifest load/save helpers.
2. Compute content hash before indexing each source doc.
3. Skip unchanged docs; index changed/new docs.
4. Update manifest only after successful index write.
5. Add periodic manifest compaction/cleanup for deleted files.

### Tests
- Unit: unchanged files are skipped.
- Unit: changed files are re-indexed.
- Unit: failed index write does not advance manifest hash.
- Integration: large repo re-sync processes only edited files.

### Exit criteria
- Skip ratio increases significantly on incremental sync runs.
- No stale index entries from failed writes.

---

## Task 3 — Semantic Query Cache (thread-safe + atomic) (Owner: Team B)

### Deliverables
- Query cache supporting:
  - exact lookup (normalized hash)
  - semantic lookup (cosine threshold)
  - TTL expiry
  - LRU eviction
  - thread-safe access
  - atomic persistence

### Step-by-step
1. Implement cache data model (`value`, `timestamp`, `hits`, optional embedding).
2. Add exact key path for normalized query hash.
3. Add semantic lookup path with configurable threshold.
4. Add lock coverage for all read/write/move/evict operations.
5. Persist cache atomically; add load-time expiry filtering.
6. Integrate into retrieval entrypoint before full pipeline execution.

### Tests
- Unit: exact hit/miss and TTL expiry.
- Unit: semantic threshold behavior (above/below boundary).
- Unit: LRU eviction at max size.
- Concurrency: parallel gets/sets preserve consistency.
- Integration: semantically equivalent query avoids full retrieval path.

### Exit criteria
- Cache hit rate measurable and stable.
- No race-condition failures under concurrent load test.

---

## Task 4 — Agentic Decomposition + Provenance (flagged) (Owner: Team C)

### Deliverables
- Feature-flagged query orchestration layer:
  - deterministic decomposition into subqueries
  - parallel retrieval fan-out
  - merge + dedupe + optional validation
  - provenance metadata (`found_by_subqueries`, `multi_source`)

### Step-by-step
1. Add decomposition module with configurable max subqueries.
2. Guarantee original query is always included as fallback.
3. Execute subqueries in parallel using existing retrieval API.
4. Merge and dedupe by stable document id.
5. Attach provenance fields to final results.
6. Add hard limits: max subqueries, timeout, max candidate pool.
7. Gate behind runtime feature flag and staged rollout percentage.

### Tests
- Unit: decomposition rules for conjunction, compare, multi-question patterns.
- Unit: dedupe logic and multi-source boost/provenance.
- Integration: flagged-off path is bit-for-bit current behavior.
- Integration: flagged-on path improves benchmark quality on multi-intent queries.
- Cost test: API calls/query stay within configured budget guardrail.

### Exit criteria
- Quality lift on complex queries with acceptable cost increase.
- No regressions when flag disabled.

---

## Task 5 — Weighted RRF (conditional) (Owner: Team B + D)

### Deliverables
- Optional weighted RRF fusion implementation with source-level weights.
- Diagnostics showing per-source contribution per result.

### Step-by-step
1. Implement weighted RRF in a separate fusion module.
2. Define initial source weights from prior reliability studies.
3. Add score attribution payload for debugging/analysis.
4. Benchmark against current fusion on validation corpus.
5. Enable only if acceptance thresholds are met.

### Tests
- Unit: deterministic ranking for fixed inputs.
- Unit: attribution values sum/track expected contribution behavior.
- Integration: no regression in latency beyond allowed budget.
- Benchmark gate: enable only with statistically meaningful quality gain.

### Exit criteria
- Demonstrated retrieval quality improvement vs baseline fusion.

---

## Cross-task coordination checklist
- Shared config/flags file with owner + defaults.
- Common telemetry schema (cache, indexing, retrieval, calls).
- Weekly integration branch cut to catch interaction bugs early.
- Final hardening sprint: documentation, rollback drills, and runbooks.

## Suggested implementation order (calendar)
1. Week 1: Task 0 + Task 1
2. Week 2: Task 2 + Task 3
3. Week 3: Task 4 (flagged rollout)
4. Week 4: Task 5 decision + hardening

