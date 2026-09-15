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

## JS-H6 · Service Worker Cache Strategy Gone Wrong

**Concept:** Service worker caching strategies and versioning

<details>
<summary>📋 Scenario</summary>

PWA uses "cache-first" strategy. You ship a critical security fix. Users are stuck on the old version for days. Force-refreshing doesn't help because the service worker itself is cached.

</details>

**Ask:** What went wrong, and design a caching strategy that balances offline performance with guaranteed update delivery.

<details>
<summary>✅ Expected Signals</summary>

**Problem:** "cache-first" for the SW's own assets → browser serves old SW from HTTP cache.

**Solution strategy:**

| Resource | Strategy |
|----------|----------|
| App shell | Stale-while-revalidate (serve cached, fetch update in background) |
| Critical API calls | Network-first |
| SW script itself | `Cache-Control: max-age=0` |
| Cache names | Version-stamped, old caches deleted in `activate` |

- `skipWaiting()` + `clients.claim()` for immediate activation
- UI prompt: "New version available, reload?" via `postMessage` from SW to client

</details>

<details>
<summary>🔗 Follow-up</summary>

- Workbox strategies and plugins
- Navigation preload
- Service worker lifecycle (`install → waiting → activate`)
- Background sync for offline mutations

</details>

---

## JS-H7 · Custom Async Iterable for Paginated API

**Concept:** Custom iterable/async iterable protocol

<details>
<summary>📋 Scenario</summary>

Paginated results (cursor-based). Current code: a `while` loop with `await fetch()` deeply nested with error handling, retry logic, and rate-limit backoff. 80 lines and untestable.

</details>

**Ask:** Refactor into an async iterable that works with `for await...of`. How does the protocol work under the hood?

<details>
<summary>✅ Expected Signals</summary>

```js
async function* fetchAll(url) {
  let cursor = null;
  do {
    const { items, nextCursor } = await fetchPage(url, cursor);
    yield* items;
    cursor = nextCursor;
  } while (cursor);
}

for await (const item of fetchAll('/api/data')) { ... }
```

**Protocol under the hood:**
1. `for await...of` calls `[Symbol.asyncIterator]()` once
2. Then `.next()` repeatedly, awaiting each result
3. Each returns `Promise<{ value, done }>`

- Cleanup via `.return()` for early break (generator's `finally` block runs)
- Error handling: throw inside generator propagates to consumer's try-catch

</details>

<details>
<summary>🔗 Follow-up</summary>

- `AsyncGenerator` `.return()` and `.throw()` semantics
- Backpressure in async iterables (producer faster than consumer)
- `ReadableStream` as async iterable (web streams API)
- Generator-based state machines

</details>

---

## JS-H8 · Proxy-Based Reactive State System

**Concept:** Proxy-based reactivity (how Vue 3 / MobX work under the hood)

<details>
<summary>📋 Scenario</summary>

Team built a lightweight state management lib using `Proxy` for auto-tracking dependencies. Works in dev but in production, computed values sometimes return stale data. Intermittent — only when two computed properties depend on each other through a shared reactive object.

</details>

**Ask:** Explain how Proxy-based reactivity tracks dependencies, and what causes the stale computation bug.

<details>
<summary>✅ Expected Signals</summary>

**How it works:**
- Proxy `get` trap records which reactive properties a computed function reads (dependency tracking)
- Proxy `set` trap triggers re-computation of dependents

**The bug — diamond dependency:**
```
    D
   / \
  B   C
   \ /
    A
```

When D changes → B recomputes → triggers A → A reads C which hasn't recomputed yet (**stale**)

**Fix:** Topological sort of dependency graph (compute in dependency order), or lazy evaluation (mark dirty, recompute on read). Vue 3: effects are lazy + dirty-flagged, re-evaluated on access, with a scheduler that batches updates.

- `Proxy` only traps own properties — nested objects need recursive proxying

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Reflect` API in Proxy traps (why `Reflect.get(target, prop, receiver)` preserves `this`)
- `Proxy.revocable` for cleanup
- Vue 3's `effectScope()` for cleanup
- Signals (Solid.js, TC39 proposal)

</details>

---

## JS-H9 · Stack Overflow in Deep Recursion

**Concept:** Tail call optimization and recursion limits

<details>
<summary>📋 Scenario</summary>

Tree-flattening utility works on small datasets but crashes with "Maximum call stack size exceeded" on a 15,000+ level deep category tree.

</details>

**Ask:** Why doesn't tail call optimization save you here, and what are your options?

<details>
<summary>✅ Expected Signals</summary>

- TCO is in ES2015 spec but **only Safari implements it** — V8/SpiderMonkey never shipped it
- Even if TCO existed, most recursive flattens aren't in proper tail position (they do work after the recursive call)

**Options:**

| Approach | Mechanism |
|----------|-----------|
| Iterative with explicit stack | `while (stack.length)` — moves call stack to heap |
| Trampoline pattern | Return a thunk, loop calls it |
| `Array.flat(Infinity)` | If structure is already nested arrays |

- Knows the difference between *tail position* and "tail recursive" (accumulator pattern)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Continuation-passing style (CPS)
- Trampoline libraries
- V8's `--harmony-tailcalls` (removed) and why the V8 team rejected TCO
- STC (Syntactic Tail Calls) proposal

</details>

---

## JS-H10 · WeakRef for In-Memory Cache Eviction

**Concept:** WeakRef and FinalizationRegistry for cache invalidation

<details>
<summary>📋 Scenario</summary>

App caches parsed config objects in a `Map<string, ParsedConfig>`. As users open/close projects, old configs stay forever — slow memory leak. TTL-based eviction is unreliable (some configs used sporadically).

</details>

**Ask:** Design this cache using `WeakRef` and `FinalizationRegistry`. What are the gotchas?

<details>
<summary>✅ Expected Signals</summary>

```js
const cache = new Map();
const registry = new FinalizationRegistry(key => cache.delete(key));

function set(key, value) {
  cache.set(key, new WeakRef(value));
  registry.register(value, key);
}

function get(key) {
  const ref = cache.get(key);
  return ref?.deref(); // undefined if GC'd
}
```

**Gotchas:**
1. GC timing is non-deterministic — entry might be collected between creation and first use
2. `FinalizationRegistry` callback may **never** run (not guaranteed)
3. Don't hold a strong reference to the value inside the finalizer callback
4. This is a **best-effort cache**, not a correctness mechanism

</details>

<details>
<summary>🔗 Follow-up</summary>

- `WeakMap` vs `WeakRef` (WeakMap keys are weakly held, different use case)
- `FinalizationRegistry` cleanup timing
- LRU cache as an alternative (bounded, deterministic)
- When NOT to use WeakRef (don't use for resource cleanup that *must* happen)

</details>

---

## JS-H11 · BigInt Precision in Financial Calculations

**Concept:** BigInt edge cases in financial/monetary code

<details>
<summary>📋 Scenario</summary>

Fintech app calculates compound interest on large balances. Customer reports $0.01 more interest than expected. Code uses `Number`: `balance * (1 + rate) ** periods`. Switching to `BigInt` naively breaks because `BigInt` doesn't support decimals.

</details>

**Ask:** How do you correctly handle monetary math in JavaScript?

<details>
<summary>✅ Expected Signals</summary>

**Fixed-point arithmetic:** Store amounts in cents (or basis points) as `BigInt`.

```js
// $10,000,000.00 → 1000000000n cents
```

All math in integer cents, convert to dollars only for display.

**Pitfalls:**

| Issue | Detail |
|-------|--------|
| Can't mix types | `1n + 1` throws |
| Division truncates | `7n / 2n === 3n` — implement rounding manually |
| JSON serialization | `JSON.stringify()` throws on BigInt — need a replacer |
| No `Math.pow` | Use `**` operator instead |
| Loose equality | `1n == 1` ✅ but `1n === 1` ❌ |

- Alternative: `decimal.js` or `dinero.js`
- Knows the IEEE 754 problem: `0.1 + 0.2 !== 0.3`

</details>

<details>
<summary>🔗 Follow-up</summary>

- TC39 Decimal proposal
- `Intl.NumberFormat` for display
- Banker's rounding (round half to even)
- Fixed-point vs floating-point in financial systems

</details>

---

## JS-H12 · Prototype Pollution Attack

**Concept:** Prototype pollution as a security vulnerability

<details>
<summary>📋 Scenario</summary>

Express API accepts user JSON and deep-merges it into a config object. A pen-tester submits:

```json
{ "__proto__": { "isAdmin": true } }
```

Now `Object.prototype.isAdmin` returns `true` globally → admin access across all requests.

</details>

**Ask:** Explain the attack vector, the blast radius, and how to prevent it. Reference real CVEs.

<details>
<summary>✅ Expected Signals</summary>

**Attack:** `deepMerge` recursively copies properties. `__proto__` (or `constructor.prototype`) pollutes `Object.prototype` — every object in the process inherits the injected property.

**Blast radius:** Global. Every `obj.isAdmin` check using truthiness is compromised.

**Real CVEs:**
- lodash `< 4.17.12` (CVE-2019-10744)
- jQuery `$.extend` deep (CVE-2019-11358)
- minimist

**Prevention:**
1. Reject keys `__proto__`, `constructor`, `prototype` in merge functions
2. `Object.create(null)` for config objects (no prototype)
3. `Map` instead of plain objects for user-controlled keys
4. Freeze `Object.prototype` (breaks badly-written libraries)
5. Schema-validate input before merge

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Object.create(null)` as safe dictionary
- `Object.hasOwn()` vs `hasOwnProperty()`
- Supply-chain attacks via nested dependency pollution
- `--frozen-intrinsics` proposal

</details>

---

## JS-H13 · Tree-Shaking Failure Shipping Dead Code

**Concept:** Bundle tree-shaking failures and side effects

<details>
<summary>📋 Scenario</summary>

```js
import { debounce } from 'big-utils'; // only need this one function
```

Bundle analysis shows the entire 200KB included. The library has `"sideEffects": false` and uses ESM. Yet tree-shaking doesn't work.

</details>

**Ask:** What are the common reasons tree-shaking fails despite ESM + `sideEffects: false`?

<details>
<summary>✅ Expected Signals</summary>

**Common causes:**
1. Barrel file re-exports everything through side-effectful code (decorators, top-level `Object.assign`, polyfill imports)
2. CommonJS interop — any `require()` in the chain makes the module opaque
3. Imported function references module-level state/closures pulling in other functions
4. Bundler can't statically prove a function call is side-effect-free (IIFE wrapper around class definitions)

**Debug:**
- `webpack-bundle-analyzer`
- `stats.json` "reasons" array
- Rollup's `--treeshake.moduleSideEffects` flag

**Fix:** Deep imports (`import debounce from 'big-utils/debounce'`) or switch to a library with individual ESM files.

</details>

<details>
<summary>🔗 Follow-up</summary>

- `/*#__PURE__*/` annotation for Terser/Webpack
- `package.json` `exports` field for subpath exports
- Rollup vs Webpack tree-shaking differences
- `sideEffects` per-file granularity

</details>

---

## JS-H14 · TypeScript Type-Level Programming

**Concept:** Advanced TypeScript — conditional types, mapped types, template literal types

<details>
<summary>📋 Scenario</summary>

API client is hand-typed: 40 endpoint functions, each duplicating URL path, method, request body type, and response type. When the backend adds a field, someone forgets to update the TS type. Want a single source of truth — a route map type.

</details>

**Ask:** Design the type system. Show how conditional types and mapped types derive fetch functions from a route definition.

<details>
<summary>✅ Expected Signals</summary>

```ts
type Routes = {
  'GET /users': { response: User[] };
  'POST /users': { body: CreateUser; response: User };
};

// Extract method from route key
type Method<T> = T extends `${infer M} ${string}` ? M : never;

// Generate fetcher signatures
type Fetchers = {
  [K in keyof Routes]: (
    body: Routes[K] extends { body: infer B } ? B : void
  ) => Promise<Routes[K]['response']>;
};
```

- Uses `infer`, `extends`, `keyof`, `in`, `Omit`/`Pick` utility types
- Conditional types for optional body (GET has no body)
- This is what **tRPC** and **Hono** do — derive client types from server definitions

</details>

<details>
<summary>🔗 Follow-up</summary>

- `satisfies` operator for type narrowing
- Branded types for IDs (`UserId` vs `OrderId`)
- Zod for runtime + compile-time validation
- Type-level arithmetic (tuple length counting)
- `NoInfer<T>` utility type

</details>

---

## JS-H15 · Diagnosing Long Tasks and Layout Thrashing

**Concept:** Performance profiling — reflow/repaint, long tasks, LoAF API

<details>
<summary>📋 Scenario</summary>

Dashboard "Refresh All" button updates 50 chart components. 3-second freeze. Performance tab shows one long task at 2800ms. Profiling: `Layout` taking 70% — forced synchronous layout in a loop.

</details>

**Ask:** What is layout thrashing, how do you identify it in a flame chart, and how do you fix it?

<details>
<summary>✅ Expected Signals</summary>

**Layout thrashing:** Reading a layout property (e.g., `offsetHeight`, `getBoundingClientRect()`) after writing a style/DOM change forces the browser to recalculate layout synchronously — in a loop, this happens on **every iteration**.

**Flame chart signature:** Interleaved purple (Layout) and green (Script) blocks instead of one batch.

**Fixes:**

| Approach | How |
|----------|-----|
| Read-write separation | Batch all reads first, then all writes |
| `requestAnimationFrame` | Defer DOM writes to next frame |
| `FastDOM` library | Automated read/write batching |
| Compositor-only properties | Use `transform`/`opacity` for animations (no layout) |
| Virtualize | Skip off-screen charts |

**Knows:**
- Layout (geometry) vs Paint (visual) vs Composite (GPU-only)
- `PerformanceObserver` with `'long-animation-frame'` (LoAF) for field monitoring

</details>

<details>
<summary>🔗 Follow-up</summary>

- `content-visibility: auto` for off-screen rendering skip
- `will-change` and its memory cost
- `ResizeObserver` vs polling `offsetHeight`
- Core Web Vitals (INP replacing FID)
- `scheduler.yield()` for breaking up long tasks

</details>

---
