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

