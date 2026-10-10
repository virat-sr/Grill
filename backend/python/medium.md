# Python — Medium

> Intermediate Python concepts tested through performance issues, scaling decisions, and design trade-offs.

---

## PY-M1 · The Async Endpoint That Blocked Everything

**Concept:** `asyncio` event loop and coroutines

<details>
<summary>📋 Scenario</summary>

FastAPI service with 20 async endpoints. One endpoint calls `time.sleep(5)` inside an `async def` handler. While that endpoint is hit, **all** other endpoints hang.

</details>

**Ask:** Why does one `time.sleep()` block the entire server? How do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- `time.sleep()` is a **blocking call** that holds the event loop thread — no other coroutines can run
- **Fixes:**
  - `await asyncio.sleep(5)` for simulated delays
  - `await asyncio.to_thread(blocking_function)` for real blocking I/O
  - `loop.run_in_executor(None, blocking_fn)` for older code
- Same problem with sync DB drivers (e.g., `psycopg2`) inside `async def`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `asyncio.to_thread` vs `run_in_executor`
- Starlette's automatic threadpool for sync `def` handlers
- `anyio` for framework-agnostic async

</details>

---

## PY-M2 · The Registration Hook Nobody Knew About

**Concept:** Metaclasses and `__init_subclass__`

<details>
<summary>📋 Scenario</summary>

A plugin system uses a 40-line metaclass with `__new__` and `__init__` overrides to register every `BasePlugin` subclass. A new dev can't understand how plugins auto-register. Code review asks: "Can we do this without a metaclass?"

</details>

**Ask:** Rewrite the auto-registration using `__init_subclass__`. When would you still need a full metaclass?

<details>
<summary>✅ Expected Signals</summary>

```python
class BasePlugin:
    _registry = []

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls._registry.append(cls)
```

- `__init_subclass__` is called on the parent when a child is defined — perfect for registration
- Replaces **90%** of metaclass use cases

**Still need metaclass when:**
- Controlling `__new__` on the class itself (not instances)
- Modifying class namespace before class body executes
- Implementing `__instancecheck__`/`__subclasscheck__`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `__set_name__` for descriptors
- Metaclass conflicts in multiple inheritance
- `abc.ABCMeta` as a metaclass you already use

</details>

---

## PY-M3 · The ORM Field That Silently Swallowed Writes

**Concept:** Descriptors (`__get__`, `__set__`, `__delete__`)

<details>
<summary>📋 Scenario</summary>

A `ValidatedField` descriptor stores the value on the descriptor object itself. Setting `instance_a.name = "Alice"` also changes `instance_b.name` — because the descriptor is shared across all instances.

</details>

**Ask:** What's the bug, and how does the descriptor protocol actually store per-instance data?

<details>
<summary>✅ Expected Signals</summary>

- Descriptor must store values on the **instance** (`instance.__dict__[self.name] = value`), not on `self`
- Use `__set_name__` to auto-capture the attribute name

**Descriptor lookup chain:**
```
data descriptor → instance.__dict__ → non-data descriptor → class.__dict__
```

- Data descriptors (`__get__` + `__set__`) take priority over instance `__dict__`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `__set_name__` hook
- `property` as a descriptor
- Descriptor vs `__getattr__`/`__getattribute__`
- How ORMs like SQLAlchemy use descriptors

</details>

---

## PY-M4 · The Microservice That Ate 8GB of RAM

**Concept:** `__slots__` for memory optimization

<details>
<summary>📋 Scenario</summary>

Data pipeline creates 10 million small `Event` objects (5 fields each). Each uses ~400 bytes — the per-instance `__dict__` is the main cost. Total: 4GB → OOM on a 4GB pod.

</details>

**Ask:** How do you cut memory usage by 50%+ without changing the data flow?

<details>
<summary>✅ Expected Signals</summary>

```python
class Event:
    __slots__ = ('timestamp', 'type', 'payload', 'source', 'id')
```

- Eliminates per-instance `__dict__`, stores attributes in a fixed-size structure
- Typical savings: **40-60%** per instance

**Trade-offs:**
- No dynamic attributes
- Can't add attributes at runtime
- Complicates multiple inheritance

**Alternative:** `dataclass(slots=True)` in 3.10+

</details>

<details>
<summary>🔗 Follow-up</summary>

- `dataclass(slots=True)`
- `__dict__` vs `__slots__` in inheritance chains
- `sys.getsizeof` vs `pympler` for real measurement
- `__weakref__` slot

</details>

---

## PY-M5 · The Interface That Wasn't Enforced

**Concept:** `abc.ABC` and abstract methods

<details>
<summary>📋 Scenario</summary>

`PaymentGateway` defines `charge()`, `refund()`, `get_status()`. A new dev implements `StripeGateway` but forgets `refund()`. Works in dev (refunds not tested). Crashes in production on the first refund: `AttributeError`.

</details>

**Ask:** How do you catch this at class definition time, not at runtime?

<details>
<summary>✅ Expected Signals</summary>

```python
from abc import ABC, abstractmethod

class PaymentGateway(ABC):
    @abstractmethod
    def charge(self): ...

    @abstractmethod
    def refund(self): ...
```

- Attempting to instantiate without implementing all abstract methods raises `TypeError` **immediately**
- Catches error at instantiation, not at call time
- `@abstractmethod` stacks with `@classmethod`, `@staticmethod`, `@property`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `abc.abstractmethod` with `@property`
- `__subclasshook__` for virtual subclasses
- `Protocol` (structural subtyping) vs ABC (nominal)

</details>

---

## PY-M6 · The Config Class With Two Validation Stories

**Concept:** `dataclasses` vs Pydantic models

<details>
<summary>📋 Scenario</summary>

A `@dataclass` for configuration with 30 lines of `__post_init__` checks. Reviewer suggests Pydantic. Another dev argues dataclasses are stdlib. PR stalls.

</details>

**Ask:** When do you pick `dataclass` and when `BaseModel`? What do you lose with each?

<details>
<summary>✅ Expected Signals</summary>

| | `dataclass` | Pydantic `BaseModel` |
|---|---|---|
| **Dependencies** | Stdlib | External |
| **Validation** | Manual (`__post_init__`) | Automatic, with coercion |
| **Serialization** | Manual | Built-in (JSON, dict) |
| **Schema generation** | No | Yes (OpenAPI) |
| **Instantiation perf** | Fast | Overhead for validation |
| **Best for** | Internal data containers | API boundaries, external data |

- `dataclass(slots=True, frozen=True)` in 3.10+ covers immutable value objects
- Middle ground: `pydantic.TypeAdapter` for ad-hoc validation

</details>

<details>
<summary>🔗 Follow-up</summary>

- `pydantic.dataclasses` decorator (dataclass + validation)
- `attrs` as a third option
- `msgspec` for high-perf serialization

</details>

---

## PY-M7 · The Cache That Leaked Memory for Months

**Concept:** `functools` — `lru_cache`, `partial`, `wraps`

<details>
<summary>📋 Scenario</summary>

```python
class UserService:
    @lru_cache(maxsize=None)
    def get_user(self, user_id):
        return db.fetch(user_id)
```

Memory grows linearly. Even after instances are deleted, cached entries persist — the cache holds a reference to `self`.

</details>

**Ask:** Why does `lru_cache` on a method cause a memory leak? Two ways to fix it.

<details>
<summary>✅ Expected Signals</summary>

- `lru_cache` caches based on **all arguments including `self`** — each instance creates unique entries
- Cache holds a **strong reference** to `self` → prevents garbage collection

**Fixes:**
1. `functools.cached_property` for no-arg computations
2. Move cached function to module level, pass data not `self`
3. Per-instance cache in `__init__` (e.g., a dict)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `cache` (unbounded `lru_cache` shorthand in 3.9+)
- `cached_property` thread safety
- `partial` for pre-binding arguments
- Writing a custom cache decorator with TTL

</details>

---

## PY-M8 · The Pipeline That Ran Out of Memory on Large Files

**Concept:** Generators and `yield from`

<details>
<summary>📋 Scenario</summary>

Data pipeline reads a 50GB CSV, transforms rows, writes to DB. Original: `rows = list(csv.reader(open(file)))` → OOM. Dev refactors to generators but chaining multiple stages gets ugly.

</details>

**Ask:** Refactor to a generator pipeline. What does `yield from` buy you?

<details>
<summary>✅ Expected Signals</summary>

```python
def read(file):
    for row in csv.reader(open(file)):
        yield row

def transform(rows):
    for row in rows:
        yield process(row)

# Chain: lazy, one row in memory at a time
write(validate(transform(read(file))))
```

- `yield from` delegates to a sub-generator, forwarding `send()`, `throw()`, and `return` values
- Flattens nested iteration without intermediate lists
- Entire pipeline is **pull-based** — consumer drives the chain

</details>

<details>
<summary>🔗 Follow-up</summary>

- Generator `.send()` and `.throw()`
- `itertools.chain` vs `yield from`
- Async generators (`async for`)
- Generator-based coroutines (pre-`async/await` history)

</details>

---

## PY-M9 · The Image Processing That Couldn't Use All Cores

**Concept:** Multiprocessing vs threading vs asyncio

<details>
<summary>📋 Scenario</summary>

Image resizing: 1000 images.
- `threading.Thread` per image → CPU at 25% (1 core of 4)
- `asyncio` → same
- `multiprocessing.Pool(4)` → all cores saturated, 4x faster

</details>

**Ask:** Why don't threads and asyncio help for CPU-bound work? When do you pick each?

<details>
<summary>✅ Expected Signals</summary>

| Approach | Best for | Why |
|----------|----------|-----|
| `asyncio` | I/O-bound (10K+ connections) | Single-threaded cooperative multitasking |
| `threading` | I/O-bound (simpler) | GIL released during I/O waits |
| `multiprocessing` | CPU-bound | Separate processes, separate GILs |

- **Mixed workloads:** `asyncio` + `run_in_executor` for CPU tasks

</details>

<details>
<summary>🔗 Follow-up</summary>

- `concurrent.futures` unified API
- `multiprocessing` pickle limitations
- Python 3.12+ per-interpreter GIL experiments
- `joblib` for data science workloads

</details>

---

