# Go — Medium

> Concurrency patterns, performance, testing, and real-world Go pain points.

---

## GO-M1 · The Channel That Deadlocked at Shutdown

**Concept:** Channel patterns — buffered vs unbuffered, direction, closing

<details>
<summary>📋 Scenario</summary>

A worker pool: main goroutine sends jobs to a channel, 5 workers process them. On shutdown, main calls `close(jobs)`. But one worker is stuck on `results <- output` because nobody is reading results anymore. The program deadlocks.

</details>

**Ask:** Why does closing the jobs channel not gracefully stop everything? Design proper shutdown.

<details>
<summary>✅ Expected Signals</summary>

- Closing `jobs` signals workers to stop reading, but workers blocked on **sending** to `results` are still stuck
- **Fix:** use `context.Context` for cancellation + buffered results channel or a dedicated results reader:
  ```go
  for {
      select {
      case <-ctx.Done():
          return
      case job, ok := <-jobs:
          if !ok { return }
          result := process(job)
          select {
          case results <- result:
          case <-ctx.Done():
              return
          }
      }
  }
  ```
- Every channel send/receive in a long-running goroutine should have a `ctx.Done()` case
- Knows: sending on a closed channel **panics**, receiving from a closed channel returns zero value

</details>

<details>
<summary>🔗 Follow-up</summary>

- Fan-out/fan-in patterns
- `select` with `default` for non-blocking operations
- Channel direction types (`chan<-`, `<-chan`)
- `errgroup.Group` with context cancellation

</details>

---

## GO-M2 · The Mutex That Starved Readers

**Concept:** `sync.RWMutex` and lock contention patterns

<details>
<summary>📋 Scenario</summary>

A config cache: 1000 reads/sec, 1 write/sec. Using `sync.Mutex` → all 1000 reads serialize behind each other. Switching to `sync.RWMutex` helps, but during the write, all reads block for 50ms (the write holds the lock while making an HTTP call).

</details>

**Ask:** How do you minimize reader contention during config updates?

<details>
<summary>✅ Expected Signals</summary>

- `RWMutex`: multiple readers OR one writer — better than `Mutex` but writes still block all reads
- **Fix:** copy-on-write with `atomic.Value`:
  ```go
  var config atomic.Value // stores *Config

  // Reader (lock-free):
  cfg := config.Load().(*Config)

  // Writer (infrequent):
  newCfg := fetchNewConfig()
  config.Store(newCfg)
  ```
- Readers never block. Writer replaces the pointer atomically. Old config is GC'd when no readers reference it.
- Knows this only works for read-heavy, write-rare patterns

</details>

<details>
<summary>🔗 Follow-up</summary>

- `atomic.Value` vs `atomic.Pointer[T]` (Go 1.19+)
- `sync.Map` for concurrent map patterns
- Lock-free data structures trade-offs
- `sync.Mutex` vs channel-based synchronization

</details>

---

## GO-M3 · The Context That Was Too Late

**Concept:** `context.Context` — cancellation, timeout, values

<details>
<summary>📋 Scenario</summary>

An API handler creates a context with 5-second timeout, passes it to the DB query and an HTTP call in sequence. The DB query takes 4.5 seconds. The HTTP call gets a context with only 0.5 seconds remaining — it times out 90% of the time. The dev is surprised: "I set 5 seconds!"

</details>

**Ask:** How does context timeout propagation work? How do you handle sequential calls with a shared deadline?

<details>
<summary>✅ Expected Signals</summary>

- `context.WithTimeout` creates a **deadline** (absolute point in time), not a per-call budget
- Each subsequent call shares the remaining time
- **Options:**
  1. Set the timeout generous enough for the total pipeline
  2. Create separate contexts per call: `ctx1, cancel := context.WithTimeout(parent, 3*time.Second)` for DB, `ctx2` for HTTP
  3. Use `context.WithTimeout` on the outer handler, check `ctx.Err()` between calls
- Always pass context as the first argument by convention
- Always call `cancel()` (usually `defer cancel()`) to release resources

</details>

<details>
<summary>🔗 Follow-up</summary>

- `context.WithValue` anti-patterns (stringly-typed keys, overuse)
- Custom context key types to prevent collisions
- `context.AfterFunc` (Go 1.21+) for cleanup on cancellation
- `context.WithoutCancel` (Go 1.21+) for detaching from parent cancellation

</details>

---

## GO-M4 · The Test That Passed Alone But Failed Together

**Concept:** Testing — table-driven tests, test isolation, race detection

<details>
<summary>📋 Scenario</summary>

A test for a caching function passes individually but fails when run with the full test suite. The cache uses a package-level `map`. Another test in the same package modifies it. `go test -race` shows data races.

</details>

**Ask:** How do you structure Go tests for isolation? What testing patterns does Go favor?

<details>
<summary>✅ Expected Signals</summary>

- Package-level state shared across tests → not isolated. **Fix:** inject dependencies, don't use globals
- **Table-driven tests:**
  ```go
  tests := []struct {
      name   string
      input  int
      want   int
  }{
      {"positive", 5, 25},
      {"zero", 0, 0},
  }
  for _, tt := range tests {
      t.Run(tt.name, func(t *testing.T) {
          got := square(tt.input)
          if got != tt.want { t.Errorf(...) }
      })
  }
  ```
- `t.Parallel()` for concurrent subtests
- `go test -race` in CI always
- `t.Cleanup()` for per-test teardown (Go 1.14+)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `testify` assertions vs stdlib
- `httptest.NewServer` for HTTP testing
- `-count=1` to disable test caching
- `testing.B` for benchmarks, `testing.F` for fuzzing (Go 1.18+)

</details>

---

## GO-M5 · The Interface With 15 Methods Nobody Implements

**Concept:** Interface design — small interfaces, composition

<details>
<summary>📋 Scenario</summary>

A team defines a `Repository` interface with 15 methods (CRUD for 5 entities). Every mock must implement all 15 methods. A new service only needs `GetUser` — but it must accept the full `Repository` interface.

</details>

**Ask:** How do you redesign this following Go idioms?

<details>
<summary>✅ Expected Signals</summary>

- Go proverb: **"The bigger the interface, the weaker the abstraction"**
- Split into small, focused interfaces:
  ```go
  type UserGetter interface { GetUser(ctx context.Context, id string) (User, error) }
  type UserCreator interface { CreateUser(ctx context.Context, u User) error }
  ```
- Consumers declare the interface they need (at the call site), not the implementor
- **Compose** when needed: `type UserStore interface { UserGetter; UserCreator }`
- Accept interfaces, return structs
- Knows `io.Reader`, `io.Writer`, `fmt.Stringer` as stdlib examples of small interfaces

</details>

<details>
<summary>🔗 Follow-up</summary>

- Interface embedding for composition
- Implicit interface satisfaction (no `implements`)
- Mocking with small interfaces (`gomock`, `testify/mock`)
- `io.ReadCloser` as a composed interface example

</details>

---

## GO-M6 · The Error That Lost Its Context

**Concept:** Error wrapping, `errors.Is`, `errors.As`

<details>
<summary>📋 Scenario</summary>

A service returns `fmt.Errorf("user query failed: %s", err)`. Upstream code tries `errors.Is(err, sql.ErrNoRows)` → always returns `false`. They resort to string matching: `strings.Contains(err.Error(), "no rows")`. Then someone changes the error message and the check breaks.

</details>

**Ask:** Why does `errors.Is` fail? How do you properly wrap and inspect errors?

<details>
<summary>✅ Expected Signals</summary>

- `%s` formats the error as a string — loses the original error chain
- **Fix:** use `%w` to wrap: `fmt.Errorf("user query failed: %w", err)`
- `%w` preserves the error chain — `errors.Is(wrappedErr, sql.ErrNoRows)` now works
- `errors.As` for extracting a specific error type:
  ```go
  var pgErr *pgconn.PgError
  if errors.As(err, &pgErr) { ... }
  ```
- Multiple wrapping with `errors.Join()` (Go 1.20+)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Sentinel errors (`var ErrNotFound = errors.New(...)`) vs custom error types
- `errors.Unwrap` and the `Unwrap() error` interface
- Multiple `%w` in Go 1.20+
- When to wrap vs when to return a new error (API boundaries)

</details>

---

## GO-M7 · The HTTP Handler That Shared State Unsafely

**Concept:** HTTP handlers and concurrency

<details>
<summary>📋 Scenario</summary>

```go
type Handler struct {
    requestCount int
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    h.requestCount++ // 💥 Data race — multiple goroutines
    fmt.Fprintf(w, "Request #%d", h.requestCount)
}
```

</details>

**Ask:** Why is this a data race? How does Go's HTTP server handle concurrency?

<details>
<summary>✅ Expected Signals</summary>

- `net/http` serves each request in its own **goroutine** — multiple goroutines access `h.requestCount` concurrently
- **Fix:** `atomic.AddInt64(&h.requestCount, 1)` or `sync.Mutex`
- Handler fields must be safe for concurrent access or immutable
- `http.Request` is per-request (safe), `http.ResponseWriter` is per-request (safe), but handler struct fields are shared

</details>

<details>
<summary>🔗 Follow-up</summary>

- `http.HandlerFunc` adapter
- Middleware pattern in Go (`func(next http.Handler) http.Handler`)
- Request-scoped values via `context.Value`
- `sync/atomic` for simple counters

</details>

---

## GO-M8 · The JSON API That Was 10x Slower Than Expected

**Concept:** Profiling with `pprof` and performance optimization

<details>
<summary>📋 Scenario</summary>

A JSON API endpoint processes 1000 req/s. After adding a feature that returns a list of 500 items, latency jumps from 2ms to 50ms. `pprof` CPU profile shows 80% of time in `encoding/json.Marshal` and GC.

</details>

**Ask:** How do you diagnose and optimize this?

<details>
<summary>✅ Expected Signals</summary>

- **Profile first:** `import _ "net/http/pprof"` + `go tool pprof http://localhost:6060/debug/pprof/profile`
- `encoding/json` uses reflection → slow for hot paths
- **Optimizations:**
  1. Switch to `github.com/json-iterator/go` or `github.com/goccy/go-json` (drop-in, 3-5x faster)
  2. `sync.Pool` for reusable buffers to reduce GC pressure
  3. Pre-allocate slices: `make([]Item, 0, 500)` instead of growing
  4. `json.NewEncoder(w).Encode()` streams directly to the writer (no intermediate buffer)
- For GC: check `pprof/heap` for allocation-heavy code paths

</details>

<details>
<summary>🔗 Follow-up</summary>

- `pprof` heap vs CPU vs goroutine profiles
- `sync.Pool` for reducing allocations
- Struct-of-arrays vs array-of-structs for GC pressure
- `go test -bench` for microbenchmarks with `b.ReportAllocs()`

</details>

---

## GO-M9 · The Middleware That Couldn't Read the Body Twice

**Concept:** `io.Reader` and the stream-once nature of HTTP bodies

<details>
<summary>📋 Scenario</summary>

Logging middleware reads `r.Body` to log the request payload. The actual handler then tries to decode the body → empty. All POST/PUT handlers receive empty bodies.

</details>

**Ask:** Why does reading the body consume it? How do you log request bodies in middleware safely?

<details>
<summary>✅ Expected Signals</summary>

- `r.Body` is an `io.ReadCloser` — a stream, not a buffer. Once read, it's consumed
- **Fix:** read and replace:
  ```go
  bodyBytes, _ := io.ReadAll(r.Body)
  r.Body.Close()
  r.Body = io.NopCloser(bytes.NewBuffer(bodyBytes))
  log.Info("body", string(bodyBytes))
  ```
- `io.NopCloser` wraps a Reader to satisfy `ReadCloser` interface
- **Alternative:** `io.TeeReader` to read and forward simultaneously
- Knows this is a general `io.Reader` pattern, not just HTTP-specific

</details>

<details>
<summary>🔗 Follow-up</summary>

- `io.TeeReader`, `io.MultiReader`, `io.Pipe`
- `io.LimitReader` for request size limits
- Body size limits in production (`http.MaxBytesReader`)
- Streaming large bodies without buffering

</details>

---

## GO-M10 · The Generics That Made the Code Worse

**Concept:** Generics (Go 1.18+) — when to use and when to avoid

<details>
<summary>📋 Scenario</summary>

A dev rewrites utility functions to use generics: `Map[T, U]`, `Filter[T]`, `Reduce[T, U]`. Code review flags: (1) the callsites are now harder to read with type parameters, (2) one generic function does exactly what a `for` loop does in 3 lines, and (3) the team has to learn generics syntax to maintain it.

</details>

**Ask:** When do generics improve Go code, and when are they over-engineering?

<details>
<summary>✅ Expected Signals</summary>

**Good uses:**
- Data structure libraries (`set[T]`, `heap[T]`, `cache[K, V]`)
- Functions that work on multiple types with the same behavior (`slices.Sort`, `maps.Keys`)
- Type-safe containers that previously used `interface{}`

**Bad uses:**
- Wrapping a simple `for` loop — Go favors explicit loops
- When only 1-2 concrete types are used — just write concrete functions
- When it makes the API harder to read

- `any` as a constraint = `interface{}`
- `comparable` constraint for map keys
- `slices` and `maps` packages in stdlib (Go 1.21+)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Type constraints with interfaces (`~int | ~float64`)
- `constraints` package
- Generic type inference limitations
- Generics vs code generation (`go generate`)

</details>

---

## GO-M11 · The Embed That Broke Encapsulation

**Concept:** Struct embedding — promoted methods and unintended exposure

<details>
<summary>📋 Scenario</summary>

```go
type UserService struct {
    *sql.DB // Embed for convenience
}
```

A dev embeds `*sql.DB` to avoid writing wrapper methods for `Query`, `Exec`, etc. But now `UserService` exposes `Close()`, `Ping()`, `Stats()`, and every other `*sql.DB` method in its public API. A consumer calls `service.Close()` and kills the shared connection pool.

</details>

**Ask:** What's wrong with this embedding pattern? What's the alternative?

<details>
<summary>✅ Expected Signals</summary>

- Embedding **promotes** all methods of the inner type to the outer type — it's not inheritance, it's composition with automatic delegation
- Consumers get access to methods you didn't intend to expose
- **Fix:** use a named field instead:
  ```go
  type UserService struct {
      db *sql.DB // unexported, not embedded
  }
  ```
- Only expose the methods you want via explicit wrapper methods
- Embedding is appropriate for: implementing interfaces (`io.ReadCloser` from embedded `Reader` + `Closer`), test helpers, extending behavior

</details>

<details>
<summary>🔗 Follow-up</summary>

- Embedding interfaces vs embedding structs
- Method set implications of embedding
- Embedding for interface satisfaction in test mocks
- "Favor composition over inheritance" in Go

</details>

---

## GO-M12 · The Goroutine Pool That Was Just Channels

**Concept:** Worker pool pattern with channels

<details>
<summary>📋 Scenario</summary>

A service needs to process 10,000 URLs but can only have 50 concurrent HTTP connections (upstream rate limit). A dev launches 10,000 goroutines and throttles with a semaphore channel. Memory spikes to 2GB from goroutine stacks.

</details>

**Ask:** Design a worker pool that limits concurrency and memory.

<details>
<summary>✅ Expected Signals</summary>

```go
func workerPool(urls []string, workers int) []Result {
    jobs := make(chan string, workers)
    results := make(chan Result, len(urls))

    var wg sync.WaitGroup
    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for url := range jobs {
                results <- fetch(url)
            }
        }()
    }

    for _, url := range urls {
        jobs <- url
    }
    close(jobs)
    wg.Wait()
    close(results)
    // collect results...
}
```

- Fixed number of goroutines, jobs fed via channel
- **Alternative:** `errgroup.Group` with `SetLimit(50)` (simpler)
- Semaphore pattern (`chan struct{}` with capacity) is simpler for one-off throttling

</details>

<details>
<summary>🔗 Follow-up</summary>

- `golang.org/x/sync/errgroup` with `SetLimit`
- `golang.org/x/sync/semaphore` for weighted concurrency limits
- Backpressure: what happens when results channel is full
- Graceful shutdown with `context.Context`

</details>

---

## GO-M13 · The Config Reload That Raced

**Concept:** `atomic.Value` and safe config hot-reloading

<details>
<summary>📋 Scenario</summary>

A service watches a config file and updates a global `var config Config`. Handlers read the config without synchronization. Under load, some handlers see partially-updated configs — half old, half new values — causing inconsistent behavior.

</details>

**Ask:** How do you safely hot-reload config in a concurrent Go service?

<details>
<summary>✅ Expected Signals</summary>

```go
var configStore atomic.Pointer[Config] // Go 1.19+

// Writer (file watcher):
func reloadConfig() {
    newCfg := parseConfigFile()
    configStore.Store(newCfg)
}

// Reader (any goroutine):
func handler() {
    cfg := configStore.Load()
    // cfg is a consistent snapshot — either all old or all new
}
```

- Atomic pointer swap: readers always get a **consistent** config snapshot
- No mutex needed for reads — lock-free
- Old config is GC'd when no readers reference it
- For pre-1.19: `atomic.Value` with type assertion on load

</details>

<details>
<summary>🔗 Follow-up</summary>

- `fsnotify` for file watching
- `viper` library for config management
- Signal-based reload (`SIGHUP`)
- Testing config reload with race detector

</details>

---

## GO-M14 · The Database Migration That Panicked in Production

**Concept:** `panic` vs `error` — when to use each

<details>
<summary>📋 Scenario</summary>

A dev uses `panic("migration failed")` when a DB migration fails during startup. In development, it's fine — the panic is visible. In production under a process supervisor, the panic restarts the pod repeatedly, and the actual error message is lost in the crash output.

</details>

**Ask:** When is `panic` appropriate in Go? What's the alternative here?

<details>
<summary>✅ Expected Signals</summary>

**`panic` is appropriate for:**
- Truly unrecoverable programmer errors (index out of bounds, nil dereference)
- Failed invariants that indicate a bug (not a runtime condition)

**NOT appropriate for:**
- Expected failures (network, file, DB errors) → return `error`
- Startup failures → `log.Fatal()` or return error from `main`

**Fix:** `if err := migrate(db); err != nil { log.Fatalf("migration failed: %v", err) }`

- `recover()` can catch panics in deferred functions — used in HTTP servers to prevent one request from crashing the whole server
- Knows that `log.Fatal` calls `os.Exit(1)` — deferred functions don't run

</details>

<details>
<summary>🔗 Follow-up</summary>

- `recover()` in middleware for HTTP panic recovery
- `panic`/`recover` for simplifying recursive parser error handling
- Why Go doesn't have exceptions
- `log.Fatal` vs `os.Exit` vs `panic`

</details>

---

## GO-M15 · The gRPC Server That Returned map[string]interface{}

**Concept:** Protocol Buffers and code generation in Go

<details>
<summary>📋 Scenario</summary>

A team builds a gRPC service but the response handler returns `map[string]interface{}` and manually converts it to a Protobuf message. The code is fragile — adding a new field requires changes in 3 places (proto file, conversion, handler). Type mismatches cause runtime panics.

</details>

**Ask:** How should generated Protobuf types be used in Go? What's the idiomatic pattern?

<details>
<summary>✅ Expected Signals</summary>

- Protobuf generates Go structs — use them directly, don't convert from generic maps
- Define the response in `.proto`, generate with `protoc-gen-go-grpc`, return the generated type:
  ```go
  func (s *server) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.UserResponse, error) {
      user, err := s.db.GetUser(ctx, req.GetId())
      return &pb.UserResponse{Name: user.Name, Email: user.Email}, err
  }
  ```
- Changes: add field to `.proto` → `protoc` regenerates → update handler → done
- Knows `protojson` for JSON serialization of proto messages (not `encoding/json`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `buf` tool for proto management vs raw `protoc`
- gRPC interceptors (middleware equivalent)
- `connect-go` as a simpler gRPC-compatible alternative
- Proto field presence (`optional` keyword in proto3)

</details>

---
