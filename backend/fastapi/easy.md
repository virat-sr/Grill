# FastAPI — Easy

> Core FastAPI fundamentals tested through API bugs, code review scenarios, and design decisions.

---

## FA-E1 · The Route That Swallowed the User ID

**Concept:** Path parameters vs query parameters

<details>
<summary>📋 Scenario</summary>

Two routes defined:

```python
@app.get("/users/{user_id}")
@app.get("/users/me")
```

`GET /users/me` returns 422: `value is not a valid integer` for `user_id`. The `/users/me` route never fires.

</details>

**Ask:** Why is FastAPI treating `"me"` as a user ID? How do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- Route declaration order matters — FastAPI evaluates **top to bottom**, first match wins
- `/users/{user_id}` declared first → matches `/users/me` with `user_id="me"` → fails `int` validation
- **Fix:** declare `/users/me` **before** `/users/{user_id}`

</details>

<details>
<summary>🔗 Follow-up</summary>

- Path parameter types and validation
- `Path()` with `ge`/`le` constraints
- Enum path parameters for fixed values

</details>

---

## FA-E2 · The Pydantic Model That Leaked Passwords

**Concept:** `response_model` for data filtering

<details>
<summary>📋 Scenario</summary>

`/users/me` returns the full SQLAlchemy user object directly. Pen-tester finds `hashed_password`, `is_superuser`, and `internal_notes` in the JSON response.

</details>

**Ask:** How does `response_model` prevent this?

<details>
<summary>✅ Expected Signals</summary>

- `response_model=UserPublic` on the decorator serializes only declared fields — everything else stripped
- Use `model_config = ConfigDict(from_attributes=True)` for ORM objects
- Prefer a **dedicated response schema** over `response_model_exclude` for clarity and safety

</details>

<details>
<summary>🔗 Follow-up</summary>

- `response_model_exclude_unset` for PATCH semantics
- Nested model serialization
- Schema versioning for API evolution

</details>

---

## FA-E3 · The Request Body That Was Always None

**Concept:** Request body with Pydantic models

<details>
<summary>📋 Scenario</summary>

Endpoint parameter typed as `data: dict` — no validation, malformed data passes through and crashes downstream. Changing to `data: CreateUserRequest` (Pydantic model) produces clean 422 errors.

</details>

**Ask:** Why does `dict` skip validation? What do you gain with a Pydantic model?

<details>
<summary>✅ Expected Signals</summary>

- `dict` accepts any JSON object without validation
- Pydantic model gives: automatic type coercion, field validation, default values, auto-generated OpenAPI schema
- FastAPI uses the type annotation to decide parsing: Pydantic model = JSON body; plain types = query params

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Body(embed=True)` for wrapped payloads
- Multiple body parameters
- `Field()` constraints, custom validators

</details>

---

## FA-E4 · The 200 OK That Should Have Been 201

**Concept:** HTTP status codes and responses

<details>
<summary>📋 Scenario</summary>

`POST /items` creates an item and returns it with status 200. Frontend HTTP interceptor only shows success toasts for 201 on creation endpoints.

</details>

**Ask:** Why does the status code matter? How do you set it in FastAPI?

<details>
<summary>✅ Expected Signals</summary>

```python
@app.post("/items", status_code=status.HTTP_201_CREATED)
```

- 201 semantically means "resource created" — clients, caches, middleware may behave differently
- Use `status.HTTP_201_CREATED` for readability
- `Response` parameter for dynamic status codes

</details>

<details>
<summary>🔗 Follow-up</summary>

- 204 No Content for deletes
- `JSONResponse` for custom headers
- `status_code` interaction with OpenAPI docs

</details>

---

## FA-E5 · The Database Session That Leaked

**Concept:** `Depends()` for dependency injection

<details>
<summary>📋 Scenario</summary>

Every endpoint: `db = SessionLocal()` with `try/finally: db.close()`. One dev forgets the `finally` → connection pool exhausts under load. 15 endpoints, same boilerplate.

</details>

**Ask:** Refactor using `Depends()`. How does it guarantee cleanup?

<details>
<summary>✅ Expected Signals</summary>

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# Usage: db: Session = Depends(get_db)
```

- The `yield` makes it a generator dependency — FastAPI runs cleanup **after the response**, guaranteed
- Single point of change, impossible to forget cleanup

</details>

<details>
<summary>🔗 Follow-up</summary>

- Dependency caching per-request (`use_cache=True`)
- Nested dependencies
- Async generator dependencies
- `async def get_db()` with async session

</details>

---

## FA-E6 · The Async Endpoint That Froze the Server

**Concept:** `async def` vs `def` route handlers

<details>
<summary>📋 Scenario</summary>

Dev converts all endpoints to `async def`. One calls `time.sleep(5)`. Now ALL endpoints hang for 5 seconds when it's called.

</details>

**Ask:** Why does `time.sleep` inside `async def` block everything? What's the fix?

<details>
<summary>✅ Expected Signals</summary>

| Handler type | Runs on | Blocking calls |
|-------------|---------|----------------|
| `async def` | Main event loop | ❌ Blocks everything |
| `def` (sync) | Threadpool (automatic) | ✅ Isolated |

- **Fix:** use `def` for sync I/O, or `await asyncio.sleep()` / async DB driver
- Don't blindly add `async` to everything

</details>

<details>
<summary>🔗 Follow-up</summary>

- `run_in_executor` for wrapping sync libs
- Starlette's threadpool behavior
- Mixing sync and async dependencies
- Async SQLAlchemy

</details>

---

## FA-E7 · The File Upload That Hit the Memory Limit

**Concept:** Form data and file uploads

<details>
<summary>📋 Scenario</summary>

```python
file: bytes = File(...)  # Loads entire file into memory!
```

Works for small images. Crashes with `MemoryError` on a 500MB video.

</details>

**Ask:** How do you handle large file uploads without loading them entirely into memory?

<details>
<summary>✅ Expected Signals</summary>

```python
file: UploadFile = File(...)
```

- `UploadFile` is **spooled to disk** after a threshold (default 1MB in memory, rest on disk)
- Access via `await file.read(chunk_size)` for streaming
- Add a file size check early
- Provides `filename`, `content_type` metadata

</details>

<details>
<summary>🔗 Follow-up</summary>

- `python-multipart` requirement
- Multiple file uploads (`List[UploadFile]`)
- Streaming to S3/cloud storage
- File type validation

</details>

---

## FA-E8 · The 500 That Should Have Been 404

**Concept:** Error handling with `HTTPException`

<details>
<summary>📋 Scenario</summary>

```python
item = db.query(Item).get(item_id)
item.name  # 💥 AttributeError when item is None → raw 500 with Python traceback
```

</details>

**Ask:** How should this be handled? What about consistency across all endpoints?

<details>
<summary>✅ Expected Signals</summary>

```python
if not item:
    raise HTTPException(status_code=404, detail="Item not found")
```

- For consistency: custom exception class + `@app.exception_handler(ItemNotFound)` → uniform error shape
- Raw 500s leak implementation details → **security concern**
- FastAPI's auto-generated 422 for validation already has a consistent format

</details>

<details>
<summary>🔗 Follow-up</summary>

- Custom exception handlers
- `RequestValidationError` customization
- Structured error codes (not just messages)
- Error logging with context

</details>

---

## FA-E9 · The Route That Never Matched

**Concept:** Path operation ordering (route conflicts)

<details>
<summary>📋 Scenario</summary>

`@app.get("/items/{item_id}")` declared before `@app.get("/items/latest")`. Hitting `GET /items/latest` returns 422: `"latest" is not a valid integer`.

</details>

**Ask:** Why does declaration order matter? How would you redesign this?

<details>
<summary>✅ Expected Signals</summary>

- FastAPI checks routes **top-to-bottom**, first match wins
- `{item_id}` matches "latest" as a string

**Fixes:**
1. Reorder (static routes first)
2. Use `Enum` for special values
3. Prefix: `/items/by-id/{item_id}` and `/items/latest`

- This is a common REST design issue, not a FastAPI bug

</details>

<details>
<summary>🔗 Follow-up</summary>

- Path operation decorator evaluation order
- APIRouter ordering when including routers
- Regex path parameters

</details>

---

## FA-E10 · The Frontend That Got CORS-Blocked

**Concept:** CORS middleware configuration

<details>
<summary>📋 Scenario</summary>

React at `localhost:3000` calls FastAPI at `localhost:8000`. Every request fails:

```
Access to fetch has been blocked by CORS policy
```

Backend dev says "it works in Postman."

</details>

**Ask:** Why does Postman work but the browser doesn't? Configure CORS in FastAPI.

<details>
<summary>✅ Expected Signals</summary>

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

- Browsers enforce CORS; Postman doesn't send preflight requests
- **NOT** `allow_origins=["*"]` in production
- Understands preflight OPTIONS requests

</details>

<details>
<summary>🔗 Follow-up</summary>

- `allow_credentials=True` with specific origins (not `*`)
- Preflight caching (`max_age`)
- CORS vs CSRF
- Per-route CORS if needed

</details>

---

## FA-E11 · The Pydantic Model That Accepted Garbage

**Concept:** Pydantic field validation (`Field`, validators)

<details>
<summary>📋 Scenario</summary>

`CreateUser` model: `email: str` and `age: int`. Accepts `email="not-an-email"` and `age=-5` without complaint. Invalid data hits the database.

</details>

**Ask:** How do you add validation rules without a custom validator for every field?

<details>
<summary>✅ Expected Signals</summary>

```python
from pydantic import BaseModel, Field, EmailStr

class CreateUser(BaseModel):
    email: EmailStr                          # From pydantic[email]
    age: int = Field(ge=0, le=150)           # Built-in constraints
```

- Use `Field()` constraints first, custom `@field_validator` for complex logic
- Pydantic v2 runs validators automatically on instantiation

</details>

<details>
<summary>🔗 Follow-up</summary>

- `model_validator` for cross-field validation (password confirmation)
- `BeforeValidator` vs `AfterValidator`
- Custom types
- `Annotated` pattern

</details>

---

## FA-E12 · The API Key Committed to GitHub

**Concept:** Environment config with `BaseSettings`

<details>
<summary>📋 Scenario</summary>

```python
OPENAI_API_KEY = "sk-..."  # Hardcoded in config.py, pushed to GitHub, compromised in minutes
```

</details>

**Ask:** What's the FastAPI-idiomatic way to handle configuration?

<details>
<summary>✅ Expected Signals</summary>

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    openai_api_key: str
    model_config = SettingsConfigDict(env_file=".env")

@lru_cache
def get_settings():
    return Settings()

# Usage: settings: Settings = Depends(get_settings)
```

- Reads from env vars and `.env` files, type-validates, provides defaults
- `.env` in `.gitignore`
- Precedence: env var > `.env` > default

</details>

<details>
<summary>🔗 Follow-up</summary>

- Secrets managers (AWS SSM, Vault)
- `SettingsConfigDict(env_prefix="APP_")`
- Settings for different environments (dev/staging/prod)
- `Secret` types in Pydantic

</details>

---

## FA-E13 · The API That Broke All Clients on V2

**Concept:** API versioning strategies

<details>
<summary>📋 Scenario</summary>

V2 of `/users` ships with a different response shape. All mobile clients (still on v1) break immediately — no versioning, endpoint just changed in place.

</details>

**Ask:** What are common API versioning strategies? Which for FastAPI?

<details>
<summary>✅ Expected Signals</summary>

| Strategy | Example | Pros/Cons |
|----------|---------|-----------|
| **URL path** | `/v1/users`, `/v2/users` | Easy with `APIRouter(prefix="/v1")` |
| **Header** | `Accept: application/vnd.api.v2+json` | Cleaner URLs, harder to test |
| **Query param** | `?version=2` | Simple but messy |

- Separate routers per version with shared business logic
- Versioning is about not breaking existing consumers

</details>

<details>
<summary>🔗 Follow-up</summary>

- Router composition for version sharing
- Deprecation headers
- OpenAPI docs per version
- Gradual migration strategy

</details>

---

## FA-E14 · The Middleware That Couldn't See the Request Body

**Concept:** Request/response lifecycle

<details>
<summary>📋 Scenario</summary>

Logging middleware reads `await request.body()`. After that, the actual endpoint receives an empty body. Requests break across the entire app.

</details>

**Ask:** Why does reading the body consume it? How do you log request bodies safely?

<details>
<summary>✅ Expected Signals</summary>

- Request body is a **stream** — once consumed, it's gone
- To read and re-use: `body = await request.body()` then `request._body = body` to cache (hacky)
- Better: use a dependency or middleware that sets a scope variable
- Knows the ASGI lifecycle: receive → middleware → route handler

</details>

<details>
<summary>🔗 Follow-up</summary>

- `BaseHTTPMiddleware` vs pure ASGI middleware performance
- `request.state`
- Middleware ordering
- `BackgroundTasks` lifecycle

</details>

---

## FA-E15 · The Docs That Confused the Frontend Team

**Concept:** OpenAPI/Swagger auto-documentation

<details>
<summary>📋 Scenario</summary>

Frontend team uses Swagger UI but endpoints are unsorted, have no descriptions, and query params show Python type annotations instead of human-readable docs.

</details>

**Ask:** How do you make FastAPI's auto-docs useful for frontend consumers?

<details>
<summary>✅ Expected Signals</summary>

```python
@app.get(
    "/users",
    summary="List users",
    description="Returns paginated list of active users",
    tags=["Users"],
    response_description="List of user objects",
)
async def list_users(
    limit: int = Query(default=20, description="Max results to return"),
):
    ...
```

- Add examples via `Body(examples=[...])` or `model_config = ConfigDict(json_schema_extra={"examples": [...]})`
- Generated docs are only as good as the metadata you provide

</details>

<details>
<summary>🔗 Follow-up</summary>

- Custom OpenAPI schema
- `include_in_schema=False` for internal routes
- ReDoc vs Swagger UI
- Generating client SDKs from OpenAPI spec

</details>

---
