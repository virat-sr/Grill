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

