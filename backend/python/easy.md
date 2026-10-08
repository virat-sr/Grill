# Python — Easy

> Core Python fundamentals tested through production bugs and code review scenarios.

---

## PY-E1 · The List That Remembered Previous Calls

**Concept:** Mutable default arguments

<details>
<summary>📋 Scenario</summary>

```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

- First call: `add_item("a")` → `["a"]`
- Second call: `add_item("b")` → `["a", "b"]` 😱

QA files a bug: "cart items leak between users."

</details>

**Ask:** Why does the list persist across calls, and what's the idiomatic fix?

<details>
<summary>✅ Expected Signals</summary>

- Default arguments are evaluated **once at function definition**, not per call
- The same list object is reused across all calls
- **Fix:**
  ```python
  def add_item(item, items=None):
      if items is None:
          items = []
      items.append(item)
      return items
  ```
- Applies to all mutable defaults — dicts, sets, lists

</details>

<details>
<summary>🔗 Follow-up</summary>

- `__defaults__` attribute inspection
- `dataclass` `field(default_factory=list)`
- Why immutable defaults (tuples, ints, strings) don't have this problem

</details>

---

## PY-E2 · The Comprehension That Ate All the RAM

**Concept:** List comprehension vs generator expression

<details>
<summary>📋 Scenario</summary>

```python
results = [parse(line) for line in open("huge.log")]  # 50M lines → OOM
```

A senior dev changes `[]` to `()` → memory drops from 8GB to 20MB.

</details>

**Ask:** What did the parentheses change? When would you still prefer a list comprehension?

<details>
<summary>✅ Expected Signals</summary>

| Syntax | Type | Memory |
|--------|------|--------|
| `[...]` | List (eager) | Entire list in memory |
| `(...)` | Generator (lazy) | One item at a time |

- Use **list comp** when you need random access, `len()`, or multiple passes
- Use **generator** for single-pass iteration over large data

</details>

<details>
<summary>🔗 Follow-up</summary>

- `yield` and generator functions
- `itertools.islice` for partial consumption
- Memory profiling with `sys.getsizeof` vs `tracemalloc`

</details>

---

## PY-E3 · The Cache That Never Invalidated

**Concept:** `is` vs `==`

<details>
<summary>📋 Scenario</summary>

A caching function checks `if cached_value is new_value`. It works for small integers (0-256) but fails for large ones. `300 is 300` returns `True` in the REPL but `False` when values come from different computations.

</details>

**Ask:** Why does `is` behave inconsistently with integers? What's the rule?

<details>
<summary>✅ Expected Signals</summary>

| Operator | Checks | Use for |
|----------|--------|---------|
| `is` | Identity (same object in memory) | Only `is None` |
| `==` | Equality (same value) | Everything else |

- CPython interns small integers (-5 to 256) and short strings, so `is` coincidentally works
- Outside that range, two equal integers are different objects

</details>

<details>
<summary>🔗 Follow-up</summary>

- String interning (`sys.intern()`)
- `None` check with `is None` (the one correct use of `is`)
- `id()` function
- `__eq__` vs `__is__`

</details>

---

## PY-E4 · The Config Update That Corrupted Defaults

**Concept:** Shallow vs deep copy

<details>
<summary>📋 Scenario</summary>

```python
user_config = config.copy()
user_config["database"]["host"] = "prod"
# Now every new user gets the prod database!
```

The nested dict was shared — `.copy()` only copies the top level.

</details>

**Ask:** Why did `.copy()` not protect the nested dict? How do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- `dict.copy()` and `copy.copy()` are **shallow** — top-level keys copied, nested objects are still references
- `copy.deepcopy()` recursively copies everything
- Trade-off: deepcopy is slower and can hit issues with circular references

</details>

<details>
<summary>🔗 Follow-up</summary>

- `copy.deepcopy` with `__deepcopy__` override
- JSON round-trip as poor-man's deepcopy (loses non-JSON types)
- Immutable config patterns (frozen dataclasses, `types.MappingProxyType`)

</details>

---

## PY-E5 · The Wrapper That Lost Its Arguments

**Concept:** `*args` and `**kwargs`

<details>
<summary>📋 Scenario</summary>

```python
def log_call(func):
    def wrapper(x, y):  # Only accepts two positional args!
        log(func.__name__)
        return func(x, y)
    return wrapper
```

Works for `add(x, y)` but breaks on `create_user(name, email, role="admin")`.

</details>

**Ask:** Rewrite the wrapper to handle any function signature. What else is missing?

<details>
<summary>✅ Expected Signals</summary>

```python
import functools

def log_call(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        log(func.__name__)
        return func(*args, **kwargs)
    return wrapper
```

- `*args, **kwargs` captures any signature
- `@functools.wraps(func)` preserves `__name__`, `__doc__`, `__module__`
- Without `wraps`, introspection tools see "wrapper" instead of the real function name

</details>

<details>
<summary>🔗 Follow-up</summary>

- Unpacking in function calls vs definitions
- Keyword-only args (`*` separator)
- Positional-only args (`/`)
- `inspect.signature()` for introspection

</details>

---

## PY-E6 · The Timer That Couldn't Be Stacked

**Concept:** Decorators basics

<details>
<summary>📋 Scenario</summary>

A `@timer` decorator prints execution time. When stacked with `@retry`, the function name shows as "wrapper" in logs and `help(func)` shows the wrong docstring. Also, decorator order changes behavior:

```python
@timer
@retry
def f(): ...  # f = timer(retry(f)) → timer measures total including retries

@retry
@timer
def f(): ...  # f = retry(timer(f)) → timer measures each individual attempt
```

</details>

**Ask:** Fix the naming issue and explain how stacking order affects behavior.

<details>
<summary>✅ Expected Signals</summary>

- `@functools.wraps(func)` in each decorator preserves metadata
- Stacking: **bottom-up application, top-down execution**
- `@timer @retry def f()` = `timer(retry(f))` → timer includes retry time
- `@retry @timer def f()` = `retry(timer(f))` → timer measures single attempts

</details>

<details>
<summary>🔗 Follow-up</summary>

- Decorators with arguments (`@retry(max=3)` — needs a decorator factory)
- Class-based decorators
- `decorator` library for signature preservation
- `wrapt` for robust decorators

</details>

---

## PY-E7 · The File Handle That Leaked on Exception

**Concept:** Context managers (`with` statement)

<details>
<summary>📋 Scenario</summary>

```python
f = open("data.csv")
data = f.read()   # 💥 Raises on corrupt file
f.close()          # Never runs!
```

After weeks → `OSError: [Errno 24] Too many open files`

</details>

**Ask:** How does `with` fix this? How would you write your own context manager?

<details>
<summary>✅ Expected Signals</summary>

- `with open(...) as f:` guarantees `f.close()` runs even on exception
- Internally calls `__exit__` in a `finally` block
- **Custom context manager (two ways):**
  1. Class with `__enter__` / `__exit__`
  2. `@contextlib.contextmanager` with a `yield`
- `__exit__` receives exception info and can suppress exceptions by returning `True`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `contextlib.suppress()`
- `contextlib.ExitStack` for dynamic number of context managers
- Async context managers (`async with`), `__aenter__`/`__aexit__`

</details>

---

## PY-E8 · The Exception That Hid the Real Error

**Concept:** Exception handling — try/except/else/finally

<details>
<summary>📋 Scenario</summary>

```python
try:
    data = fetch()
    result = process(data)   # 💥 TypeError here
    save(result)
except Exception:
    log("fetch failed")       # Blames the wrong function!
```

Team spends 2 days debugging the wrong service.

</details>

**Ask:** What's wrong with this pattern? Restructure it properly.

<details>
<summary>✅ Expected Signals</summary>

```python
try:
    data = fetch()
except ConnectionError:
    log("fetch failed")
else:
    result = process(data)
    save(result)
```

- Bare `except Exception` catches everything → masks real error source
- Narrow the except to **specific** exceptions
- Use `else` for code that should only run if `try` succeeded
- `finally` for cleanup regardless
- `except Exception` still misses `KeyboardInterrupt` and `SystemExit` (inherit from `BaseException`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Exception chaining (`raise X from Y`)
- `except*` for exception groups (Python 3.11+)
- Custom exception hierarchies
- Logging with `exc_info=True` for stack traces

</details>

---

## PY-E9 · The Log Line That Leaked PII

**Concept:** f-strings vs `.format()` vs `%`

<details>
<summary>📋 Scenario</summary>

```python
logger.info(f"User {user} logged in")
```

`user` is an ORM object. `__str__()` dumps full object including email and phone into the log. Compliance flags PII leak.

</details>

**Ask:** Beyond fixing the log line, compare f-strings, `.format()`, and `%` formatting.

<details>
<summary>✅ Expected Signals</summary>

| Method | Evaluation | Best for |
|--------|-----------|----------|
| f-string | **Eager** (at call site) | Readability, runtime formatting |
| `%` format | **Lazy** (deferred if log level filters) | Logging |
| `.format()` | Eager | Reusable templates |

- f-strings stringify even if log level is too high to emit → wasted work
- `logging.info("User %s logged in", user.id)` defers formatting
- **Fix:** log only `user.id`, or define `__repr__` to exclude PII

</details>

<details>
<summary>🔗 Follow-up</summary>

- `__repr__` vs `__str__` conventions
- f-string debug format `f"{x=}"`
- `logging.Formatter` custom fields
- Structured logging (JSON logs with explicit fields)

</details>

---

## PY-E10 · The Singleton That Wasn't

**Concept:** `__init__` vs `__new__`

<details>
<summary>📋 Scenario</summary>

```python
class DB:
    def __init__(self):
        self.conn = create_connection()  # Runs every time!
```

Dev caches the instance in a class variable but `create_connection()` runs on every `DB()` call — because `__init__` always runs after `__new__`.

</details>

**Ask:** Explain the difference between `__new__` and `__init__`. Where should the singleton logic go?

<details>
<summary>✅ Expected Signals</summary>

| Method | Purpose | Runs |
|--------|---------|------|
| `__new__` | Creates the instance (allocates memory) | First |
| `__init__` | Initializes it (sets attributes) | Always after `__new__` |

- For singleton: override `__new__` to return existing instance, skip `__init__` re-runs by checking if already initialized
- **Simpler:** use a module-level instance (Python modules are singletons naturally)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Metaclass `__call__` for singletons
- `__init_subclass__` for hook-on-inherit
- `__new__` in immutable types (why `int`/`str` subclasses need it)
- The borg pattern

</details>

---

## PY-E11 · The CPU-Bound Task That Didn't Parallelize

**Concept:** GIL and threading basics

<details>
<summary>📋 Scenario</summary>

Dev uses `threading` to parallelize image resizing across 8 cores. CPU usage stays at ~12% (one core). `ProcessPoolExecutor` fixes it.

> "What's the point of Python threads then?"

</details>

**Ask:** Explain the GIL. When are threads still useful?

<details>
<summary>✅ Expected Signals</summary>

| Work type | `threading` | `multiprocessing` |
|-----------|-------------|-------------------|
| **CPU-bound** | ❌ GIL blocks parallelism | ✅ Separate GILs per process |
| **I/O-bound** | ✅ GIL released during I/O waits | Overkill |

- GIL (Global Interpreter Lock) allows only one thread to execute Python bytecode at a time
- Threads ARE useful for I/O-bound work (network, file reads)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `asyncio` vs threading for I/O
- `multiprocessing` serialization overhead (pickle)
- Free-threaded Python (PEP 703, Python 3.13+)
- C extensions releasing the GIL

</details>

---

## PY-E12 · The Method That Couldn't Access the Instance

**Concept:** `@staticmethod` vs `@classmethod`

<details>
<summary>📋 Scenario</summary>

A `@staticmethod` date parser can't access `cls.DATE_FORMAT` for subclass-specific formats. Dev switches to `@classmethod`.

</details>

**Ask:** When do you use `@staticmethod`, `@classmethod`, and plain instance methods?

<details>
<summary>✅ Expected Signals</summary>

| Type | Receives | Use for |
|------|----------|---------|
| Instance method | `self` | Accessing instance state |
| `@classmethod` | `cls` | Factory methods, class-level config, works with inheritance |
| `@staticmethod` | Neither | Namespaced utility (could be a module-level function) |

- Use `classmethod` for alternative constructors (`from_json`, `from_dict`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `@classmethod` as alternative constructors
- `__init_subclass__`
- Method resolution order (MRO) with `super()`

</details>

---

## PY-E13 · The Merge That Overwrote Silently

**Concept:** Dictionary merge and unpacking

<details>
<summary>📋 Scenario</summary>

```python
merged = {**defaults, **overrides}  # Both have "timeout" — override wins silently
```

Later they need to detect conflicts instead of silently overwriting.

</details>

**Ask:** How does `{**a, **b}` resolve conflicts? Name all the ways to merge dicts in Python 3.9+.

<details>
<summary>✅ Expected Signals</summary>

| Method | Behavior | Mutates? |
|--------|----------|----------|
| `{**a, **b}` | Last wins, no warning | No |
| `a \| b` (3.9+) | Same, returns new dict | No |
| `a \|= b` | In-place merge | Yes |
| `a.update(b)` | In-place, last wins | Yes |

- For conflict detection: `set(a) & set(b)` to find overlapping keys first
- `ChainMap` for layered lookup without actual merging

</details>

<details>
<summary>🔗 Follow-up</summary>

- `collections.ChainMap` for config layering
- `defaultdict` and `Counter` as specialized dicts
- Dict ordering guarantees (insertion order since Python 3.7)
- `TypedDict` in TypeScript-style typing

</details>

---

## PY-E14 · The Index Tracking That Was Reinvented

**Concept:** `enumerate`, `zip`, and `itertools` basics

<details>
<summary>📋 Scenario</summary>

Code review finds unpythonic patterns:

```python
# Bad: manual index tracking
i = 0
for item in items:
    process(i, item)
    i += 1

# Bad: index-based parallel iteration
for i in range(len(list_a)):
    result.append((list_a[i], list_b[i]))
```

</details>

**Ask:** Refactor both. What happens when lists in `zip` have different lengths?

<details>
<summary>✅ Expected Signals</summary>

```python
for i, item in enumerate(items):         # Fix #1
    process(i, item)

result = list(zip(list_a, list_b))       # Fix #2
```

- `zip` stops at the shortest — use `itertools.zip_longest(fill_value=None)` for all
- `enumerate` takes an optional `start` parameter
- Both are lazy (return iterators)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `itertools.chain` for flattening
- `itertools.groupby` (requires sorted input!)
- `itertools.product` for cartesian products
- Starred unpacking in zip (`zip(*matrix)` for transpose)

</details>

---

## PY-E15 · The Optional That Wasn't Optional

**Concept:** Type hints — `Optional` vs `Union`

<details>
<summary>📋 Scenario</summary>

```python
def find_user(user_id: int) -> Optional[User]: ...

user = find_user(42)
print(user.name)  # mypy: Item "None" of "Optional[User]" has no attribute "name"
```

Junior asks: "But I know the user exists!"

</details>

**Ask:** What does `Optional[X]` actually mean? How should the caller handle it?

<details>
<summary>✅ Expected Signals</summary>

- `Optional[User]` = `Union[User, None]` — the return could be `None`
- Caller must narrow:
  ```python
  if user is not None:
      print(user.name)
  ```
- Modern Python 3.10+: `User | None` syntax
- `Optional` does **NOT** mean "the argument is optional" — that's a default value concern

</details>

<details>
<summary>🔗 Follow-up</summary>

- `TypeGuard` for custom narrowing
- `@overload` for different return types based on input
- `NoReturn` for functions that always raise
- PEP 604 union syntax `X | Y`

</details>

---
