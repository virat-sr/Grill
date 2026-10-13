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

