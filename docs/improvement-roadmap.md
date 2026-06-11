# Improvement Roadmap

> Functional / performance / security improvement plan based on a full codebase review.
> Written: 2026-06-10
> Related: [rag-research-roadmap.md](./rag-research-roadmap.md) (RAG methodology track — this doc covers engineering hygiene; the two converge at Phase 5)

## Current Architecture Snapshot

```
controller (15) → service (29) → repository (13) → entity (15)
                  ├─ Ingestion: ExternalJobClient / ExternalActivityClient strategy pattern
                  │             (Wanted, Goyong24, Wevity, AllCon, ThinkContest)
                  ├─ Search:    HybridSearch (pgvector HNSW + tsvector FTS + trigram fallback → RRF)
                  │             → Gemini match scoring
                  ├─ Recommend: daily batch (per-category hybrid search + Gemini)
                  └─ Schedulers: cleanup 05:00 / job ingest 06:00 / activity ingest 07:00 / recommend 08:00 (KST)
```

**What is already healthy** (keep as-is):

- Consistent 4-layer architecture, enforced by constitution
- Client strategy pattern for ingestion sources
- Eval harness separated via JUnit tags (`eval`, `eval-label`) with dedicated Gradle tasks
- Search telemetry persisted per request (latency, hybrid count, Gemini input chars)
- RRF weights / provider selection externalized to config
- Proper indexes in place: HNSW (vector), GIN (tsvector), trigram, deadline
- Multi-stage Dockerfile, non-root runtime user, container-aware JVM flags

---

## Phase 1 — Security & Cost Protection (Critical, ~1 day)

### 1.1 Lock down ingestion/backfill endpoints

- **Where**: `SecurityConfig.kt:48-49`, `JobIngestionController.kt`, `ActivityIngestionController.kt`
- **Problem**: `/api/ingestion/**` and `/api/activity-ingestion/**` are `permitAll`. Anyone can
  trigger `POST /api/ingestion/run` or `/backfill-embeddings`, causing unbounded external-API
  crawling (IP-ban risk) and Gemini embedding spend.
- **Fix**: require an admin credential (e.g., `X-Admin-Key` header checked against an env var, or a
  proper `ROLE_ADMIN` on JWT). Remove the two `permitAll` matchers.
- **Done when**: unauthenticated `POST /api/ingestion/run` returns 401/403; scheduler-driven
  ingestion still works.

### 1.2 Rate-limit anonymous search

- **Where**: `JobSearchService.kt:51-58` (same pattern in `ActivitySearchService`)
- **Problem**: `DAILY_SEARCH_LIMIT` (15/day) applies only when `userId != null`. Search endpoints
  are `permitAll`, so anonymous clients get unlimited Gemini match + embedding calls; varying the
  query bypasses the response cache.
- **Fix** (either):
  - IP-based rate limit for anonymous requests (in-memory bucket is fine for single instance), or
  - Anonymous users get hybrid results only (skip Gemini scoring); AI scoring requires login.
- **Done when**: an anonymous client cannot trigger more than N Gemini calls per hour.

### 1.3 Keep `application-local.yml` out of build artifacts

- **Where**: `src/main/resources/application-local.yml`, `Dockerfile` (`COPY src/main`)
- **Problem**: the file is git-ignored (verified) but lives inside `resources`, so `bootJar`
  packages it and a **local `docker build` bakes DB password / OAuth secret into the image**.
- **Fix**:
  - Add `.dockerignore` with `**/application-local.yml`
  - Add to `build.gradle.kts`: `tasks.bootJar { exclude("application-local.yml") }` (and same for `jar`)
  - Rotate the Railway DB password and Google OAuth client secret if any image was ever built
    locally and pushed.
- **Done when**: `unzip -l build/libs/*.jar | grep local` is empty.

---

## Phase 2 — Connection Pool Survival (Critical, ~0.5–1 day)

### 2.1 Stop holding DB transactions across external HTTP calls

- **Where**: `JobSearchService.kt:34` (`@Transactional fun search`), `ActivitySearchService` (same pattern)
- **Problem**: one transaction spans hybrid search → **Gemini embedding HTTP call** → **Gemini
  match HTTP call (30s read timeout)** → history save. With HikariCP default pool (10), ten
  concurrent searches during a slow Gemini period exhaust the pool and stall every endpoint.
- **Fix**:
  - Remove `@Transactional` from `search()`; repository reads run in their own short transactions.
  - Move `saveSearchHistory(...)` into a separate `@Service` (or self-injected proxy) with its own
    `@Transactional` so the write is a short, independent transaction.
- **Done when**: no transaction is open while `GeminiService` / `EmbeddingService` HTTP calls run
  (verify with `show-sql` + connection-pool metrics or a thread dump under load).

### 2.2 Fix backfill transaction + sleep

- **Where**: `JobIngestionService.kt:57-124` (`@Transactional fun backfillEmbeddings`)
- **Problem**: `@Transactional` wraps the whole backfill, which loads **all** unembedded rows into
  memory and calls `Thread.sleep(30–90s)` for 429 backoff while holding a connection.
- **Fix**:
  - Drop the outer `@Transactional` (per-row updates already go through `EmbeddingUpdater`).
  - Paginate with `Pageable` (e.g., 100 rows per page) instead of `findByEmbeddingIsNull()` loading everything.
- **Done when**: backfill holds no connection during sleeps; memory stays flat regardless of backlog size.

---

## Phase 3 — Ingestion Data Safety (High, ~0.5 day)

### 3.1 Guard full-sync deletion against partial API responses

- **Where**: `JobIngestionService.kt:152-161` (`deleteBySourceNameAndSourceIdNotIn`)
- **Problem**: when a full-sync source returns a partial result (exactly the Wanted `data=null`
  case patched in the current working tree), the NOT-IN delete wipes valid listings. The new
  warning log detects it but does not prevent deletion.
- **Fix**: skip deletion (and log loudly / record in `IngestionRun`) when
  `incomingSourceIds.size < existingSourceIds.size * MIN_SYNC_RATIO` (e.g., 0.5). Make the ratio configurable.
- **Note**: ship in the same PR as the uncommitted Wanted `data=null` fix — they address the same incident.
- **Done when**: a simulated partial fetch (e.g., 10% of existing) deletes nothing and marks the run.

### 3.2 Surface AI-scoring degradation instead of hiding it

- **Where**: `JobSearchService.kt:84-87, 180-182`, `RecommendationBatchWorker.kt:38-44`
- **Problem**: on Gemini failure every result gets `match=0` and the identical fallback reason
  ("AI 분석 결과 관련 공고입니다"), which looks like a broken product. RRF order survives (stable
  sort) but users can't tell scoring was skipped.
- **Fix**: add `aiScored: Boolean` to `JobSearchResponse` / `ActivitySearchResponse`; use a
  distinct fallback reason for "scoring unavailable" vs "no specific reason".
- **Done when**: frontend can distinguish a scored response from a degraded one.

---

## Phase 4 — Search Quality & Latency (High, ~1–2 days)

### 4.1 Fix the trigram fallback (biggest keyword-recall win)

- **Where**: `HybridSearchService.kt:64-69` (same in `ActivityHybridSearchService`)
- **Problem**: the fallback builds **one** ILIKE pattern from the entire concatenated
  tags + query (`%백엔드 Java 신입%`), so multi-term searches almost never match. Also
  `to_tsquery('simple', ...)` has no Korean morphological analysis ("개발자" ≠ "개발자를"),
  making the fallback path common.
- **Fix**: tokenize and OR the terms (`title ILIKE ANY(...)` or per-term predicates), order by
  `GREATEST(similarity(title, :q), similarity(description, :q))` to exploit the existing trigram
  GIN indexes.
- **Longer term**: evaluate Korean-aware tokenization (pg_bigm / mecab-based textsearch_ko) via the
  eval harness; coordinate with the Solar embedding A/B in the RAG roadmap.
- **Done when**: eval harness shows recall improvement on multi-tag queries (run `evalTest` before/after).

### 4.2 Remove per-search full-table `count()`

- **Where**: `JobSearchService.kt:63`
- **Problem**: `jobListingRepository.count()` is a sequential scan on every search; it also counts
  expired listings, so the number shown is wrong anyway.
- **Fix**: cache the count for ~5 min (reuse `SearchCacheService`) or use `pg_class.reltuples`
  approximation; count only non-expired if the product wants accuracy.

### 4.3 Share the response cache across users

- **Where**: `JobSearchService.kt:44`, `SearchCacheService.buildKey`
- **Problem**: `JobSearchResponse` is user-independent, but the cache key includes `userId`, so the
  same popular query re-runs Gemini per user.
- **Fix**: drop `userId` from the key. Do this **after** Phase 1.2 so anonymous abuse is already
  rate-limited (today the per-user key is an accidental abuse mitigation).

### 4.4 Scheduler thread pool

- **Where**: schedulers + `RecommendationBatchService.kt:49` (`Thread.sleep(1000)` per category),
  `SearchCacheService.kt:33` (eviction every 60s)
- **Problem**: Spring's default scheduler is single-threaded; long ingestion/recommendation runs
  delay every other scheduled task.
- **Fix**: `spring.task.scheduling.pool.size: 4` in `application.yml`. One line.

---

## Phase 5 — Operational Hardening (Medium, ongoing)

| Item | Where | Fix |
|------|-------|-----|
| API key in URL query string | `GeminiService.kt:87`, `EmbeddingService.kt:104` | Send via `x-goog-api-key` header; keys in URLs leak through error logs/proxies |
| No HTTP connection pooling | `SimpleClientHttpRequestFactory` in both Gemini services | Switch to `JdkClientHttpRequestFactory` (JDK HttpClient) when traffic grows |
| `ddl-auto: update` + `continue-on-error: true` in prod | `application-prod.yml` | Adopt Flyway; convert `schema.sql` DO-block patches into versioned migrations. Biggest mid-term stability win |
| Missing composite index | `search_histories (user_id, searched_at)` | Supports the per-search daily-limit count query |
| `parseDeadline` ISO-only | `JobIngestionService.kt:220-228` | Handle Korean formats ("2026년 6월 30일", "상시채용", "D-7") or at least count fallbacks in `IngestionRun` |
| `ChatService` is a stub | `ChatService.kt:48` (TODO) | Wire to Gemini or disable the endpoints until ready |
| pgvector untestable on H2 | `src/test` | Add Testcontainers (`pgvector/pgvector` image) integration tests for the native repository queries |
| Metrics | actuator exposes health only | Expose micrometer metrics (search latency, Gemini chars, pool usage) — synergizes with the eval harness |

`UpstageGroundednessService` wiring is intentionally **not** listed here — it is Phase 1 of
[rag-research-roadmap.md](./rag-research-roadmap.md) and should proceed there.

---

## Execution Order (TL;DR)

| # | Task | Effort | Why first |
|---|------|--------|-----------|
| 1 | 1.1 + 1.2 endpoint auth & anon rate limit | 0.5–1d | Open cost/abuse hole |
| 2 | 2.1 + 2.2 transaction/HTTP separation | 0.5–1d | Pool-exhaustion outage risk |
| 3 | 1.3 `.dockerignore` + bootJar exclude (+ rotation) | 10 min | Secret-leak prevention, prior incident |
| 4 | 3.1 full-sync delete guard | 0.5d | Same PR as the in-flight Wanted `data=null` fix |
| 5 | 4.1 trigram fallback tokenization | 0.5–1d | Largest search-recall win; validate with `evalTest` |
| 6 | 3.2 / 4.2 / 4.3 / 4.4 | ~1d total | Quality + latency cleanups |
| 7 | Phase 5 items, Flyway first | ongoing | Then merge into RAG roadmap Phase 1 (Groundedness, Solar A/B) |

Each numbered item should be its own PR with before/after verification noted in the description.
