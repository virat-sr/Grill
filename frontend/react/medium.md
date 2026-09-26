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

