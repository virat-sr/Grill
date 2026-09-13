# JavaScript / TypeScript — Medium

> 15 scenario-based questions testing trade-off awareness, async edge cases, and real-world JS/TS pain points.

---

## JS-M1 · Silent Promise Failures

**Concept:** Promise chaining and error handling

<details>
<summary>📋 Scenario</summary>

Your analytics dashboard fires 5 API calls via `Promise.all`. One call fails silently — no error logged, no fallback triggered. The dashboard shows stale data for that panel. The team only discovers it from a user complaint 3 days later.

```js
fetchPanelData().then(handleData) // no .catch() anywhere
```

</details>

**Ask:** Why did the failure go silent, and how do you redesign this so partial failures are both visible and recoverable?

<details>
<summary>✅ Expected Signals</summary>

- Unhandled promise rejection — no `.catch()` or second arg to `.then()`
- Use `Promise.allSettled` for independent calls so one failure doesn't kill all
- Inspect each result's `status` field (`fulfilled` / `rejected`)
- Global `unhandledrejection` listener as a **safety net**, not a fix
- `.catch()` returns a resolved promise so chaining after it continues

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Promise.any` vs `Promise.race` semantics
- `AggregateError`
- Unhandled rejection tracking: Node `process.on('unhandledRejection')` vs browser

</details>

---

## JS-M2 · Await in a Loop

**Concept:** Async/await pitfalls — sequential vs parallel execution

<details>
<summary>📋 Scenario</summary>

A data migration script processes 500 records. Each needs an API call:

```js
for (const r of records) {
  await processRecord(r); // Sequential! 25 minutes total.
}
```

The API can handle 10 concurrent requests.

</details>

**Ask:** Why is it slow, and what are your options — with their trade-offs?

<details>
<summary>✅ Expected Signals</summary>

- `await` in a `for` loop is sequential — each call waits for the previous one
- **Full parallel:** `Promise.all(records.map(r => processRecord(r)))`
- **Batched:** `Promise.all` on chunks of 10, or a semaphore pattern
- Risks of full parallel: rate limits, memory, one failure rejects all
- `for await...of` is for async iterables, **not** a parallelism tool

</details>

<details>
<summary>🔗 Follow-up</summary>

- Concurrency control with `p-limit` or manual semaphore
- Backpressure in streams
- Generator-based batching

</details>

---

## JS-M3 · Event Listener Leak

**Concept:** Event delegation

<details>
<summary>📋 Scenario</summary>

A SPA renders a product grid. Each of 200 product cards attaches its own `click` handler in `useEffect`. After 10 navigations, Chrome DevTools shows 2000 detached listeners and the page is sluggish.

</details>

**Ask:** How would you fix this, and what's the structural change to prevent it?

<details>
<summary>✅ Expected Signals</summary>

- **Event delegation:** single listener on the parent container, use `event.target.closest('.product-card')` to identify which card
- Eliminates per-element listeners entirely
- For existing code: `useEffect` cleanup must call `removeEventListener` with the **same function reference**
- Anonymous functions in `addEventListener` can't be removed — must store the reference

</details>

<details>
<summary>🔗 Follow-up</summary>

- `AbortController` with `signal` option on `addEventListener` for bulk cleanup
- Passive event listeners for scroll perf
- `MutationObserver` as an alternative for dynamic content

</details>

---

## JS-M4 · Resize Handler Jank

**Concept:** Debouncing and throttling

<details>
<summary>📋 Scenario</summary>

A data visualization resizes its canvas on `window.resize`. The handler recalculates layout and redraws (~15ms). During a window drag, `resize` fires 60+ times/second → visible frame drops and CPU spike.

</details>

**Ask:** Debounce or throttle — which one here, and why? Implement it.

<details>
<summary>✅ Expected Signals</summary>

| Technique | Use when | Behavior |
|-----------|----------|----------|
| **Throttle** | Resize, scroll | Periodic updates during the action |
| **Debounce** | Search input | Wait until action stops |

- Throttle here — you want periodic updates during the drag, not just one at the end
- Implement with `requestAnimationFrame` or a manual flag
- Knows `leading` vs `trailing` edge execution
- **Bonus:** `ResizeObserver` as the native solution

</details>

<details>
<summary>🔗 Follow-up</summary>

- `requestAnimationFrame` as a natural throttle at display refresh rate
- `ResizeObserver` vs `resize` event
- `IntersectionObserver` for visibility-based work

</details>

---

## JS-M5 · Expensive Recomputation

**Concept:** Memoization

<details>
<summary>📋 Scenario</summary>

A search results page computes relevance scores client-side (~2ms per item, 500 items). Pure but expensive. Users notice lag every time they switch tabs and return — the entire list re-scores even though data hasn't changed.

</details>

**Ask:** How do you memoize this correctly, and what's the cache invalidation strategy?

<details>
<summary>✅ Expected Signals</summary>

- Memoize by input hash — `(query, resultId)` → score
- Simple: `Map` as a lookup cache
- `JSON.stringify` as a key is fragile (key order)
- Cache invalidation: clear on new search query, or use LRU with size limit
- Memoization only works for **pure functions**
- For React: `useMemo` with `[query, results]` deps
- Difference between memoizing the function vs memoizing the result

</details>

<details>
<summary>🔗 Follow-up</summary>

- `WeakMap`-based memoization for object keys (auto-GC)
- `lru-cache` patterns
- React Compiler auto-memoization
- When memoization hurts (cache overhead > computation cost)

</details>

---

## JS-M6 · DOM Metadata Without Memory Leaks

**Concept:** WeakMap and WeakSet use cases

<details>
<summary>📋 Scenario</summary>

A tooltip library stores metadata in `Map<HTMLElement, TooltipData>`. After elements are removed from the DOM (SPA navigation), the Map still holds references, preventing GC. Memory grows ~5MB/hour on an auto-refreshing dashboard.

</details>

**Ask:** How does `WeakMap` fix this, and what are its limitations?

<details>
<summary>✅ Expected Signals</summary>

- `WeakMap` holds keys **weakly** — when the DOM element is GC'd, the entry is automatically removed
- No memory leak

**Limitations:**
- Not iterable (`forEach`/`keys()`/`size` don't exist)
- Keys must be objects (not strings/numbers)

- `WeakSet` for the "has this element been initialized?" check without data
- Knows `WeakRef` + `FinalizationRegistry` for more advanced cleanup

</details>

<details>
<summary>🔗 Follow-up</summary>

- `FinalizationRegistry` for cleanup callbacks
- `WeakRef` for caches
- Why `WeakMap` keys can't be primitives (GC can't track them)

</details>

---

## JS-M7 · Validation With Proxy

**Concept:** Proxy and Reflect

<details>
<summary>📋 Scenario</summary>

A settings object is mutated from 15 different places. A bug sets `settings.maxRetries = -3`, causing infinite retry loops in production. Need runtime validation without refactoring all 15 mutation sites.

</details>

**Ask:** How would you use `Proxy` to add validation transparently?

<details>
<summary>✅ Expected Signals</summary>

```js
const validated = new Proxy(settings, {
  set(target, prop, value) {
    if (prop === 'maxRetries' && value < 0) throw new RangeError();
    return Reflect.set(target, prop, value);
  }
});
```

- Use `Reflect.set` inside the trap for correct default behavior
- Return `false` or throw from the trap to reject invalid values
- Transparent to consumers — no code changes at mutation sites
- Proxy is **not** recursive by default (nested objects need their own proxies)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Proxy performance overhead
- Revocable proxies (`Proxy.revocable`)
- Proxy for logging/observability
- Vue 3's reactivity system built on Proxy

</details>

---

## JS-M8 · Paginated API with Generators

**Concept:** Generators and iterators

<details>
<summary>📋 Scenario</summary>

An admin tool fetches paginated audit logs (100 pages × 50 records). Current code fetches all 5000 records upfront → 30-second spinner. Want to render records as they arrive, page by page.

</details>

**Ask:** How would you use an async generator to stream paginated data?

<details>
<summary>✅ Expected Signals</summary>

```js
async function* fetchPages(url) {
  let cursor = null;
  do {
    const { data, nextCursor } = await fetch(url + `?cursor=${cursor}`);
    yield data;
    cursor = nextCursor;
  } while (cursor);
}

for await (const page of fetchPages('/api/logs')) {
  renderPage(page);
}
```

- Lazy — only fetches next page when consumer is ready
- Knows `yield*` for delegating to sub-generators
- Iterator protocol: `next()` → `{ value, done }`
- Generators are **pull-based** (consumer drives), not push-based (like observables)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `AsyncIterator` protocol
- `ReadableStream` as an alternative
- Backpressure in generator patterns
- `Symbol.asyncIterator`

</details>

---

## JS-M9 · Reusable Config Builder

**Concept:** Currying and partial application

<details>
<summary>📋 Scenario</summary>

Logging library requires `log(level, service, message)`:

```js
log('info', 'auth-service', msg);
log('info', 'auth-service', msg2);
// Repeating first two args everywhere
```

</details>

**Ask:** Refactor using currying or partial application. What's the difference between the two?

<details>
<summary>✅ Expected Signals</summary>

| Approach | Example |
|----------|---------|
| **Partial application** | `const authLog = log.bind(null, 'info', 'auth-service')` |
| **Currying** | `log('info')('auth-service')('msg')` — each call returns a new function |

- Currying is a specific form of partial application (one arg at a time)
- `bind` or a closure is simpler than a generic `curry` utility for this case

</details>

<details>
<summary>🔗 Follow-up</summary>

- Generic `curry` implementation
- Placeholders in partial application
- Point-free style trade-offs
- Ramda/lodash `curry` behavior with variadic functions

</details>

---

## JS-M10 · CJS/ESM Interop Headache

**Concept:** Module patterns — ESM vs CommonJS conflicts

<details>
<summary>📋 Scenario</summary>

You add an ESM-only package (`got@13`) to a CommonJS Node.js project. The app crashes:

```
ERR_REQUIRE_ESM
```

Quick fix of `"type": "module"` in `package.json` breaks 20 other files that use `require()` and `__dirname`.

</details>

**Ask:** Walk through your options, with trade-offs for each.

<details>
<summary>✅ Expected Signals</summary>

| Option | Trade-off |
|--------|-----------|
| Dynamic `import()` from CJS | Returns a promise — changes call sites to async |
| CJS-compatible alternative or older version | May miss features/security fixes |
| Full ESM migration | `.mjs` or `"type": "module"` + fix `require` → `import`, `__dirname` → `import.meta.dirname` |
| Bundler that handles both | Added build step complexity |

- `__dirname` replacement: `import.meta.dirname` (Node 21+) or `fileURLToPath(import.meta.url)`
- This is one of the biggest pain points in the Node ecosystem

</details>

<details>
<summary>🔗 Follow-up</summary>

- Dual-package publishing (`exports` field with CJS + ESM)
- `.mjs`/`.cjs` extensions
- `tsconfig` `moduleResolution` settings
- Top-level await (ESM only)

</details>

---

## JS-M11 · Search Cancellation

**Concept:** AbortController for fetch

<details>
<summary>📋 Scenario</summary>

Search-as-you-type fires a `fetch` on every keystroke (after debounce). User types fast — 5 requests in flight. Responses arrive out of order: "reac" results overwrite "react" results. Debounce helps but doesn't eliminate the race.

</details>

**Ask:** How do you cancel stale requests, and what happens to an aborted fetch?

<details>
<summary>✅ Expected Signals</summary>

```js
let controller;

function search(query) {
  controller?.abort();
  controller = new AbortController();
  fetch(`/api/search?q=${query}`, { signal: controller.signal })
    .catch(e => { if (e.name !== 'AbortError') throw e; });
}
```

- Create one per request cycle, `abort()` before firing the next
- Aborted fetch throws `AbortError` — catch and **ignore** (don't show error UI)
- `signal.reason` for custom abort reasons
- Signal can be passed to multiple fetches to cancel a group

</details>

<details>
<summary>🔗 Follow-up</summary>

- `AbortSignal.timeout()` for deadline-based cancellation
- `AbortSignal.any()` for combining signals
- Using signal with `addEventListener` for cleanup
- React `useEffect` cleanup pattern with AbortController

</details>

---

## JS-M12 · Deep Clone Gone Wrong

**Concept:** `structuredClone` vs `JSON.parse(JSON.stringify)`

<details>
<summary>📋 Scenario</summary>

A form editor deep-clones config for "undo" snapshots:

```js
JSON.parse(JSON.stringify(config))
```

Then someone adds a `Date` → becomes a string. Then a `Map` → becomes `{}`. Then `undefined` → disappears.

</details>

**Ask:** What are the limitations of JSON round-tripping, and what's the modern fix?

<details>
<summary>✅ Expected Signals</summary>

| `JSON.parse(JSON.stringify)` | `structuredClone` |
|------------------------------|-------------------|
| ❌ Drops: `undefined`, functions, Symbol keys | ❌ Throws on functions and DOM nodes |
| ❌ Lossy: `Map`, `Set`, `RegExp`, `Date` | ✅ Handles all of these |
| ❌ Throws on circular references | ✅ Handles circular references |
| ✅ Available everywhere | ✅ All modern browsers + Node 17+ |

- If the object has methods, **neither** works — need a manual clone strategy

</details>

<details>
<summary>🔗 Follow-up</summary>

- Structured clone algorithm (what it covers)
- `structuredClone` with transferables
- Immutable data structures as an alternative (Immer)
- When shallow copy (`{...obj}`, `Object.assign`) is enough

</details>

---

## JS-M13 · Microtask Surprise

**Concept:** Microtask vs macrotask queue ordering

<details>
<summary>📋 Scenario</summary>

Developer expects `A, B, C, D` in order:

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
```

Actual output: **`A, D, C, B`**

</details>

**Ask:** Explain the execution order and the underlying queue model.

<details>
<summary>✅ Expected Signals</summary>

```
A  → sync (call stack)
D  → sync (call stack)
C  → microtask (Promise.then)
B  → macrotask (setTimeout)
```

1. Call stack executes sync code first (`A`, `D`)
2. ALL microtasks drain before the next macrotask
3. `queueMicrotask()` as the explicit API
4. `MutationObserver` callbacks are also microtasks

</details>

<details>
<summary>🔗 Follow-up</summary>

- `requestAnimationFrame` timing (before repaint, after microtasks)
- Starvation: infinite microtask loop blocks macrotasks and rendering
- Node.js `process.nextTick` vs `Promise` microtask ordering

</details>

---

## JS-M14 · Error Context Across Boundaries

**Concept:** Error handling patterns — custom errors

<details>
<summary>📋 Scenario</summary>

API layer catches fetch errors and re-throws them. UI shows "Something went wrong" for everything — network failures, 401s, 422 validation errors, 500s. Support can't distinguish types from logs because all errors are plain `Error` with just a message string.

</details>

**Ask:** Design an error hierarchy that lets both the UI and logging distinguish error types.

<details>
<summary>✅ Expected Signals</summary>

```js
class AppError extends Error {
  constructor(message, { status, retryable } = {}) {
    super(message);
    this.name = this.constructor.name;
    this.status = status;
    this.retryable = retryable;
  }
}
class NetworkError extends AppError { ... }
class AuthError extends AppError { ... }
class ValidationError extends AppError { ... }
```

- Set `this.name` for proper stack traces
- `instanceof` checks in catch block to route UI behavior
- `Error.captureStackTrace` is V8-only
- **TypeScript alternative:** discriminated union with a `kind` field

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Error.cause` (ES2022) for chaining errors
- `AggregateError` for multiple errors
- Error serialization across worker boundaries (`structuredClone` on errors)
- TypeScript `unknown` in catch blocks

</details>

---

## JS-M15 · Narrowing a Union Type

**Concept:** TypeScript generics and type narrowing

<details>
<summary>📋 Scenario</summary>

API returns a discriminated union:

```ts
type Response =
  | { type: 'user'; name: string }
  | { type: 'org'; orgName: string; members: number };
```

A dev accesses `response.name` without checking `type` first — TypeScript errors. They cast with `as User` to shut it up → runtime crash when it's actually an `Org`.

</details>

**Ask:** How do you safely narrow this, and how would you make the API response type-safe end-to-end?

<details>
<summary>✅ Expected Signals</summary>

- **Discriminated union:** check `response.type` in `if`/`switch` and TS auto-narrows
- Never `as` cast to suppress — it hides bugs
- **Exhaustiveness:** `default: never` check in switch (compile error if a new type is added but not handled)
- **End-to-end safety:** Zod/valibot runtime validation at the API boundary, infer TS type from schema (`z.infer<typeof schema>`)
- Knows `in` operator narrowing and type predicates (`function isUser(r): r is User`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `satisfies` operator (TS 4.9+)
- Branded types for IDs
- Template literal types
- `NoInfer` utility type
- Zod vs io-ts vs valibot

</details>

---
