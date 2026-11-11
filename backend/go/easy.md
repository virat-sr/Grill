# Go — Easy

> Core Go fundamentals tested through production bugs, code review scenarios, and design decisions.

---

## GO-E1 · The Variable That Shadowed Itself

**Concept:** Short variable declaration (`:=`) and variable shadowing

<details>
<summary>📋 Scenario</summary>

```go
var err error

if condition {
    result, err := doSomething() // 💥 New 'err' in inner scope
    fmt.Println(result)
}

if err != nil {
    log.Fatal(err) // Never reached — outer 'err' is still nil!
}
```

A production bug: errors from `doSomething()` are silently swallowed. The service reports success even when the DB write fails.

</details>

**Ask:** Why is `err` always nil outside the `if` block? How do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- `:=` creates a **new variable** in the inner scope — the outer `err` is never assigned
- **Fix:** pre-declare `result` and use `=` instead of `:=`:
  ```go
  var result Result
  result, err = doSomething()
  ```
- `go vet` and `shadow` linter catch this
- Knows this is Go's #1 most common beginner bug

</details>

<details>
<summary>🔗 Follow-up</summary>

- `golangci-lint` with `govet` shadow checker
- Short variable declaration rules (at least one new variable on the left)
- Named return values as a workaround (controversial)

</details>

---

## GO-E2 · The Slice That Changed the Original

**Concept:** Slices — reference semantics and underlying arrays

<details>
<summary>📋 Scenario</summary>

```go
original := []int{1, 2, 3, 4, 5}
sub := original[1:3]
sub[0] = 99
fmt.Println(original) // [1, 99, 3, 4, 5] — original modified!
```

A dev expected `sub` to be an independent copy. Modifying `sub` corrupts the original data used by another goroutine.

</details>

**Ask:** Why does modifying the sub-slice affect the original? How do you make a true copy?

<details>
<summary>✅ Expected Signals</summary>

- Slices are a **header** (pointer, length, capacity) pointing to an underlying array — sub-slices share the same array
- **Fix:** explicit copy:
  ```go
  sub := make([]int, 2)
  copy(sub, original[1:3])
  ```
- Or use `append` trick: `sub := append([]int{}, original[1:3]...)`
- `slices.Clone()` in Go 1.21+
- Knows that `append` may or may not create a new array depending on capacity

</details>

<details>
<summary>🔗 Follow-up</summary>

- Slice capacity and `append` reallocation behavior
- Full slice expression `a[low:high:max]` to limit capacity
- Memory leaks from large underlying arrays held by small slices

</details>

---

## GO-E3 · The Map That Panicked Under Load

**Concept:** Maps are not safe for concurrent use

<details>
<summary>📋 Scenario</summary>

A cache implemented as `map[string]interface{}`. Works in dev (single goroutine). In production under concurrent requests, the service crashes:

```
fatal error: concurrent map read and map write
```

</details>

**Ask:** Why does Go crash instead of corrupting data silently? How do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- Go's runtime **detects** concurrent map access and panics intentionally (since Go 1.6) — this is a safety feature, not a bug
- **Fixes (pick one):**
  1. `sync.Mutex` wrapping all map access
  2. `sync.RWMutex` for read-heavy workloads (concurrent reads, exclusive writes)
  3. `sync.Map` for specific patterns (many goroutines reading, few writing, disjoint key sets)
- `sync.Map` is NOT a general-purpose concurrent map — it's optimized for specific access patterns

</details>

<details>
<summary>🔗 Follow-up</summary>

- `sync.Map` vs mutex-wrapped map benchmarks
- `-race` flag for detecting data races in tests
- Channel-based map access pattern (single owner goroutine)

</details>

---

## GO-E4 · The Goroutine That Never Stopped

**Concept:** Goroutine leaks

<details>
<summary>📋 Scenario</summary>

```go
func fetchWithTimeout(url string) ([]byte, error) {
    ch := make(chan []byte)
    go func() {
        data, _ := http.Get(url)
        ch <- data // Blocks forever if nobody reads
    }()
    select {
    case data := <-ch:
        return data, nil
    case <-time.After(2 * time.Second):
        return nil, errors.New("timeout")
    }
}
```

After timeout, the goroutine is stuck trying to send on `ch`. Thousands of leaked goroutines accumulate, consuming memory.

</details>

**Ask:** Why does the goroutine leak, and how do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- Unbuffered channel: send blocks until a receiver reads — after timeout, nobody reads → goroutine hangs forever
- **Fix 1:** buffered channel `ch := make(chan []byte, 1)` — send succeeds even without a receiver
- **Fix 2:** use `context.WithTimeout` and pass the context to the HTTP request — the request itself cancels
- Knows that leaked goroutines are Go's equivalent of memory leaks
- `runtime.NumGoroutine()` for monitoring

</details>

<details>
<summary>🔗 Follow-up</summary>

- `context.Context` for cancellation propagation
- `pprof` goroutine profile for leak detection
- `goleak` testing library for goroutine leak detection in tests

</details>

---

