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

## RE-M7 · 3MB Editor Loads on Every Page

**Concept:** Code splitting with React.lazy and Suspense

<details>
<summary>📋 Scenario</summary>

App bundles Monaco Editor (3MB) for an AI playground page. Even users who never visit that page download the full bundle. First paint: 5s on mobile. Product wants < 2s.

</details>

**Ask:** How do you split this without breaking the user experience?

<details>
<summary>✅ Expected Signals</summary>

```jsx
const AIPlayground = React.lazy(() => import('./AIPlayground'));

<Suspense fallback={<Skeleton />}>
  <AIPlayground />
</Suspense>
```

- Monaco loads only when user navigates to that route
- Preload hint `<link rel="prefetch">` on hover/intent
- Consider lighter alternatives (CodeMirror 6 ~200KB)
- Suspense fallback should be a meaningful **skeleton**, not a spinner

</details>

<details>
<summary>🔗 Follow-up</summary>

- Route-based splitting with React Router `lazy`
- `webpack-bundle-analyzer` to find other bloat
- Prefetch strategies (on hover, on idle, on viewport intersection)

</details>

---

## RE-M8 · AI Chat Widget Crash Takes Down the Whole App

**Concept:** Error boundary strategy — granular boundaries

<details>
<summary>📋 Scenario</summary>

App has sidebar, main content, and AI chat widget. A malformed markdown chunk in a streamed AI response throws during render. One `ErrorBoundary` at the root → entire app shows "Something went wrong." User loses unsaved work.

</details>

**Ask:** Redesign the error boundary strategy.

<details>
<summary>✅ Expected Signals</summary>

- **Granular boundaries:** each panel gets its own `ErrorBoundary`
- Chat crash → "Chat unavailable, retry" in chat panel; sidebar and content continue
- Root boundary as last resort
- **Recovery:** change the boundary's `key` prop to remount the failed subtree on retry
- Error boundaries only catch render/lifecycle errors — event handlers and async code need `try/catch`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `react-error-boundary` library's `resetKeys` and `onReset`
- Error reporting to Sentry
- Error boundary + Suspense co-location for loading/error states

</details>

---

## RE-M9 · Async Validation Races on a Job Posting Form

**Concept:** Controlled forms with async server-side validation

<details>
<summary>📋 Scenario</summary>

Job posting form sends the description to an AI endpoint for bias detection (2-3 seconds). If the user edits during the check: (1) stale result overwrites current field's error state, (2) form feels frozen because submit is disabled during validation.

</details>

**Ask:** Design the validation flow so the form stays responsive and results are always for the current input.

<details>
<summary>✅ Expected Signals</summary>

- **Debounce** the async validation (500ms after typing stops)
- `AbortController` in a ref — cancel previous check before starting a new one
- **Per-field** validation state (not a single global `isValidating`)
- Don't block the entire form — let user continue editing other fields
- Submit button: enabled but runs a final validation gate before actually submitting
- Knows the race: fast typing sends 3 requests, response for stale input arrives last

</details>

<details>
<summary>🔗 Follow-up</summary>

- React Hook Form's async `validate` resolver
- Zod schema + server validation composition
- Optimistic submit with server-side reject

</details>

---

## RE-M10 · Stale Data on Back Navigation

**Concept:** React Router data loading patterns

<details>
<summary>📋 Scenario</summary>

User views AI-generated reports, clicks into one, edits the title, hits browser back. The list still shows the old title because data was fetched once on mount. Users file bugs: "my changes don't save."

</details>

**Ask:** How do you ensure the list reflects the latest data on navigation without re-fetching everything on every render?

<details>
<summary>✅ Expected Signals</summary>

- React Router `loader` functions re-run on navigation (data fresh on each route entry)
- **Or:** React Query with `staleTime` — serves from cache but refetches in background (stale-while-revalidate)
- Invalidate the specific query key after mutation: `queryClient.invalidateQueries(['reports'])`
- **Root cause:** `useEffect([])` only runs on mount, not on "navigate back"

</details>

<details>
<summary>🔗 Follow-up</summary>

- React Router `action` + `loader` combo for mutations
- Optimistic list updates
- `useSyncExternalStore` for syncing with external caches

</details>

---

## RE-M11 · Global State for Everything

**Concept:** State management choice — Context vs Zustand vs Redux

<details>
<summary>📋 Scenario</summary>

Team put everything into Redux: form inputs, modal open/close, tooltip visibility, scroll position, AND server data. Redux DevTools: 500 events/minute. Selectors run on every dispatch. App is sluggish.

</details>

**Ask:** What belongs in global state, what doesn't, and what tool for each?

<details>
<summary>✅ Expected Signals</summary>

| State type | Where it belongs |
|-----------|-----------------|
| Local UI (modal, tooltip, form input) | `useState` in the component |
| Server/async data | React Query/SWR |
| Shared client state (auth, theme, flags) | Zustand or Context |
| Complex cross-cutting client state with time-travel | Redux (rare) |

**Rule:** state should live as close to where it's used as possible.

</details>

<details>
<summary>🔗 Follow-up</summary>

- Zustand's selector-based subscription model vs Redux
- Server state vs client state distinction
- URL as state (search params for filters)

</details>

---

## RE-M12 · 10K-Row Table Freezes the Browser

**Concept:** Virtualized lists for large data

<details>
<summary>📋 Scenario</summary>

AI analytics page renders 10,000 inference logs. Each row: timestamp, model, latency, token count, JSON preview. Initial render: 4s, scrolling: 8fps. Product refuses pagination — "scroll through everything."

</details>

**Ask:** How do you make this performant while keeping the scroll-through-everything UX?

<details>
<summary>✅ Expected Signals</summary>

- **Windowed/virtualized rendering:** `@tanstack/react-virtual` or `react-window`
- Only DOM nodes for visible rows + small buffer (~30-50, not 10K)
- Fixed row height simplifies measurement; variable heights need measured + cached heights
- JSON preview: render on viewport entry (`IntersectionObserver`), not on mount
- **Key insight:** `React.memo` on rows is not enough — 10K DOM nodes is the problem, not 10K re-renders

</details>

<details>
<summary>🔗 Follow-up</summary>

- Variable-height virtualization complexity
- `content-visibility: auto` as a CSS-only partial fix
- Web Workers for heavy JSON formatting
- Cursor-based pagination as a backend complement

</details>

---

## RE-M13 · Like Button Feels Laggy

**Concept:** Optimistic UI updates

<details>
<summary>📋 Scenario</summary>

Social feed "like" button: click → API call → wait 300ms → update UI. Feels sluggish compared to Instagram/Twitter. Sometimes API fails and user doesn't know their like wasn't saved.

</details>

**Ask:** Implement optimistic updates with proper rollback.

<details>
<summary>✅ Expected Signals</summary>

1. Update UI **immediately** on click (increment count, fill heart)
2. Fire API call in background
3. On success: no-op (UI already correct)
4. On failure: **rollback** to previous state + toast "Couldn't save your like"
5. Prevent double-clicks with a local `isPending` flag

**With React Query:**
```js
useMutation({
  onMutate: optimisticUpdate,  // save context, update cache
  onError: rollback,           // restore from context
  onSettled: invalidate        // sync with server
})
```

</details>

<details>
<summary>🔗 Follow-up</summary>

- React 19 `useOptimistic` hook
- Optimistic updates for lists (add/remove/reorder)
- Conflict resolution when two users act on the same entity

</details>

---

## RE-M14 · Tooltip Renders Behind a Modal

**Concept:** Portal usage for modals and tooltips

<details>
<summary>📋 Scenario</summary>

Settings modal has form fields. Hovering an info icon shows a tooltip, but it renders inside the modal's DOM tree. The modal has `overflow: hidden` and a `z-index` context → tooltip is clipped/hidden.

</details>

**Ask:** How do you fix this, and what are the gotchas?

<details>
<summary>✅ Expected Signals</summary>

```jsx
createPortal(tooltipJSX, document.body)
```

Renders outside the modal's DOM hierarchy, escaping `overflow: hidden` and stacking contexts.

**Gotchas:**
1. **Event bubbling** still follows the React tree, not the DOM tree — click on portal bubbles to React parent, not `document.body`
2. **Focus management** — portaled content needs explicit focus trapping for accessibility
3. **Positioning** — must calculate coordinates relative to viewport since DOM parent is now `body`

</details>

<details>
<summary>🔗 Follow-up</summary>

- Floating UI / Popper.js for robust positioning
- Focus trapping in portaled modals (a11y)
- Multiple portal layers and z-index management

</details>

---

## RE-M15 · Search Blocks the UI While Filtering

**Concept:** useTransition and useDeferredValue for concurrent features

<details>
<summary>📋 Scenario</summary>

Document search filters 5,000 items client-side as the user types. Each keystroke triggers `setState(filtered)` → entire result list re-renders. Typing feels janky — characters appear 200ms late.

</details>

**Ask:** How do you keep the input responsive while still showing filtered results?

<details>
<summary>✅ Expected Signals</summary>

**`useTransition`:**
```jsx
const [isPending, startTransition] = useTransition();

startTransition(() => setFilteredItems(...));
// Input stays responsive, list renders at lower priority
```

**Or `useDeferredValue`:**
```jsx
const deferredQuery = useDeferredValue(searchTerm);
// Deferred value lags behind input → list re-renders with stale-but-recent term
```

- Show "updating..." indicator via `isPending`
- This is React's built-in answer to "debounce the render" without actual debouncing
- Transitions are **interruptible** — new keystrokes cancel stale renders

</details>

<details>
<summary>🔗 Follow-up</summary>

- How `useTransition` differs from `setTimeout`/debounce (interruptible vs delayed)
- Suspense integration with transitions
- Concurrent rendering under the hood (time slicing)

</details>

---

## RE-M16 · AG Grid Renders 50K Rows But Scrolling Stutters

**Concept:** AG Grid row virtualization and cell rendering performance

<details>
<summary>📋 Scenario</summary>

A reporting dashboard uses AG Grid to display 50K financial transactions. Initial load is fast (virtual rows), but scrolling stutters at 15fps. Profiling shows custom cell renderers re-create React components on every scroll, and each row has a "Status" column with a styled badge component.

</details>

**Ask:** Why does scrolling stutter despite AG Grid's built-in virtualization, and how do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- AG Grid virtualizes rows but custom `cellRendererFramework` (React component) has mount/unmount overhead on every scroll
- **Fix:** use `cellRenderer` (plain function returning HTML string) for simple cells like status badges — 10x faster than React components
- For complex cells: use `cellRendererSelector` to pick the lightweight renderer for simple data, React for interactive cells
- Enable `suppressCellFocus` and `suppressRowHoverHighlight` to reduce DOM updates
- `getRowId` callback for stable row identity — prevents unnecessary re-renders on data updates
- `deltaRowDataMode` / `applyTransaction` for incremental updates instead of full `rowData` replacement

</details>

<details>
<summary>🔗 Follow-up</summary>

- AG Grid `immutableData` vs `applyTransaction` for React state management
- `valueGetter` vs `field` for computed columns
- Server-Side Row Model for truly large datasets
- Clipboard and export performance with 100K+ rows

</details>

---

## RE-M17 · AG Grid Column Filters Don't Survive Page Refresh

**Concept:** AG Grid state persistence (filters, sorting, column order)

<details>
<summary>📋 Scenario</summary>

Users spend time configuring grid columns — reordering, resizing, applying filters, setting sorts. On page refresh or navigation, everything resets. Product wants "remember my grid setup."

</details>

**Ask:** How do you persist and restore AG Grid state?

<details>
<summary>✅ Expected Signals</summary>

- Use `gridApi.getFilterModel()`, `gridApi.getColumnState()`, `gridApi.getSortModel()` to capture state
- Store in `localStorage` (or backend for cross-device)
- Restore on `onGridReady`: `gridApi.applyColumnState({ state: saved })`, `gridApi.setFilterModel(saved)`
- Listen to `onFilterChanged`, `onSortChanged`, `onColumnMoved` events to auto-save
- **Gotcha:** column state includes `colId` — if column definitions change between deploys, stale state can break the grid. Add a version key and clear on mismatch.

</details>

<details>
<summary>🔗 Follow-up</summary>

- AG Grid Enterprise `stateUpdated` event for unified state
- Server-side state storage for multi-device consistency
- Resetting to default state (clear saved + re-apply defaults)
- State migration when column definitions evolve

</details>

---

