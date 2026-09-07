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

