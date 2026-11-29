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

