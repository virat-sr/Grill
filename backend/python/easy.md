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

