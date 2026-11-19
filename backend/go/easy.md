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

## GO-E5 · The Interface That Was Never Nil

**Concept:** Interface nil gotcha — nil interface vs nil concrete value

<details>
<summary>📋 Scenario</summary>

```go
func getError() error {
    var err *MyError = nil
    return err
}

if getError() != nil {
    fmt.Println("got an error!") // This prints! But err is nil?!
}
```

</details>

**Ask:** Why is `getError() != nil` true even though the underlying pointer is nil?

<details>
<summary>✅ Expected Signals</summary>

- An interface value has two components: **(type, value)**
- `var err *MyError = nil` → type=`*MyError`, value=`nil`
- When returned as `error`, the interface is `(*MyError, nil)` — **not** a nil interface
- A nil interface is `(nil, nil)` — both type and value must be nil
- **Fix:** return `nil` directly: `return nil`, not a typed nil variable
- Knows this is one of Go's most notorious footguns

</details>

<details>
<summary>🔗 Follow-up</summary>

- `reflect.ValueOf(err).IsNil()` for checking nil concrete values
- Why this design exists (interface satisfaction at compile time)
- Linters that catch this pattern

</details>

---

## GO-E6 · The Loop Variable Captured by Goroutines

**Concept:** Loop variable capture in closures

<details>
<summary>📋 Scenario</summary>

```go
for _, url := range urls {
    go func() {
        fetch(url) // All goroutines fetch the LAST url!
    }()
}
```

</details>

**Ask:** Why do all goroutines use the last URL? How do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- The closure captures the **variable** `url`, not its current value — by the time the goroutine runs, the loop has finished and `url` holds the last value
- **Fix 1:** pass as argument: `go func(u string) { fetch(u) }(url)`
- **Fix 2:** in Go 1.22+, loop variables are per-iteration by default (`GOEXPERIMENT=loopvar` in 1.21) — this is now fixed in the language
- Knows this was Go's most common concurrency bug for 10+ years

</details>

<details>
<summary>🔗 Follow-up</summary>

- Go 1.22 loop variable semantic change
- `go vet` `loopclosure` checker
- Same issue with `defer` in loops

</details>

---

## GO-E7 · The Error That Was Ignored

**Concept:** Error handling — the `if err != nil` pattern

<details>
<summary>📋 Scenario</summary>

```go
json.Unmarshal(data, &config)  // Error return ignored!
startServer(config)             // Runs with zero-value config → silent corruption
```

A production incident: config file is malformed JSON, but the service starts with default zero values and silently serves wrong data.

</details>

**Ask:** Why is Go's error handling verbose, and what patterns reduce the noise without hiding errors?

<details>
<summary>✅ Expected Signals</summary>

- Go forces explicit error handling — no exceptions that silently propagate
- Must check: `if err := json.Unmarshal(data, &config); err != nil { return err }`
- `errcheck` linter catches unchecked errors
- Noise reduction: `errors.Join()` for aggregating, helper functions for repetitive patterns, `%w` for wrapping
- Knows the philosophy: errors are values, handle them explicitly

</details>

<details>
<summary>🔗 Follow-up</summary>

- `errors.Is()` and `errors.As()` for error inspection
- `fmt.Errorf("context: %w", err)` for wrapping with context
- Sentinel errors vs custom error types
- `errors.Join()` in Go 1.20+

</details>

---

## GO-E8 · The Struct That Couldn't Be Compared

**Concept:** Structs — value semantics, comparability, and zero values

<details>
<summary>📋 Scenario</summary>

```go
type Config struct {
    Name    string
    Options map[string]string
}

a := Config{Name: "prod"}
b := Config{Name: "prod"}
if a == b { ... } // 💥 Compile error: cannot compare — struct contains map
```

</details>

**Ask:** Why can't these structs be compared? What are your options?

<details>
<summary>✅ Expected Signals</summary>

- Go structs are comparable only if **all fields** are comparable — maps, slices, and functions are not
- **Options:**
  1. `reflect.DeepEqual(a, b)` — works but slow and uses reflection
  2. `cmp.Equal(a, b)` from `google/go-cmp` — better for tests, with options for custom comparison
  3. Write a custom `Equal()` method
- Knows that comparable structs can be used as map keys and in `==`
- Zero value: `Config{}` has `Name: ""` and `Options: nil` (not empty map)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `comparable` constraint in generics
- Zero values for each type (empty string, 0, nil, false)
- Struct embedding vs composition
- Anonymous structs for one-off use

</details>

---

## GO-E9 · The Deferred Close That Leaked the Error

**Concept:** `defer` mechanics and evaluation order

<details>
<summary>📋 Scenario</summary>

```go
func writeFile(name string, data []byte) error {
    f, err := os.Create(name)
    if err != nil {
        return err
    }
    defer f.Close()

    _, err = f.Write(data)
    return err
}
```

The file appears to write successfully but data is sometimes truncated. The `defer f.Close()` error (flush failure) is silently discarded.

</details>

**Ask:** What's wrong with deferring `Close()` here? How do you capture the error?

<details>
<summary>✅ Expected Signals</summary>

- `defer f.Close()` discards the error from `Close()` — if the OS buffer hasn't flushed, data loss occurs
- **Fix:** use named return values and check close error:
  ```go
  func writeFile(name string, data []byte) (err error) {
      f, err := os.Create(name)
      if err != nil { return err }
      defer func() {
          if cerr := f.Close(); err == nil { err = cerr }
      }()
      _, err = f.Write(data)
      return err
  }
  ```
- Deferred functions run in LIFO order
- Arguments to deferred functions are evaluated immediately, not at execution time

</details>

<details>
<summary>🔗 Follow-up</summary>

- `defer` argument evaluation timing
- `defer` in loops (resource accumulation)
- `defer` with named return values for error wrapping
- `os.File.Sync()` for explicit flush before close

</details>

---

## GO-E10 · The JSON That Lost Its Fields

**Concept:** Struct tags and JSON marshaling

<details>
<summary>📋 Scenario</summary>

```go
type User struct {
    name     string
    email    string
    IsAdmin  bool
}

data, _ := json.Marshal(User{name: "Alice", email: "alice@co.com", IsAdmin: true})
// Output: {"IsAdmin":true} — name and email are missing!
```

</details>

**Ask:** Why are `name` and `email` missing from the JSON output?

<details>
<summary>✅ Expected Signals</summary>

- `json.Marshal` only serializes **exported** fields (starting with uppercase)
- `name` and `email` are unexported (lowercase) → invisible to `encoding/json` via reflection
- **Fix:** export and add struct tags:
  ```go
  type User struct {
      Name    string `json:"name"`
      Email   string `json:"email"`
      IsAdmin bool   `json:"is_admin"`
  }
  ```
- `omitempty` tag to skip zero values: `json:"name,omitempty"`

</details>

<details>
<summary>🔗 Follow-up</summary>

- Struct tags for other packages (db, yaml, validate)
- `json:"-"` to exclude a field
- Custom `MarshalJSON`/`UnmarshalJSON` for complex types
- `json.RawMessage` for delayed parsing

</details>

---

## GO-E11 · The Pointer Receiver That Couldn't Satisfy the Interface

**Concept:** Value receivers vs pointer receivers

<details>
<summary>📋 Scenario</summary>

```go
type Logger interface { Log(msg string) }

type FileLogger struct { path string }
func (f *FileLogger) Log(msg string) { ... } // Pointer receiver

var l Logger = FileLogger{path: "/tmp/log"} // 💥 Compile error!
```

</details>

**Ask:** Why can't `FileLogger` (value) satisfy the `Logger` interface when the method has a pointer receiver?

<details>
<summary>✅ Expected Signals</summary>

- A pointer receiver method is only in the **pointer's** method set, not the value's
- `*FileLogger` satisfies `Logger`, but `FileLogger` does not
- **Fix:** `var l Logger = &FileLogger{path: "/tmp/log"}`
- Reverse works: a value receiver method is in both the value's and pointer's method set
- **Rule of thumb:** if any method needs a pointer receiver, make them all pointer receivers for consistency

</details>

<details>
<summary>🔗 Follow-up</summary>

- When to use pointer vs value receivers (mutation, large structs, consistency)
- Interface satisfaction is implicit — no `implements` keyword
- Empty interface `interface{}` / `any` and type assertions

</details>

---

## GO-E12 · The String Builder That Allocated 1000 Times

**Concept:** String concatenation performance

<details>
<summary>📋 Scenario</summary>

```go
result := ""
for _, s := range thousandStrings {
    result += s // O(n²) — creates a new string on every iteration
}
```

Profile shows this loop takes 500ms and makes 1000 allocations for a simple string join.

</details>

**Ask:** Why is `+=` for strings slow? What's the idiomatic way?

<details>
<summary>✅ Expected Signals</summary>

- Strings in Go are **immutable** — `+=` creates a new string and copies all previous bytes each time → O(n²)
- **Fix:** `strings.Builder`:
  ```go
  var b strings.Builder
  for _, s := range thousandStrings {
      b.WriteString(s)
  }
  result := b.String()
  ```
- For simple joins: `strings.Join(thousandStrings, "")`
- `strings.Builder` pre-allocate: `b.Grow(estimatedSize)`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `strings.Builder` vs `bytes.Buffer` (Builder prevents accidental copying)
- `fmt.Sprintf` overhead for formatting
- String internals: header = pointer + length (no capacity, immutable)

</details>

---

## GO-E13 · The Init Function That Made Testing Impossible

**Concept:** `init()` function and package initialization

<details>
<summary>📋 Scenario</summary>

```go
var db *sql.DB

func init() {
    var err error
    db, err = sql.Open("postgres", os.Getenv("DATABASE_URL"))
    if err != nil {
        log.Fatal(err)
    }
}
```

Tests fail because `DATABASE_URL` isn't set in CI. Can't mock the DB because `init()` runs before `TestMain`. Can't import the package without connecting to a real database.

</details>

**Ask:** Why is `init()` problematic here? What's the alternative?

<details>
<summary>✅ Expected Signals</summary>

- `init()` runs at package import time — before any test setup, before `main()`, can't be controlled
- `log.Fatal` in `init` kills the test process
- **Fix:** explicit initialization — pass dependencies via constructor:
  ```go
  func NewApp(db *sql.DB) *App { ... }
  ```
- `init()` acceptable for: registering drivers (`_ "github.com/lib/pq"`), setting defaults
- Not acceptable for: I/O, network calls, anything that can fail

</details>

<details>
<summary>🔗 Follow-up</summary>

- Multiple `init()` functions in one package (run in source file order)
- `TestMain(m *testing.M)` for test setup
- Dependency injection patterns in Go
- Build tags for conditional initialization

</details>

---

## GO-E14 · The Type Assertion That Panicked

**Concept:** Type assertions and type switches

<details>
<summary>📋 Scenario</summary>

```go
func process(data interface{}) {
    s := data.(string)  // 💥 Panics when data is an int!
    fmt.Println(strings.ToUpper(s))
}
```

</details>

**Ask:** How do you safely handle type assertions? When do you use a type switch instead?

<details>
<summary>✅ Expected Signals</summary>

- Single-value assertion panics on mismatch. Two-value form is safe:
  ```go
  s, ok := data.(string)
  if !ok {
      // handle non-string
  }
  ```
- **Type switch** for multiple types:
  ```go
  switch v := data.(type) {
  case string:  ...
  case int:     ...
  default:      ...
  }
  ```
- Prefer `any` (Go 1.18+) over `interface{}`
- Knows type assertions work on interfaces, not concrete types

</details>

<details>
<summary>🔗 Follow-up</summary>

- `any` as alias for `interface{}`
- Generics (Go 1.18+) reducing the need for `interface{}`
- `errors.As()` as a type assertion for error chains
- Performance cost of type assertions vs generics

</details>

---

## GO-E15 · The Goroutine That Printed Nothing

**Concept:** `sync.WaitGroup` and goroutine synchronization

<details>
<summary>📋 Scenario</summary>

```go
func main() {
    for i := 0; i < 5; i++ {
        go func(n int) {
            fmt.Println(n)
        }(i)
    }
    // Program exits immediately — no output!
}
```

</details>

**Ask:** Why is there no output? How do you wait for goroutines to finish?

<details>
<summary>✅ Expected Signals</summary>

- `main()` exits before goroutines have a chance to run — the Go runtime doesn't wait for goroutines
- **Fix:** `sync.WaitGroup`:
  ```go
  var wg sync.WaitGroup
  for i := 0; i < 5; i++ {
      wg.Add(1)
      go func(n int) {
          defer wg.Done()
          fmt.Println(n)
      }(i)
  }
  wg.Wait()
  ```
- **Gotcha:** `wg.Add(1)` must be called **before** `go func()`, not inside the goroutine
- Output order is non-deterministic

</details>

<details>
<summary>🔗 Follow-up</summary>

- Channels as an alternative synchronization mechanism
- `errgroup.Group` for goroutines that return errors
- `context.Context` for cancellation
- `sync.Once` for one-time initialization

</details>

---
