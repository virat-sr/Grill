# FastAPI — Hard

> Production architecture, AI backend patterns, distributed systems, and security — what breaks at scale in real AI-powered services.

---

## FA-H1 · The Streaming Endpoint That Ate All the RAM

**Concept:** Streaming LLM responses with back-pressure handling

<details>
<summary>📋 Scenario</summary>

SSE endpoint streams GPT-4 responses via `StreamingResponse` + async generator. Under load, slow mobile clients cause memory: 500MB → 8GB. Tokens buffer in memory faster than clients consume. Pod gets OOM-killed.

</details>

**Ask:** How do you redesign the streaming pipeline to handle back-pressure?

<details>
<summary>✅ Expected Signals</summary>

- Bounded `asyncio.Queue(maxsize=N)` between LLM producer and SSE consumer
- Producer blocks (or drops) when queue is full
- Check `Request.is_disconnected()` periodically → cancel upstream LLM call (stop paying for tokens nobody reads)
- Per-client timeout: can't keep up for 30s → close
- Batch 5-10 tokens per SSE event to reduce per-message overhead

</details>

<details>
<summary>🔗 Follow-up</summary>

- `asyncio.Queue` vs `anyio.create_memory_object_stream`
- Starlette disconnect detection internals
- Cost of orphaned LLM calls that complete after client disconnect

</details>

---

## FA-H2 · Tenant A Sees Tenant B's Documents

**Concept:** Multi-tenant data isolation (RLS, schema-per-tenant)

<details>
<summary>📋 Scenario</summary>

SaaS RAG platform: all tenants' embeddings in one pgvector table with `tenant_id`. Developer adds a search endpoint and forgets `WHERE tenant_id = :id`. Tenant A sees Tenant B's confidential legal docs. Ships unnoticed for 2 weeks.

</details>

**Ask:** Design defense-in-depth so a single developer's omission can never leak cross-tenant data.

<details>
<summary>✅ Expected Signals</summary>

- **Postgres Row-Level Security (RLS):** policies keyed on session variable (`SET app.current_tenant = '...'`), set in a FastAPI dependency before any query
- Even if app code omits `WHERE tenant_id`, the **DB enforces it**
- `tenant_id` from verified JWT, **never** from request body
- Integration test: connect as tenant A, assert zero rows from tenant B
- For high-security: schema-per-tenant or separate databases
- Audit log any RLS policy exceptions

</details>

<details>
<summary>🔗 Follow-up</summary>

- RLS performance with pgvector HNSW indexes
- Postgres `SET LOCAL` in transactions
- Schema-per-tenant connection pooling with PgBouncer
- GDPR data residency per tenant

</details>

---

## FA-H3 · The Migration That Locked the Table for 4 Minutes

**Concept:** Zero-downtime schema migrations on live high-traffic tables

<details>
<summary>📋 Scenario</summary>

`conversations` table: 200M rows. Alembic migration adds `model_version VARCHAR NOT NULL DEFAULT 'gpt-4'`. Staging: 200ms. Production: 4-minute `ACCESS EXCLUSIVE` lock → all API requests queue → health checks fail → pod killed → cascading restart.

</details>

**Ask:** How do you perform this migration with zero downtime?

<details>
<summary>✅ Expected Signals</summary>

| Step | Action |
|------|--------|
| 1 | `ADD COLUMN model_version VARCHAR DEFAULT 'gpt-4'` without `NOT NULL` — **instant** |
| 2 | Deploy app code that handles NULL |
| 3 | Backfill in batches: `UPDATE ... WHERE id BETWEEN x AND y AND model_version IS NULL` with `pg_sleep` between batches |
| 4 | Add `NOT NULL` using `NOT VALID` then `VALIDATE CONSTRAINT` (takes only `SHARE UPDATE EXCLUSIVE` lock) |

**Trap:** combining `NOT NULL + DEFAULT` on 200M rows in one statement

</details>

<details>
<summary>🔗 Follow-up</summary>

- `pg_repack` for table bloat after mass updates
- `CREATE INDEX CONCURRENTLY`
- Alembic `op.execute()` for raw SQL
- Blue-green deployment for schema changes

</details>

---

## FA-H4 · Rolling Deploy Kills 15 AI Requests

**Concept:** Graceful shutdown with in-flight requests (SIGTERM, Kubernetes)

<details>
<summary>📋 Scenario</summary>

SIGTERM during rolling deploy. 15 LLM requests in-flight (10-30s each). Uvicorn shuts down immediately → broken partial responses. Load balancer keeps routing for 5 more seconds.

</details>

**Ask:** Implement graceful shutdown end-to-end.

<details>
<summary>✅ Expected Signals</summary>

| Layer | Config |
|-------|--------|
| K8s `preStop` hook | `sleep 5` — LB de-registers before SIGTERM |
| `terminationGracePeriodSeconds` | `60` — allow in-flight requests to complete |
| Uvicorn | `--timeout-graceful-shutdown 55` |
| Readiness probe | Returns 503 once draining starts |
| App code | Cancel requests exceeding remaining grace budget |

- Log incomplete requests for client-side retry

</details>

<details>
<summary>🔗 Follow-up</summary>

- Uvicorn vs Gunicorn graceful shutdown differences
- `signal.signal(SIGTERM)` in async context
- Connection draining in AWS ALB vs Nginx Ingress
- WebSocket shutdown coordination

</details>

---

## FA-H5 · One Tenant Burns Everyone's Rate Limit

**Concept:** Distributed rate limiting across multiple pods

<details>
<summary>📋 Scenario</summary>

50 tenants, shared OpenAI org. Tenant A fires 10K burst → exhausts upstream limit. All tenants get 429s. Each pod has in-memory limiter, but 8 pods → tenant round-robins and exceeds 8×.

</details>

**Ask:** Design fair multi-tenant rate limiting across pods.

<details>
<summary>✅ Expected Signals</summary>

- **Centralized counter in Redis:** sliding window or token bucket per tenant
- `MULTI/EXEC` or Lua script for atomic increment + TTL
- FastAPI middleware or dependency → 429 with `Retry-After` if over budget
- Tiered limits: free = 100 req/min, pro = 1000, enterprise = custom
- **Global limit** across all tenants as safety net for upstream budget
- `slowapi` is single-node — Redis-backed required for multi-pod

</details>

<details>
<summary>🔗 Follow-up</summary>

- Token bucket vs sliding window vs fixed window trade-offs
- Redis Cluster for HA rate limiting
- Cost attribution per tenant
- Priority queuing for paid tiers
- Circuit breaker when upstream is saturated

</details>

---

## FA-H6 · Double-Charged for an AI Report

**Concept:** Idempotent payment + AI workflow

<details>
<summary>📋 Scenario</summary>

"Generate AI Report — $5": charges Stripe → calls LLM → saves report. Request times out after Stripe succeeds but before LLM finishes. User retries → charged $10, no report.

</details>

**Ask:** Design the idempotent flow from client to database.

<details>
<summary>✅ Expected Signals</summary>

**State machine:** `pending → paid → generating → completed | failed`

1. Client generates **idempotency key** (UUID) in header
2. Server checks `jobs` table: existing key + `completed` → return cached result; `pending` → 409
3. New key: insert `pending`, charge Stripe with **same idempotency key** (Stripe supports this natively)
4. Trigger LLM job → on completion → `completed`
5. On failure → `failed` + refund
6. Sweeper process marks stale `pending` as `failed` after timeout

</details>

<details>
<summary>🔗 Follow-up</summary>

- Stripe idempotency key behavior
- Transactional outbox pattern
- Two-phase commit vs saga
- Compensating transactions for refunds

</details>

---

