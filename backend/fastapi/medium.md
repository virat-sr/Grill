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

