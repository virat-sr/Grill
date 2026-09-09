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

