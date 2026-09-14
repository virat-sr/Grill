# JavaScript / TypeScript — Hard

> Deep internals, performance, security, and architecture.  
> SDE3 must know what breaks at scale.

---

## JS-H1 · Microtask vs Macrotask Ordering

**Concept:** Event loop internals — microtask/macrotask execution order

<details>
<summary>📋 Scenario</summary>

Production bug: "notifications appear before the data they reference." Investigating:

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
queueMicrotask(() => console.log('D'));
setTimeout(() => console.log('E'), 0);
Promise.resolve().then(() => console.log('F'));
console.log('G');
```

The dev assumed `B` would print before `C` because `setTimeout` was called first.

</details>

**Ask:** What is the exact output order, and why? Then: if we wrap the Promise callbacks in `requestAnimationFrame`, how does the order change?

<details>
<summary>✅ Expected Signals</summary>

```
A G C D F B E
```

| Phase | Output | Why |
|-------|--------|-----|
| Synchronous | A, G | Call stack runs first |
| Microtasks | C, D, F | Promises and `queueMicrotask` drain completely |
| Macrotasks | B, E | One per turn |

- `rAF` runs before the next paint but after microtasks and before macrotasks — but only if a paint is scheduled
- Microtask queue drains completely before yielding → can starve rendering if chaining more microtasks

</details>

<details>
<summary>🔗 Follow-up</summary>

- Microtask starvation (infinite `.then()` chain blocks rendering)
- `scheduler.postTask()` priority levels
- Node.js event loop phases vs browser event loop

</details>

---

## JS-H2 · Prototype Chain Performance Trap

**Concept:** Prototype chain lookup cost and manipulation

<details>
<summary>📋 Scenario</summary>

A plugin system extends a base class. For hot-patching, `BasePlugin.prototype` is modified at runtime — adding/removing methods dynamically. After 50+ plugins load, method calls on plugin instances become **10x slower** in profiling.

</details>

**Ask:** Why does runtime prototype mutation cause this slowdown, and how do you redesign it?

<details>
<summary>✅ Expected Signals</summary>

- V8 optimizes property access using **hidden classes** (shapes/maps)
- Mutating a prototype after objects are created **invalidates the inline cache** for every object sharing that prototype → falls back to dictionary-mode lookups
- **Fix:** composition (strategy pattern) — plugins get a methods map, dispatch through a stable interface
- Or: **freeze** the prototype after setup so V8 can optimize confidently
- `Object.setPrototypeOf()` is even worse (changes the shape of the object itself)

</details>

<details>
<summary>🔗 Follow-up</summary>

- V8 hidden classes and transitions
- Monomorphic vs polymorphic vs megamorphic call sites
- `%HasFastProperties()` V8 debug intrinsic

</details>

---

## JS-H3 · V8 Deoptimization in Hot Loops

**Concept:** V8 hidden classes and de-optimization

<details>
<summary>📋 Scenario</summary>

Analytics dashboard renders 100K data points. The rendering function is fast initially but after a few minutes of live updates, the same function becomes **20x slower**. Chrome DevTools shows frequent "deopt" events.

</details>

**Ask:** What causes V8 to de-optimize a previously JIT-compiled function, and how do you prevent it?

<details>
<summary>✅ Expected Signals</summary>

- V8's TurboFan compiles based on type feedback
- If a function sees `{x: number, y: number}` 10K times then suddenly gets `{x: number, y: string}`, the compiled code is invalidated

**Common causes:**
- Objects created in different orders → different hidden classes
- Polymorphic array element types (mixed ints and floats)
- `try-catch` in hot paths (older V8)

**Fix:**
- Consistent object shapes (always initialize all properties in same order)
- Avoid mixing types in arrays
- Use typed arrays for numeric data (`Float64Array`)
- Knows monomorphic → polymorphic → megamorphic = dictionary lookup

</details>

<details>
<summary>🔗 Follow-up</summary>

- `--trace-deopt` and `--trace-opt` V8 flags
- Inline caches (ICs)
- `%OptimizeFunctionOnNextCall()` V8 intrinsic for benchmarking

</details>

---

## JS-H4 · Memory Leak from Detached DOM Trees

**Concept:** Memory leaks — detached DOM nodes held by closures and event listeners

<details>
<summary>📋 Scenario</summary>

Users of your SPA report 2GB memory after 8 hours. Heap snapshots show thousands of "Detached HTMLDivElement" nodes. The app's tab system should destroy DOM on close, but doesn't.

</details>

**Ask:** Walk through how you'd diagnose this, name the three most common causes, and fix it.

<details>
<summary>✅ Expected Signals</summary>

**Diagnosis:**
Chrome DevTools → Memory → Heap Snapshot → filter "Detached" → check retainer tree

**Three common causes:**

| # | Cause | Fix |
|---|-------|-----|
| 1 | Event listeners on `window`/`document` not removed on unmount | Cleanup in component teardown |
| 2 | Closures in `setTimeout`/`setInterval` referencing DOM nodes | Clear intervals on teardown |
| 3 | Global maps/caches (`Map<id, DOMElement>`) never cleaned | Delete cache entries on teardown |

**3-snapshot technique:** snapshot → action → snapshot → undo → snapshot. Leaked objects appear in snapshot 3 but not 1.

</details>

<details>
<summary>🔗 Follow-up</summary>

- `WeakRef` for DOM caches
- `FinalizationRegistry` for cleanup callbacks
- `MutationObserver` disconnect
- Chrome DevTools "Allocation timeline" view

</details>

---

## JS-H5 · SharedArrayBuffer Race Condition

**Concept:** SharedArrayBuffer and Atomics for web worker coordination

<details>
<summary>📋 Scenario</summary>

App offloads image processing to 4 web workers sharing a `SharedArrayBuffer` pixel buffer. Workers process different regions but boundary rows overlap by 1px for blending. Users report visible "tearing" artifacts — different runs produce different artifacts.

</details>

**Ask:** What causes the tearing, and how do you fix it without serializing all work to one thread?

<details>
<summary>✅ Expected Signals</summary>

- Classic **data race:** two workers read-modify-write the same boundary pixels without synchronization
- `SharedArrayBuffer` gives shared memory but **no implicit locking**

**Fixes:**
1. `Atomics.wait()` / `Atomics.notify()` as a barrier — all workers process non-boundary rows first, then wait, then process boundaries sequentially
2. `Atomics.compareExchange()` for per-pixel CAS
3. Double-buffer — each worker writes to its own buffer, coordinator merges boundaries

- `SharedArrayBuffer` requires `Cross-Origin-Isolation` headers (`COOP` + `COEP`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Atomics.waitAsync()` (non-blocking, main thread safe)
- Lock-free vs lock-based concurrent data structures in JS
- `Cross-Origin-Isolation` and its impact on `window.opener`

</details>

---

