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

