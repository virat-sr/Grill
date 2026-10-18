# Python — Hard

> CPython internals, performance profiling, concurrency architecture, and security — what breaks at scale.

---

## PY-H1 · The Constant Fold That Wasn't

**Concept:** CPython internals — bytecode, `dis` module, peephole optimizer

<details>
<summary>📋 Scenario</summary>

Two functions benchmark identically:

```python
def version_a(): return 60 * 60 * 24
def version_b(): return 86400
```

A third is measurably slower in a hot loop:

```python
def version_c(multiplier):
    seconds = int(os.environ.get("DAY_SECS", 86400))
    return seconds * multiplier
```

</details>

**Ask:** Use `dis` to explain why the first two are identical and the third is different.

<details>
<summary>✅ Expected Signals</summary>

- CPython's peephole optimizer (AST optimizer in 3.12+) **folds constant expressions at compile time**
- `60 * 60 * 24` becomes `LOAD_CONST 86400` in bytecode — identical to the literal
- Third version: runtime variable → `BINARY_MULTIPLY` opcode executes every call
- `dis.dis()` to inspect bytecode
- Optimizer handles: constant folding, dead code elimination, tuple/frozenset optimizations
- Won't fold across function boundaries or non-literals
- `__pycache__` stores compiled `.pyc` with optimizations baked in

</details>

<details>
<summary>🔗 Follow-up</summary>

- `LOAD_FAST` vs `LOAD_GLOBAL` cost difference
- `__slots__` effect on attribute access bytecode
- Specializing adaptive interpreter in 3.11+ (`LOAD_ATTR_SLOT`, `BINARY_OP_ADD_INT`)

</details>

---

## PY-H2 · ML Inference Server Bottlenecked by GIL

**Concept:** GIL deep dive — C extensions releasing GIL, `nogil` PEP 703

<details>
<summary>📋 Scenario</summary>

Flask + 8 Gunicorn workers. Each request: NumPy preprocessing → PyTorch model. CPU utilization per worker: only 15% despite queuing. 8 threads per worker doesn't help.

</details>

**Ask:** Is the GIL actually the bottleneck here? Walk through which parts hold the GIL and which release it.

<details>
<summary>✅ Expected Signals</summary>

| Pipeline stage | Holds GIL? |
|---------------|-----------|
| NumPy C-level array ops | ❌ Released |
| PyTorch tensor ops/inference | ❌ Released |
| Pure Python preprocessing (tokenization, dict building) | ✅ Held |

- Bottleneck is likely **pure Python preprocessing**, not the GIL on NumPy/PyTorch
- **Diagnosis:** `py-spy` or `perf` to see where threads block
- **Options:** move preprocessing to C/Cython, `multiprocessing`, batch requests
- PEP 703: helps pure-Python segments but introduces ~5-10% single-thread overhead, requires C extension auditing

</details>

<details>
<summary>🔗 Follow-up</summary>

- `nogil` build in 3.13+
- Per-interpreter GIL (PEP 684/subinterpreters)
- `Py_BEGIN_ALLOW_THREADS` in C extensions
- ONNX Runtime vs PyTorch inference GIL behavior

</details>

---

## PY-H3 · Coroutines Starving Each Other

**Concept:** `asyncio` internals — event loop implementation, Task scheduling

<details>
<summary>📋 Scenario</summary>

Async FastAPI service: 1000 req/s, normally 5ms latency. After deploying a feature that calls `json.loads()` on a 2MB payload inside `async def`, **p99 latency for ALL endpoints** spikes to 800ms.

</details>

**Ask:** Why does one CPU-bound coroutine affect all other endpoints?

<details>
<summary>✅ Expected Signals</summary>

- `asyncio` is **single-threaded cooperative multitasking**
- `json.loads()` on 2MB blocks the event loop for ~50ms — no `await` yield point
- During that time, NO other coroutines run
- Event loop: runs one coroutine until `await`, then picks next from ready queue (FIFO)

**Fixes:**
- `await asyncio.to_thread(json.loads, payload)` → offload to thread
- Use `orjson` (C extension, faster)
- `asyncio.sleep(0)` yields control but doesn't help CPU-bound work

</details>

<details>
<summary>🔗 Follow-up</summary>

- `loop.run_in_executor()` vs `asyncio.to_thread()`
- Task groups (3.11+)
- `uvloop` as a faster event loop
- Structured concurrency with `TaskGroup`

</details>

---

## PY-H4 · The Circular Import That Only Fails on Tuesdays

**Concept:** Import system internals — finders, loaders, `sys.meta_path`

<details>
<summary>📋 Scenario</summary>

`models.py` ↔ `services.py` circular import. Works in dev. Under Gunicorn `--preload`, intermittently fails:

```
ImportError: cannot import name 'UserService' from partially initialized module 'services'
```

Doesn't fail every time — only under certain request orderings.

</details>

**Ask:** Explain how Python's import system handles circular imports and why this is non-deterministic.

<details>
<summary>✅ Expected Signals</summary>

- When `models.py` starts importing, it's added to `sys.modules` as a **partially-initialized** module
- `services.py` importing from `models` gets the partial module — names defined **after** the import statement don't exist yet
- **Non-determinism:** Gunicorn `--preload` import order depends on which module is first accessed

**Fixes:**
1. Defer import to function level: `def get_user(): from services import UserService`
2. Restructure to break the cycle
3. `TYPE_CHECKING` block for type hints only

**Pipeline:** `sys.meta_path` (finders) → `sys.path_hooks` → loader → `exec_module()`

</details>

<details>
<summary>🔗 Follow-up</summary>

- Custom `MetaPathFinder` for plugin loading
- `importlib.reload()` pitfalls
- `sys.modules` cache manipulation
- Lazy imports (PEP 690)

</details>

---

## PY-H5 · The Worker That Ate 8GB

**Concept:** Memory profiling — `tracemalloc`, `objgraph`, memory leaks in long-running services

<details>
<summary>📋 Scenario</summary>

Celery worker: 200MB → 8GB over 48 hours → OOM. Processes AI inference jobs. No obvious circular references. `gc.collect()` doesn't reclaim memory.

</details>

**Ask:** Walk through your diagnosis process. Tools, sequence, likely leak sources?

<details>
<summary>✅ Expected Signals</summary>

**Diagnosis steps:**

| Step | Tool | What it shows |
|------|------|--------------|
| 1 | `tracemalloc.take_snapshot()` at intervals | Growing allocations by file:line |
| 2 | `objgraph.show_most_common_types()` | Which object types accumulate |
| 3 | `objgraph.show_backrefs()` on a sample | What's holding the reference |

**Common leak sources in this scenario:**
- Model objects cached in unbounded global dict/list
- `torch.cuda` tensors not freed (need `.cpu()` + `del` + `torch.cuda.empty_cache()`)
- Logging handlers accumulating
- `lru_cache(maxsize=None)` with unique args

- `gc.collect()` can't free objects with C-level reference cycles or C extension memory that bypasses Python's allocator

</details>

<details>
<summary>🔗 Follow-up</summary>

- `pympler` for real-time tracking
- RSS vs Python heap (C extensions allocate outside Python)
- Celery `--max-tasks-per-child` as a band-aid
- `WeakValueDictionary` for caches

</details>

---

## PY-H6 · The Diamond That Broke Django

**Concept:** `__mro__` and C3 linearization in diamond inheritance

<details>
<summary>📋 Scenario</summary>

```python
class Order(SoftDeleteMixin, AuditMixin, TimestampMixin, models.Model):
    ...
```

`SoftDeleteMixin.save()` calls `super().save()`, but `AuditMixin.save()` is never called — audit logs are silently not written. Reordering bases "fixes" one but breaks another.

</details>

**Ask:** Explain what's happening with MRO, and design a mixin strategy that works.

<details>
<summary>✅ Expected Signals</summary>

- Python uses **C3 linearization** for MRO
- MRO: `Order → SoftDeleteMixin → AuditMixin → TimestampMixin → Model`
- `super().save()` in `SoftDeleteMixin` calls `AuditMixin.save()` ONLY if `AuditMixin.save()` **also calls** `super().save()`
- If any mixin's `save()` doesn't call `super()`, the chain breaks

**Fix:** ALL mixins must call `super().save(**kwargs)` — this is the **cooperative MI contract**

**Alternative:** Composition over inheritance (audit as a signal/hook, not a mixin)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `super()` with explicit arguments vs implicit
- `TypeError: Cannot create a consistent method resolution order` — when C3 fails
- `__init_subclass__` as an alternative to mixins

</details>

---

## PY-H7 · The ORM Field That Validates Itself

**Concept:** Descriptor protocol for ORM-style field validation

<details>
<summary>📋 Scenario</summary>

```python
class User:
    name = StringField(max_length=50)
    age = IntField(min=0, max=150)
```

Setting `user.age = -5` should raise `ValueError`. Junior implements with `__setattr__` on the class — fires for ALL attributes, breaking internal state.

</details>

**Ask:** Implement using the descriptor protocol. What's the gotcha with instance-level storage?

<details>
<summary>✅ Expected Signals</summary>

```python
class IntField:
    def __set_name__(self, owner, name):
        self.name = name

    def __set__(self, instance, value):
        if not isinstance(value, int) or value < self.min:
            raise ValueError(f"{self.name} must be >= {self.min}")
        instance.__dict__[self.name] = value  # Store on INSTANCE, not self

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance.__dict__.get(self.name)
```

**Gotcha:** Descriptors live on the CLASS — storing on `self` means all instances share one value. Must store on `instance.__dict__`.

- Data descriptors (`__set__` defined) take priority over instance `__dict__`

</details>

<details>
<summary>🔗 Follow-up</summary>

- How Pydantic v2 uses descriptors + slots
- `__delete__` for descriptor cleanup
- `property` as a built-in descriptor
- Django `Field` descriptor implementation

</details>

---

## PY-H8 · Auto-Registering Plugins Without Import

**Concept:** Metaclass-based plugin registration systems

<details>
<summary>📋 Scenario</summary>

Plugins in `plugins/` directory. Each defines a class inheriting `BasePlugin`. Every new plugin must be manually added to `REGISTRY` in `__init__.py`. Devs forget → plugins silently don't load.

</details>

**Ask:** Design auto-registration so defining a subclass registers it. No manual list.

<details>
<summary>✅ Expected Signals</summary>

```python
class BasePlugin:
    _registry = {}

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        if not inspect.isabstract(cls):  # Don't register abstract bases
            cls._registry[cls.__name__] = cls
```

**Discovery:** `importlib` + `pkgutil.walk_packages()` to auto-import all modules in `plugins/` → triggers class creation and auto-registration.

- `__init_subclass__` (3.6+) preferred over metaclasses for most registration
- **Gotcha:** abstract base plugins should NOT register themselves

</details>

<details>
<summary>🔗 Follow-up</summary>

- `entry_points` in `pyproject.toml` for external plugins
- `abc.ABCMeta` combined with registration
- `__init_subclass__` kwargs for plugin metadata
- Django's `AppConfig.ready()` as a real-world pattern

</details>

---

## PY-H9 · Calling a C Library Without Writing C

**Concept:** `ctypes`/`cffi` for calling C libraries

<details>
<summary>📋 Scenario</summary>

Vendor supplies a `.so`/`.dll` for hardware encryption. C signature:

```c
int encrypt(const char* input, size_t len, char* output, size_t* out_len);
```

Dev tries `ctypes` but gets segfaults on certain inputs.

</details>

**Ask:** Correctly bind this function. Why is it segfaulting? When would you use `cffi` instead?

<details>
<summary>✅ Expected Signals</summary>

**Segfault causes:**
- Wrong `argtypes`/`restype` declaration (default is `c_int` for everything)
- Not allocating the output buffer
- Passing Python string where `c_char_p` expects bytes

```python
lib.encrypt.argtypes = [c_char_p, c_size_t, c_char_p, POINTER(c_size_t)]
lib.encrypt.restype = c_int
output = create_string_buffer(1024)
out_len = c_size_t()
lib.encrypt(input_bytes, len(input_bytes), output, byref(out_len))
```

**`cffi` advantages:**
- `ffi.cdef()` parses C header directly (less manual type mapping)
- Better error messages
- ABI and API modes
- Works with PyPy

- `ctypes` releases the GIL during C calls by default

</details>

<details>
<summary>🔗 Follow-up</summary>

- `cffi` API mode vs ABI mode
- `pybind11` for C++ (more Pythonic)
- Memory management (who frees the output buffer?)
- `ctypes.Structure` for complex structs
- Cython as an alternative

</details>

---

## PY-H10 · The Hot Loop That Needed 10x Speedup

**Concept:** Profiling and optimization — `cProfile`, `line_profiler`, algorithmic vs constant-factor

<details>
<summary>📋 Scenario</summary>

Data pipeline: 10M records, `for` loop takes 45 seconds. `multiprocessing` gets 12s (4 cores) — target is 2 seconds. Profiling: 80% of time in one function doing string parsing with regex.

</details>

**Ask:** Walk through your optimization approach.

<details>
<summary>✅ Expected Signals</summary>

| Step | Action |
|------|--------|
| 1 | `cProfile` to confirm bottleneck function |
| 2 | `line_profiler` (`@profile`) to find the hot line |
| 3 | **Algorithm first:** can regex be replaced with `str.split()`/`str.find()`? (Often 5-10x faster) |
| 4 | Pre-compile regex (`re.compile()`), non-capturing groups, avoid catastrophic backtracking |
| 5 | Batch with `pandas` vectorized string ops or rewrite hot function in Cython/C |
| 6 | `str.translate()` + `str.maketrans()` for character-level transforms (C-speed) |

**Hierarchy:** algorithm > data structure > language-level optimization > C extension

</details>

<details>
<summary>🔗 Follow-up</summary>

- `scalene` profiler (line-level CPU + memory + GPU)
- `mypyc` for compiling type-annotated Python to C
- `polars` vs `pandas` for string operations
- `re2` for guaranteed linear-time regex

</details>

---

## PY-H11 · Rate-Limiting Upstream API Calls Across Workers

**Concept:** Concurrency patterns — producer-consumer with asyncio, semaphore-based rate limiting

<details>
<summary>📋 Scenario</summary>

Async service calls external AI API: 100 req/s limit. 500 concurrent requests. `asyncio.Semaphore(100)` limits concurrency but not rate — 100 fire instantly, then 100 more → burst-then-pause → 429s.

</details>

**Ask:** Design a true rate limiter (100 req/s sustained) using asyncio primitives.

<details>
<summary>✅ Expected Signals</summary>

**Key insight:** `Semaphore` controls **concurrency** (how many at once), not **rate** (how many per second).

**Token bucket:**
```python
async def token_refiller(queue):
    while True:
        await asyncio.sleep(0.01)  # 1 token per 10ms = 100/s
        try:
            queue.put_nowait(True)
        except asyncio.QueueFull:
            pass

# Consumer: await queue.get() before each API call
```

**Multi-worker:** Redis-based rate limit (can't share asyncio primitives across processes)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Distributed rate limiting with Redis `MULTI`/`EXEC`
- Leaky bucket vs token bucket
- Backpressure propagation (return 503 to callers)
- `asyncio.TaskGroup` for structured concurrency

</details>

---

## PY-H12 · The Dependency That Broke the Build

**Concept:** Python packaging — pyproject.toml, wheels, editable installs, dependency resolution

<details>
<summary>📋 Scenario</summary>

Three issues:
1. `pip install -e .` fails — `ModuleNotFoundError` for a package in `src/`
2. Different `numpy` version than CI despite identical `requirements.txt`
3. Pinning `numpy==1.24.0` → 10-minute pip resolve → failure

</details>

**Ask:** Diagnose all three. How does pip's dependency resolver work?

<details>
<summary>✅ Expected Signals</summary>

| Issue | Cause | Fix |
|-------|-------|-----|
| `src` layout not found | Missing `[tool.setuptools.packages.find] where = ["src"]` | Add to pyproject.toml |
| Different versions | `requirements.txt` doesn't pin transitive deps | `pip-compile` from `pip-tools` or `uv pip compile` |
| Resolve timeout | Backtracking on conflicting constraints | `pip install --dry-run` or `pipdeptree` to find conflict |

- Knows the difference between `build-system.requires` and project `dependencies`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `uv` as a fast resolver/installer
- PEP 517/518 build system
- `hatchling` vs `setuptools` vs `flit`
- `--constraint` files
- Wheel caching and `--no-build-isolation`

</details>

---

## PY-H13 · The Type Checker Found the Bug You Didn't

**Concept:** Type system advanced — Protocol, TypeVar, ParamSpec, overload

<details>
<summary>📋 Scenario</summary>

A `@retry(max_attempts=3)` decorator: `mypy` says return type is `Callable[..., Any]`, losing the original function's signature. IDE shows no parameters or return type.

</details>

**Ask:** How do you type this decorator to preserve the wrapped function's signature?

<details>
<summary>✅ Expected Signals</summary>

```python
from typing import ParamSpec, TypeVar, Callable

P = ParamSpec("P")
R = TypeVar("R")

def retry(max_attempts: int) -> Callable[[Callable[P, R]], Callable[P, R]]:
    def decorator(func: Callable[P, R]) -> Callable[P, R]:
        @functools.wraps(func)
        def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            ...
        return wrapper
    return decorator
```

- `ParamSpec` (PEP 612) preserves parameter types through the decorator
- `@overload` for decorators with optional args (bare `@retry` vs `@retry(max_attempts=3)`)
- `Protocol` for structural typing that mypy can check

</details>

<details>
<summary>🔗 Follow-up</summary>

- `TypeVarTuple` (PEP 646) for variadic generics
- `Concatenate` for adding parameters
- `typing.reveal_type()` for debugging
- `Protocol` with `@runtime_checkable`

</details>

---

## PY-H14 · The Cache That Became an RCE

**Concept:** Pickling security risks and alternatives

<details>
<summary>📋 Scenario</summary>

ML predictions cached in Redis via `pickle.dumps()` / `pickle.loads()`. Security audit: shared Redis → any compromised service can craft a malicious pickle payload → arbitrary code execution on deserialize.

</details>

**Ask:** How does pickle RCE work, and what's the mitigation?

<details>
<summary>✅ Expected Signals</summary>

**Attack:** `pickle.loads()` calls `__reduce__()` during deserialization, which can execute arbitrary callables:

```python
class Exploit:
    def __reduce__(self):
        return (os.system, ("malicious_command",))
```

**Mitigations:**

| # | Approach | Detail |
|---|----------|--------|
| 1 | Use `json`/`msgpack` | Fastest fix for simple data |
| 2 | HMAC-sign payloads | Verify signature before loading |
| 3 | Custom `Unpickler` | `find_class()` override to whitelist classes |
| 4 | Redis ACLs | Namespace keys per service |
| 5 | `safetensors` format | For ML models specifically |

- `yaml.load()` without `Loader=SafeLoader` has the same vulnerability class

</details>

<details>
<summary>🔗 Follow-up</summary>

- `safetensors` vs `pickle` for PyTorch/HuggingFace models
- `shelve` module (uses pickle internally)
- `cattrs` for structured serialization
- `__reduce_ex__` protocol

</details>

---

## PY-H15 · The Worker That Wouldn't Die

**Concept:** Signal handling and graceful shutdown in services

<details>
<summary>📋 Scenario</summary>

Python service in Kubernetes. SIGTERM on rolling deploy → event loop exits immediately without draining. Users report incomplete operations — service killed mid-task.

</details>

**Ask:** Implement proper graceful shutdown for an asyncio service with HTTP requests and background workers.

<details>
<summary>✅ Expected Signals</summary>

**Shutdown sequence:**
1. Stop accepting new requests (health probe returns unhealthy)
2. `await` in-flight requests with timeout (e.g., 25s)
3. Cancel background tasks with `task.cancel()` — task handles `CancelledError` for cleanup
4. Close DB pools, HTTP sessions

```python
loop.add_signal_handler(signal.SIGTERM, shutdown_handler)
```

**Gotchas:**
- `signal.signal()` handler runs in main thread — in asyncio, use `loop.add_signal_handler()` to avoid re-entrancy
- `SIGKILL` can't be caught — that's the hard deadline
- `terminationGracePeriodSeconds` in K8s must exceed your drain time

</details>

<details>
<summary>🔗 Follow-up</summary>

- `asyncio.shield()` for critical sections that shouldn't be cancelled
- `atexit` module limitations (doesn't run on SIGKILL)
- Kubernetes `preStop` hook for extra drain time
- `systemd` notify protocol for readiness

</details>

---
