# Go — Hard

> Runtime internals, performance at scale, distributed systems patterns, and production architecture.

---

## GO-H1 · The GC Pause That Spiked p99 Latency

**Concept:** Go garbage collector — tricolor mark-and-sweep, GOGC tuning

<details>
<summary>📋 Scenario</summary>

A low-latency trading service in Go: p50 latency is 200μs, but p99 spikes to 15ms every few seconds. `GODEBUG=gctrace=1` shows GC running frequently with 5-10ms STW (stop-the-world) pauses. The heap is 4GB with millions of small allocations from request processing.

</details>

**Ask:** How does Go's GC work, and how do you reduce its impact on latency?

<details>
<summary>✅ Expected Signals</summary>

**Go's GC:** concurrent tricolor mark-and-sweep. Two brief STW phases: (1) mark setup, (2) mark termination. Marking is concurrent with the application.

**Tuning:**
- `GOGC=200` (default 100) — GC triggers when heap grows 200% over live data → fewer GC cycles but more memory
- `GOMEMLIMIT` (Go 1.19+) — sets a soft memory limit, more predictable than GOGC alone
- **Reduce allocations:** `sync.Pool` for reusable buffers, pre-allocated slices, stack allocation (small structs returned by value)
- **Arena allocations** (experimental, Go 1.20+) for batch allocations freed together
- Profile with `pprof/heap` to find top allocators: `go tool pprof -alloc_objects`

- Knows Go GC is designed for low latency (sub-ms pauses) in modern versions — 15ms suggests excessive heap or old Go version

</details>

<details>
<summary>🔗 Follow-up</summary>

- `GOMEMLIMIT` vs `GOGC` interaction
- Write barriers and GC assist (goroutines help mark)
- Ballast pattern (pre-allocating unused memory to delay GC)
- `runtime.ReadMemStats` for GC monitoring

</details>

---

## GO-H2 · The Goroutine Scheduler Starved a Critical Handler

**Concept:** Go scheduler internals — M:N scheduling, `GOMAXPROCS`, preemption

<details>
<summary>📋 Scenario</summary>

A CPU-bound processing pipeline runs 8 goroutines doing tight math loops (no function calls, no I/O). A health check handler on the same service stops responding — Kubernetes kills the pod. The health check goroutine exists but never gets scheduled.

</details>

**Ask:** Why can't the health check goroutine run? How does Go's scheduler work?

<details>
<summary>✅ Expected Signals</summary>

- Go uses **M:N scheduling:** G (goroutines) run on M (OS threads), managed by P (processors, `GOMAXPROCS`)
- Pre-Go 1.14: goroutines only preempted at function calls/channel ops. Tight loops without calls starve other goroutines
- Go 1.14+: **asynchronous preemption** via signals — the scheduler can preempt goroutines mid-execution. But some edge cases (syscalls, CGo) can still block
- **Fix:** `runtime.Gosched()` in tight loops to yield, or ensure `GOMAXPROCS` > number of CPU-bound goroutines, leaving headroom for other work
- Better fix: separate CPU-bound work into a worker pool with bounded concurrency, leaving OS threads free for the health check

</details>

<details>
<summary>🔗 Follow-up</summary>

- G-M-P model (goroutine, machine/thread, processor)
- Work stealing between P's
- `runtime.LockOSThread()` for thread-local storage
- Goroutine stack growth (starting at 2KB, growing to 1GB)

</details>

---

## GO-H3 · The Race Condition That Only Appeared Under Load

**Concept:** Data race detection, memory model, `happens-before`

<details>
<summary>📋 Scenario</summary>

A handler reads from a shared `map[string]*User` populated at startup. It's "read-only" so the team skips synchronization. Under load testing, it panics with `concurrent map read and map write`. Investigation: a background goroutine periodically refreshes the map.

</details>

**Ask:** Even if the map is "mostly read-only," why does Go crash? Explain Go's memory model.

<details>
<summary>✅ Expected Signals</summary>

- Go's memory model: data races are **undefined behavior** — the runtime may crash, corrupt data, or silently produce wrong results
- Even one concurrent write + read = race, regardless of frequency
- Go's race detector (`go test -race`) uses happens-before analysis — it catches races that occur during the test, not static analysis
- **Fix:** `atomic.Pointer[map[string]*User]` for the whole-map swap, or `sync.RWMutex`, or rebuild the map in a new allocation and atomic-swap the pointer
- Knows `-race` has 10x overhead — use in CI, not production
- Knows the Go memory model guarantees: channel operations, mutex locks, and `sync/atomic` operations establish happens-before edges

</details>

<details>
<summary>🔗 Follow-up</summary>

- Go memory model (revised in Go 1.19)
- `sync/atomic` ordering guarantees
- Thread Sanitizer (TSan) internals behind `-race`
- `go build -race` for integration test binaries

</details>

---

## GO-H4 · The Reflect-Based Router That Panicked on Nil

**Concept:** `reflect` package — when to use, performance cost, common pitfalls

<details>
<summary>📋 Scenario</summary>

A team builds a generic request router using `reflect` to call handler functions dynamically. It works for most types but panics when a handler returns `(*MyError)(nil)` as an `error` interface — `reflect.ValueOf(result).IsNil()` panics because the value is an interface, not a pointer.

</details>

**Ask:** When is `reflect` justified in Go, and what are the common traps?

<details>
<summary>✅ Expected Signals</summary>

- `reflect.ValueOf(interface).IsNil()` panics if the Kind is not a pointer, chan, func, map, or slice — must check Kind first
- For the nil interface problem: check `reflect.ValueOf(result).Kind() == reflect.Ptr && reflect.ValueOf(result).IsNil()`
- **Performance:** reflect is 10-100x slower than direct calls — avoid in hot paths
- **Justified uses:** ORM field mapping, serialization libraries, test assertion libraries, dependency injection
- **Not justified:** when generics or interfaces can do the job

</details>

<details>
<summary>🔗 Follow-up</summary>

- `reflect.Type` vs `reflect.Value`
- `reflect.StructTag` parsing
- `unsafe.Pointer` for bypassing reflect (extreme optimization)
- Generics reducing reflect usage since Go 1.18

</details>

---

## GO-H5 · The Connection Pool That Exhausted Under Spiky Load

**Concept:** `database/sql` connection pool tuning

<details>
<summary>📋 Scenario</summary>

A Go service uses `database/sql` with Postgres. Normal: 100 req/s, fine. During a marketing campaign: 2000 req/s spike. Requests start timing out. Postgres logs show 500 connections (pg's max). After the spike, idle connections linger and Postgres complains. The pool never converges back to normal.

</details>

**Ask:** How does `database/sql` manage connections, and how do you tune it for spiky workloads?

<details>
<summary>✅ Expected Signals</summary>

```go
db.SetMaxOpenConns(100)         // Hard cap — prevents exhausting PG
db.SetMaxIdleConns(25)          // Keep 25 warm for fast reuse
db.SetConnMaxLifetime(5 * time.Minute)  // Rotate connections
db.SetConnMaxIdleTime(1 * time.Minute)  // Close idle faster during low traffic
```

- `MaxOpenConns` = 0 (default) means **unlimited** — will open connections until PG refuses
- **Spike handling:** pool queues requests when at max — set `context.WithTimeout` on queries so they fail fast rather than queue indefinitely
- Monitor with `db.Stats()`: `InUse`, `Idle`, `WaitCount`, `WaitDuration`
- Use PgBouncer as an external connection pooler for multi-service environments

</details>

<details>
<summary>🔗 Follow-up</summary>

- `pgx` vs `database/sql` for Postgres (pgx has native pool management)
- `ConnMaxIdleTime` (Go 1.15+) for connection reaping
- Prepared statement caching across connections
- Connection pool per-query timeout patterns

</details>

---

## GO-H6 · The Middleware Chain That Copied the Request 5 Times

**Concept:** High-performance HTTP middleware — zero-copy, `http.Handler` composition

<details>
<summary>📋 Scenario</summary>

An HTTP pipeline: auth middleware, logging middleware, rate limiter, CORS, then handler. Each middleware reads and replaces `r.Body` to log or validate it. `pprof` shows 40% of CPU time in `io.ReadAll` and `bytes.Buffer` allocations. Memory allocations per request: 2MB (the body is 400KB, copied 5 times).

</details>

**Ask:** How do you build a zero-copy middleware chain?

<details>
<summary>✅ Expected Signals</summary>

- Don't read the body in middleware unless absolutely necessary
- **For logging:** log only metadata (method, path, headers, content-length) — not the full body
- **For validation:** use `io.TeeReader` to validate while streaming to the handler:
  ```go
  hashReader := io.TeeReader(r.Body, hasher)
  r.Body = io.NopCloser(hashReader)
  ```
- **For rate limiting:** don't need the body — check headers/token only
- `http.MaxBytesReader` to limit body size without reading it all
- If body must be read: read once into `sync.Pool`-allocated buffer, attach to `r.Context()`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `http.ResponseWriter` wrapping for response logging (`httpsnoop`)
- `io.Pipe` for streaming transforms
- `chi` or `gorilla/mux` middleware patterns
- `net/http` internals: how `ServeHTTP` is called per connection

</details>

---

## GO-H7 · The Service Mesh Sidecar That Doubled Latency

**Concept:** gRPC performance — connection management, multiplexing, load balancing

<details>
<summary>📋 Scenario</summary>

A gRPC service-to-service call takes 2ms direct but 10ms through an Envoy sidecar. Investigation: each gRPC call opens a new HTTP/2 connection (no reuse). The service creates a new `grpc.ClientConn` per request instead of reusing one. Connection setup (TLS handshake + HTTP/2 negotiation) is 8ms.

</details>

**Ask:** How does gRPC connection management work in Go, and how do you optimize it?

<details>
<summary>✅ Expected Signals</summary>

- `grpc.ClientConn` multiplexes many RPCs over one HTTP/2 connection — create **one per target service**, not per request
- Connection creation includes TLS handshake + HTTP/2 negotiation → expensive
- **Fix:** create `ClientConn` at startup, inject into handlers:
  ```go
  conn, _ := grpc.Dial("service:50051", grpc.WithTransportCredentials(...))
  defer conn.Close()
  client := pb.NewUserServiceClient(conn) // Reuse this
  ```
- For load balancing: `grpc.WithDefaultServiceConfig` with round-robin policy (gRPC uses HTTP/2 → L7 load balancer OR client-side balancing, NOT L4)
- `keepalive.ClientParameters` to prevent idle connection drops

</details>

<details>
<summary>🔗 Follow-up</summary>

- gRPC client-side load balancing with DNS resolver
- gRPC interceptors for retry, circuit breaking
- gRPC streaming (server, client, bidirectional) performance characteristics
- `connect-go` as a lighter gRPC alternative

</details>

---

## GO-H8 · The Struct That Wasted 40% of Its Memory

**Concept:** Struct memory layout — padding, alignment, `unsafe.Sizeof`

<details>
<summary>📋 Scenario</summary>

```go
type Event struct {
    Active    bool    // 1 byte
    Timestamp int64   // 8 bytes
    Type      byte    // 1 byte
    Value     float64 // 8 bytes
    ID        int32   // 4 bytes
}
```

`unsafe.Sizeof(Event{})` returns 40 bytes, but the fields sum to 22. 18 bytes wasted on padding. With 10M events in memory: 180MB wasted.

</details>

**Ask:** Why is the struct 40 bytes? How do you minimize padding?

<details>
<summary>✅ Expected Signals</summary>

- CPU requires fields aligned to their size (8-byte fields at 8-byte boundaries)
- **Reorder by size descending:**
  ```go
  type Event struct {
      Timestamp int64   // 8 bytes, offset 0
      Value     float64 // 8 bytes, offset 8
      ID        int32   // 4 bytes, offset 16
      Active    bool    // 1 byte, offset 20
      Type      byte    // 1 byte, offset 21
      // 2 bytes padding to align struct to 8
  }
  ```
  Now 24 bytes (40% smaller)
- Use `fieldalignment` linter from `golang.org/x/tools/go/analysis`
- Knows `structlayout` tool for visualizing struct layout

</details>

<details>
<summary>🔗 Follow-up</summary>

- `unsafe.Offsetof` and `unsafe.Alignof`
- Cache line effects (64-byte cache lines, false sharing)
- `structlayout-optimize` tool
- When padding optimization matters (millions of objects) vs premature optimization

</details>

---

## GO-H9 · The Graceful Shutdown That Wasn't

**Concept:** Signal handling and graceful shutdown in production Go services

<details>
<summary>📋 Scenario</summary>

A Go HTTP service handles SIGTERM but `http.Server.Shutdown()` returns immediately — in-flight requests are terminated. Investigation: the service also runs background workers (Kafka consumer, cron jobs) that aren't coordinated with the HTTP shutdown. Some messages are consumed but not fully processed.

</details>

**Ask:** Design full graceful shutdown for a Go service with HTTP + background workers.

<details>
<summary>✅ Expected Signals</summary>

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)
    defer stop()

    g, gCtx := errgroup.WithContext(ctx)

    // HTTP server
    g.Go(func() error {
        <-gCtx.Done()
        shutdownCtx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
        defer cancel()
        return server.Shutdown(shutdownCtx) // Drains in-flight requests
    })
    g.Go(func() error { return server.ListenAndServe() })

    // Kafka consumer
    g.Go(func() error {
        <-gCtx.Done()
        return consumer.Close() // Commits offsets, stops consuming
    })

    g.Wait()
}
```

- `signal.NotifyContext` (Go 1.16+) cancels the context on signal
- `errgroup` coordinates shutdown of all components
- `http.Server.Shutdown` **does** drain in-flight requests (up to the given timeout)
- Each component gets the same cancellation signal via context

</details>

<details>
<summary>🔗 Follow-up</summary>

- Kubernetes `preStop` hook + `terminationGracePeriodSeconds`
- Health check endpoint returning 503 during drain
- `http.Server.RegisterOnShutdown` for cleanup callbacks
- Draining persistent connections (WebSocket, gRPC streams)

</details>

---

## GO-H10 · The Cgo Call That Blocked All Goroutines

**Concept:** Cgo overhead and its effect on the Go scheduler

<details>
<summary>📋 Scenario</summary>

A Go service calls a C image processing library via Cgo. Under load, goroutines that don't use Cgo start experiencing delays. `GOMAXPROCS` is 8, but `pprof` shows 50+ OS threads. The Go scheduler is creating extra threads because Cgo calls block the M (OS thread).

</details>

**Ask:** How does Cgo interact with the Go scheduler? What are the performance implications?

<details>
<summary>✅ Expected Signals</summary>

- Cgo calls block the OS thread (M) — the Go scheduler can't preempt C code
- Scheduler creates **new OS threads** to maintain `GOMAXPROCS` available P's → thread count grows unbounded under load
- **Each Cgo call:** Go stack → C stack (stack switch overhead ~200ns), plus the GC can't scan C memory
- **Mitigations:**
  1. Limit concurrent Cgo calls with a semaphore
  2. Batch operations to amortize Cgo overhead
  3. Use a pure-Go alternative if performance is acceptable
  4. For heavy C usage: run C code in a separate process, communicate via IPC/gRPC
- `runtime.LockOSThread()` for C libraries that require thread-local state

</details>

<details>
<summary>🔗 Follow-up</summary>

- Cgo is not Go — the proverb and its implications
- `#cgo LDFLAGS` and build complexity
- `purego` for calling C without Cgo (via `syscall`)
- FFI alternatives: `plugin` package, shared libraries

</details>

---

## GO-H11 · The Cache That Grew Until OOM

**Concept:** `sync.Pool`, bounded caches, and memory management strategies

<details>
<summary>📋 Scenario</summary>

A service caches parsed protobuf responses in a `map[string]*Response`. Cache grows monotonically — entries are never evicted. After 48 hours, the service OOM-kills at 12GB. Adding a TTL-based eviction goroutine helps, but under high load the eviction goroutine can't keep up — it holds a mutex while iterating the entire map.

</details>

**Ask:** Design a memory-bounded cache for a high-throughput Go service.

<details>
<summary>✅ Expected Signals</summary>

- **LRU cache with bounded size:** `github.com/hashicorp/golang-lru` or implement with `container/list` + `map` + `sync.Mutex`
- **Sharded cache** for reducing lock contention: partition keys into N shards, each with its own mutex
- For temporary objects: `sync.Pool` — objects are automatically reclaimed by GC between cycles (no explicit eviction needed)
- For protobuf specifically: pool pre-allocated message objects, `proto.Reset()` to clear between uses
- **Alternative:** off-heap with `mmap` or external cache (Redis) if Go GC pressure is the main issue
- Monitor with `runtime.ReadMemStats`: `HeapInuse`, `HeapObjects`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `sync.Pool` internals (per-P local pool + shared victim cache)
- Generational `sync.Pool` behavior (cleaned up every 2 GC cycles)
- `bigcache` or `freecache` for GC-friendly in-process caching
- Cache stampede prevention with `singleflight`

</details>

---

## GO-H12 · The Duplicate Work That 100 Goroutines Did

**Concept:** `singleflight` for deduplicating concurrent work

<details>
<summary>📋 Scenario</summary>

A popular endpoint fetches user data from a slow upstream API (200ms). During a cache miss, 100 concurrent requests for the same user each call the upstream — 100 identical API calls. Upstream rate-limits your service.

</details>

**Ask:** How do you ensure only one call to the upstream, sharing the result with all waiters?

<details>
<summary>✅ Expected Signals</summary>

```go
import "golang.org/x/sync/singleflight"

var group singleflight.Group

func getUser(id string) (*User, error) {
    result, err, shared := group.Do(id, func() (interface{}, error) {
        return fetchFromUpstream(id) // Only one call per key
    })
    user := result.(*User)
    _ = shared // true if result was shared with other callers
    return user, err
}
```

- All concurrent callers for the same key block until the first call completes, then get the same result
- `group.DoChan` for non-blocking variant
- **Gotcha:** if the upstream call fails, all waiters get the error — consider a retry wrapper
- Combine with caching: check cache → `singleflight` on miss → populate cache

</details>

<details>
<summary>🔗 Follow-up</summary>

- `singleflight.Forget` for removing in-flight entries (force refresh)
- `singleflight` vs `sync.Once` (Once is global, singleflight is per-key)
- Request coalescing in CDNs (same concept)
- Cache stampede prevention combining `singleflight` + probabilistic early expiry

</details>

---

## GO-H13 · The Binary That Was 100MB

**Concept:** Binary size optimization — static linking, stripping, build tags

<details>
<summary>📋 Scenario</summary>

A Go CLI tool's binary is 100MB. It's distributed to edge servers with 256MB disk. Build includes: debug symbols, gRPC with protobuf, Prometheus metrics, and 3 unused dependencies. Docker image is 400MB with the Go base image.

</details>

**Ask:** How do you reduce the binary size? What's the minimum viable build?

<details>
<summary>✅ Expected Signals</summary>

| Technique | Savings |
|-----------|---------|
| `go build -ldflags="-s -w"` (strip debug + symbol tables) | ~30% |
| `CGO_ENABLED=0` (pure Go, static binary) | Smaller, simpler |
| Remove unused deps (`go mod tidy`) | Varies |
| `upx` compression (controversial: slower startup) | ~60% |
| Multi-stage Docker: `FROM scratch` or `distroless` | 100MB → 15MB image |
| `go build -trimpath` (remove build path from binary) | Marginal + security |

- `go tool nm` and `go tool objdump` to find what's in the binary
- Dep analysis: `goweight` tool shows size per dependency
- For extreme: `tinygo` for embedded (not general-purpose)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `FROM scratch` Docker images (needs static linking, CA certs, timezone data)
- `distroless` base images (Google's minimal images)
- Build tags for conditional compilation (`//go:build !debug`)
- PGO (Profile-Guided Optimization) in Go 1.20+ for perf, not size

</details>

---

## GO-H14 · The Distributed Lock That Wasn't Distributed

**Concept:** Distributed systems patterns — leader election, distributed locking

<details>
<summary>📋 Scenario</summary>

A cron job runs in 3 replicas. Each replica uses `sync.Mutex` to prevent concurrent execution — but that only works within one process. All 3 replicas run the job simultaneously, sending triplicate emails to customers.

</details>

**Ask:** Design a distributed lock or leader election for this use case.

<details>
<summary>✅ Expected Signals</summary>

**Option 1 — Redis distributed lock (Redlock pattern):**
```go
locked, err := redis.SetNX(ctx, "job:daily-email", instanceID, 30*time.Second).Result()
if !locked { return } // Another instance holds the lock
defer redis.Del(ctx, "job:daily-email")
```

**Option 2 — Postgres advisory lock:**
```sql
SELECT pg_try_advisory_lock(42)
```
Works if all replicas share a DB.

**Option 3 — Leader election via Kubernetes Lease API:**
One replica becomes leader, only leader runs the job. Others are standby.

- **Gotcha:** Redis lock without TTL → deadlock if holder crashes. Always set TTL.
- **Gotcha:** lock can expire while job is running → use a lock renewal goroutine
- Knows Redlock is debated (Martin Kleppmann vs Redis) — for cron jobs, simple `SETNX + TTL` is sufficient

</details>

<details>
<summary>🔗 Follow-up</summary>

- Fencing tokens for distributed locks
- `etcd` for consensus-based leader election
- `hashicorp/raft` for embedded Raft
- Idempotent job design (no lock needed if safe to run twice)

</details>

---

## GO-H15 · The API Gateway That Leaked Goroutines for Months

**Concept:** Goroutine lifecycle management and leak detection in production

<details>
<summary>📋 Scenario</summary>

An API gateway proxies requests to 50 microservices. After 3 months, it uses 8GB RAM. `pprof/goroutine` shows 2 million goroutines, most stuck on `select` or channel operations. The leak is slow — 500 goroutines/hour — so it wasn't caught in testing.

</details>

**Ask:** How do you find the leak source, fix it, and prevent recurrence?

<details>
<summary>✅ Expected Signals</summary>

**Diagnosis:**
1. `curl localhost:6060/debug/pprof/goroutine?debug=2` → shows stack traces of all goroutines grouped by state
2. Find the most common stack trace → that's the leak
3. Common cause: goroutine waiting on a channel/context that's never cancelled

**Common leak patterns in a gateway:**
- Request-scoped goroutine started but parent context not propagated → goroutine outlives the request
- `time.After` in a `select` without cleanup (creates a timer goroutine per tick)
- WebSocket/SSE reader goroutine not stopped on client disconnect

**Prevention:**
- `goleak` in test suite: `defer goleak.VerifyNone(t)` — fails test if goroutines leak
- Prometheus gauge for `runtime.NumGoroutine()` with alerting
- Code review rule: every `go func()` must have a cancellation path (context or done channel)
- `errgroup` or `context.WithCancel` for all concurrent work

</details>

<details>
<summary>🔗 Follow-up</summary>

- `time.After` leak (use `time.NewTimer` + `timer.Stop()` in `select`)
- `net/http` client `Transport` configuration (`MaxIdleConns`, `IdleConnTimeout`)
- Goroutine dump analysis tools (`panicparse`, `goroutine-inspect`)
- PGO (Profile-Guided Optimization) for identifying hot paths

</details>

---
