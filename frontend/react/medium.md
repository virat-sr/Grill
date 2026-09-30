# React — Medium

> 15 scenario-based questions testing trade-off awareness, debugging instincts, and pattern selection for an SDE3 React role.

---

## RE-M1 · Stale Profile After Fast Navigation

**Concept:** useEffect cleanup and race conditions

<details>
<summary>📋 Scenario</summary>

User profile page fetches data in `useEffect` with `userId` in the dependency array. QA reports: rapidly clicking between profiles sometimes shows the wrong user's data — the previous fetch resolves after the current one and overwrites state.

</details>

**Ask:** Why does this happen, and how do you fix it without adding a loading blocker between navigations?

<details>
<summary>✅ Expected Signals</summary>

- **Race condition:** two in-flight requests, response order not guaranteed
- **Fix:** `AbortController` created inside the effect, `controller.abort()` in the cleanup return
- **Alternative:** boolean `ignore` flag set in cleanup so stale response is discarded
- Debouncing alone does NOT fix this — it only reduces frequency, not ordering

</details>

<details>
<summary>🔗 Follow-up</summary>

- `useEffect` cleanup timing on unmount vs dependency change
- React strict mode double-mount catching missing cleanups
- React Query/SWR automatic cancellation

</details>

---

## RE-M2 · useCallback Everywhere Made Things Worse

**Concept:** useMemo vs useCallback — when each actually helps

<details>
<summary>📋 Scenario</summary>

A performance-conscious dev wrapped every handler in `useCallback` and every derived value in `useMemo`. Profiling shows the component is now **slower** — more time in "React commit" phase. The memoized values are cheap computations like `fullName = first + ' ' + last`.

</details>

**Ask:** When does memoization help and when is it pure overhead?

<details>
<summary>✅ Expected Signals</summary>

| Hook | Helps when | Overhead when |
|------|-----------|---------------|
| `useMemo` | Expensive computations (filtering 10K items) | Cheap computations (`a + b`) |
| `useCallback` | Callback passed to `React.memo`-wrapped child or in another hook's deps | Parent re-renders child anyway |

- Memoization has a cost: comparison on every render + memory for cached value
- **Rule:** profile first, memoize second

</details>

<details>
<summary>🔗 Follow-up</summary>

- React Compiler (React 19+) auto-memoization making manual memo obsolete
- Referential equality traps in dependency arrays
- `useRef` as an alternative for stable callbacks

</details>

---

## RE-M3 · One Filter Change Re-Renders 30 Charts

**Concept:** Context API performance — re-render propagation

<details>
<summary>📋 Scenario</summary>

Dashboard stores `{ filters, user, theme, notifications }` in a single Context provider. Changing `notifications` (badge count) causes all 30 chart components to re-render because they consume the context for `filters`. Page visibly stutters.

</details>

**Ask:** How do you fix this without ripping out Context entirely?

<details>
<summary>✅ Expected Signals</summary>

- **Root issue:** *any* change to a context value re-renders ALL consumers of that context, regardless of which field they use
- **Fix:** split into separate contexts: `FilterContext`, `UserContext`, `NotificationContext`
- Each consumer subscribes only to what it reads
- Alternatively: memoize the context value with `useMemo` (only helps if the *value* didn't change)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `use-context-selector` for surgical subscriptions
- Zustand's selector model as a Context replacement
- React 19 `use()` hook behavior with Suspense

</details>

---

## RE-M4 · Order Form with 8 Interdependent Fields

**Concept:** useReducer for complex state machines

<details>
<summary>📋 Scenario</summary>

Order form: product, quantity, unit price, discount type (% or flat), discount value, tax rate, shipping method, total. Changing any field recalculates total. Currently: 8 `useState` calls and cascading `useEffect`s → double renders and occasional infinite loops.

</details>

**Ask:** How do you restructure this?

<details>
<summary>✅ Expected Signals</summary>

- Single `useReducer` with a reducer that computes derived state synchronously on each action
- **No `useEffect` for derived state** — compute in the reducer or during render via pure functions
- Explicit action types (`SET_QUANTITY`, `SET_DISCOUNT`) make transitions traceable
- Validation logic lives in the reducer, not scattered across effects
- **Code smell:** `useEffect` for state-derived-from-state

</details>

<details>
<summary>🔗 Follow-up</summary>

- State machine libraries (XState) for even more complex flows
- `useReducer` + Context as a mini-Redux
- Testing reducers as pure functions

</details>

---

## RE-M5 · Three Components Share the Same Fetch-Retry-Cache Logic

**Concept:** Custom hooks extraction

<details>
<summary>📋 Scenario</summary>

`UserProfile`, `TeamDashboard`, and `BillingPage` all share identical logic: loading state, error state, retry with exponential backoff, cache for 60s. Each has ~40 lines of duplicated `useEffect` + `useState` + `useRef` code.

</details>

**Ask:** Extract this into a reusable custom hook. What's the API surface?

<details>
<summary>✅ Expected Signals</summary>

```js
const { data, error, isLoading, retry } = useApiData(url, options?);
```

**Internals:**
- `useState` for data/error/loading
- `useRef` for cache (or module-level Map)
- `useEffect` with `AbortController` for fetch
- Retry logic with `setTimeout` and attempt counter
- Cache keyed on URL, TTL check before fetch

**Must handle:**
- Unmount during retry (clear timeout)
- URL change (abort + reset)
- Cache invalidation

</details>

<details>
<summary>🔗 Follow-up</summary>

- When to use React Query/SWR instead of a custom hook
- Testing custom hooks with `renderHook`
- Sharing cache across components via module scope vs Context

</details>

---

## RE-M6 · React.memo on a Chat Message List Made It Slower

**Concept:** React.memo and when it backfires

<details>
<summary>📋 Scenario</summary>

`ChatMessage` wrapped in `React.memo`. But each message receives `onReply={(msg) => handleReply(msg, userId)}` — a new arrow function every render. Now React.memo runs props comparison on every message, finds props changed, re-renders anyway — adding comparison cost with zero benefit.

</details>

**Ask:** How do you make `React.memo` actually work here, or should you remove it?

<details>
<summary>✅ Expected Signals</summary>

- **Stabilize the callback:** `useCallback` for `onReply`, or pass `messageId` and let the child call a stable handler
- For long lists: `React.memo` + stable props is worth it
- For short lists (<50 items): remove memo entirely — comparison cost exceeds render savings
- **Key insight:** memo with unstable props is *worse* than no memo

</details>

<details>
<summary>🔗 Follow-up</summary>

- `areEqual` custom comparator as second arg to `React.memo`
- React DevTools Profiler "Why did this render?"
- React Compiler making this manual dance unnecessary

</details>

---

