# FastAPI — Medium

> Production FastAPI patterns tested through scaling problems, security decisions, and real-time features.

---

## FA-M1 · The Session That Leaked Across Requests

**Concept:** SQLAlchemy async session management

<details>
<summary>📋 Scenario</summary>

Single global `AsyncSession` created at startup. Under concurrent load, users see each other's data. Occasionally crashes: `InvalidRequestError: This session is in an invalid transaction state`.

</details>

**Ask:** Why is a shared session dangerous? How do you structure session lifecycle?

<details>
<summary>✅ Expected Signals</summary>

- Sessions are **NOT** thread/task-safe — concurrent `await`s interleave queries on the same connection
- **Fix:**
  ```python
  async def get_db():
      async with async_session() as session:
          yield session
  ```
- Session scoped to request lifecycle, cleaned up automatically via `Depends()`
- `expire_on_commit=False` needed when accessing ORM objects after commit in same request

</details>

<details>
<summary>🔗 Follow-up</summary>

- `async_scoped_session` pitfalls
- Nested transactions (`begin_nested`)
- Session `flush` vs `commit` semantics in async context

</details>

---

## FA-M2 · The Background Job That Vanished

**Concept:** Background tasks — `BackgroundTasks` vs Celery

<details>
<summary>📋 Scenario</summary>

`/send-report` uses `BackgroundTasks` to generate and email a PDF. In production, Kubernetes rolls a deploy mid-generation → user never receives the report. No error, no retry.

</details>

**Ask:** Why did the job vanish? When `BackgroundTasks` vs external queue?

<details>
<summary>✅ Expected Signals</summary>

| | `BackgroundTasks` | Celery/ARQ/Dramatiq |
|---|---|---|
| Persistence | ❌ In-process, dies with server | ✅ Persistent broker |
| Retry | ❌ | ✅ |
| Visibility | ❌ | ✅ (dashboard, logs) |
| **Use for** | Fire-and-forget (logging, cache warming) | Must-complete (emails, reports, payments) |

</details>

<details>
<summary>🔗 Follow-up</summary>

- `acks_late` for at-least-once delivery
- Dead-letter queues for poison tasks
- Task idempotency
- Celery vs ARQ for async-native FastAPI

</details>

---

## FA-M3 · The Slow Endpoint Nobody Could Debug

**Concept:** Custom middleware for logging and timing

<details>
<summary>📋 Scenario</summary>

Intermittent slowness on random endpoints. No request-level timing data — logging only captures errors, not latency.

</details>

**Ask:** Add request timing and structured logging without modifying every endpoint.

<details>
<summary>✅ Expected Signals</summary>

```python
@app.middleware("http")
async def timing_middleware(request, call_next):
    start = time.perf_counter()
    request_id = request.headers.get("X-Request-ID", str(uuid4()))
    response = await call_next(request)
    duration = time.perf_counter() - start
    logger.info("request", method=request.method, path=request.url.path,
                status=response.status_code, duration_ms=round(duration * 1000))
    response.headers["X-Process-Time"] = str(duration)
    return response
```

- `BaseHTTPMiddleware` has body-consumption caveat — raw ASGI middleware is safer for streaming

</details>

<details>
<summary>🔗 Follow-up</summary>

- ASGI vs Starlette `BaseHTTPMiddleware` trade-offs
- OpenTelemetry integration
- Structured logging with `structlog`
- Correlation IDs across microservices

</details>

---

## FA-M4 · The Token That Never Expired

**Concept:** OAuth2 with JWT authentication and `Security` dependencies

<details>
<summary>📋 Scenario</summary>

Security audit finds:
1. No token revocation — leaked token works until expiry
2. Refresh endpoint doesn't check if user was deactivated
3. `/admin` endpoints use same `Depends(get_current_user)` as regular endpoints — no role check

</details>

**Ask:** Redesign the auth layer to fix all three issues.

<details>
<summary>✅ Expected Signals</summary>

| Issue | Fix |
|-------|-----|
| No revocation | Short-lived access tokens + Redis blocklist, or `token_version` in JWT bumped on logout |
| Stale refresh | Re-validate user status from DB before issuing new tokens |
| No role check | Chain: `get_current_admin = Depends(get_current_user)` + check `user.role == "admin"` → 403 |

- Use `Security(oauth2_scheme, scopes=["admin"])` for OpenAPI documentation

</details>

<details>
<summary>🔗 Follow-up</summary>

- `httpOnly` cookie vs header token storage
- CSRF with cookie-based JWT
- `python-jose` vs `PyJWT`
- OAuth2 scopes in FastAPI

</details>

---

## FA-M5 · The API That Charged Tenant B for Tenant A's Usage

**Concept:** Rate limiting per tenant

<details>
<summary>📋 Scenario</summary>

Multi-tenant AI API. Tenant A fires 10K burst → exhausts shared rate limit. Tenant B gets 429s for 30 minutes. Billing is correct, but SLA is violated.

</details>

**Ask:** Design per-tenant rate limiting in FastAPI.

<details>
<summary>✅ Expected Signals</summary>

- Middleware or dependency: extract `tenant_id` from JWT/API key → check Redis counter (sliding window or token bucket per tenant)
- Return `429` with `Retry-After` header
- Separate limits per tier: free (100 req/min), pro (1000)
- Don't rate-limit at reverse proxy alone — it doesn't know tenant context
- Per-tenant limit should be **lower** than provider's total

</details>

<details>
<summary>🔗 Follow-up</summary>

- Token bucket vs sliding window algorithms
- Redis Lua scripts for atomic rate limiting
- Cost-based limits (tokens consumed, not just requests)
- Burst allowance

</details>

---

## FA-M6 · The Chat That Silently Disconnected

**Concept:** WebSocket endpoints

<details>
<summary>📋 Scenario</summary>

AI chat via WebSockets. Users report messages "going into a void." Server WebSocket closed (client went to sleep), but client `onclose` never fired — TCP connection is half-open.

</details>

**Ask:** How do you detect and handle stale WebSocket connections?

<details>
<summary>✅ Expected Signals</summary>

- **Server-side heartbeat:** send ping every N seconds, no pong within timeout → close
- `try/except WebSocketDisconnect` around the receive loop
- **Client-side:** reconnect with exponential backoff on `onclose`/`onerror`
- TCP keepalive alone isn't sufficient — minute-scale intervals

</details>

<details>
<summary>🔗 Follow-up</summary>

- WebSocket authentication (token in query param vs first message)
- Scaling across instances (Redis pub/sub)
- `ConnectionManager` pattern for broadcasting
- Load balancer sticky sessions

</details>

---

## FA-M7 · The Stream That Ate All the RAM

**Concept:** Streaming responses — SSE / `StreamingResponse`

<details>
<summary>📋 Scenario</summary>

`/ai/chat` streams LLM tokens via `StreamingResponse`. 200 concurrent streams → 8GB memory. Async generators produce faster than slow clients consume → unbounded buffering.

</details>

**Ask:** How do you add back-pressure to a streaming endpoint?

<details>
<summary>✅ Expected Signals</summary>

- Bounded `asyncio.Queue(maxsize=N)` between producer and response generator
- Producer blocks when queue is full → natural back-pressure
- Check `await request.is_disconnected()` to cancel upstream work when client leaves
- `Content-Type: text/event-stream` for SSE with proper `data:` framing
- Consider per-connection memory budget and max response length

</details>

<details>
<summary>🔗 Follow-up</summary>

- SSE vs WebSocket for streaming AI responses
- `disconnect` event detection timing
- `StreamingResponse` with `media_type`
- Client-side `EventSource` reconnection behavior

</details>

---

## FA-M8 · The Test That Hit Production

**Concept:** Testing with `TestClient` and `httpx.AsyncClient`

<details>
<summary>📋 Scenario</summary>

Pytest runs → production database now has 50 test users. `TestClient` made real calls because nobody overrode the dependencies.

</details>

**Ask:** How do you structure FastAPI tests for guaranteed isolation?

<details>
<summary>✅ Expected Signals</summary>

```python
app.dependency_overrides[get_db] = override_get_db
```

| Client | Type | Runs on |
|--------|------|---------|
| `TestClient` | Sync | Uses `requests` underneath |
| `httpx.AsyncClient(transport=ASGITransport(app=app))` | Async | No real server |

- Fixture sets overrides before tests, clears after
- Test DB: use transactions that roll back after each test, or separate database

</details>

<details>
<summary>🔗 Follow-up</summary>

- `conftest.py` fixture patterns
- `pytest-asyncio` for async test functions
- `factory-boy` for test data
- `testcontainers` for real Postgres in CI

</details>

---

## FA-M9 · The Pool That Ran Dry at 3 AM

**Concept:** Database connection pool management

<details>
<summary>📋 Scenario</summary>

App fine during the day (50 req/s). 3 AM batch job → `TimeoutError: QueuePool limit of 20 overflow 10 reached`. Batch holds long-running transactions (30s each) while web traffic continues.

</details>

**Ask:** How do you prevent batch jobs from starving the web pool?

<details>
<summary>✅ Expected Signals</summary>

- **Separate pools:** web endpoints use one pool, batch uses a different engine/pool
- `pool_timeout=5` so web requests fail fast instead of queueing
- `pool_pre_ping=True` for stale connection detection
- Batch should run in a **dedicated worker process**, not inside the web server
- Monitor pool usage with SQLAlchemy events

</details>

<details>
<summary>🔗 Follow-up</summary>

- `pool_recycle` for connection age limits
- `NullPool` for serverless/Lambda
- Read replicas for query-heavy batch jobs
- pgBouncer as an external pooler

</details>

---

