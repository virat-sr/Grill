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

## RE-M18 · AG Grid Server-Side Data Loads All at Once

**Concept:** AG Grid Server-Side Row Model with pagination

<details>
<summary>📋 Scenario</summary>

AG Grid configured with Client-Side Row Model loads all 500K records from the API into the browser. Initial load takes 12 seconds and consumes 2GB of memory. Product wants infinite scroll with server-side filtering and sorting.

</details>

**Ask:** How do you switch to server-side data loading with AG Grid?

<details>
<summary>✅ Expected Signals</summary>

- Switch to **Server-Side Row Model** (`rowModelType: 'serverSide'`)
- Implement `IServerSideDatasource` with `getRows(params)` — receives `startRow`, `endRow`, `sortModel`, `filterModel`
- Translate AG Grid's filter/sort models to API query params (e.g., `?sort=date:desc&filter[status]=active`)
- Call `params.success({ rowData, rowCount })` for block loading
- Enable `cacheBlockSize` (e.g., 100 rows per block) and `maxBlocksInCache` to limit memory
- **Gotcha:** custom filters must serialize to something the backend understands — AG Grid's filter model is rich (contains, equals, inRange, etc.)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Infinite Row Model vs Server-Side Row Model
- Group rows with server-side aggregation
- Cache invalidation on data mutation
- Loading overlays and skeleton rows during fetches

</details>

---

## RE-M19 · AG Grid Inline Editing Loses Data on Validation Failure

**Concept:** AG Grid cell editing with validation and undo

<details>
<summary>📋 Scenario</summary>

AG Grid with inline editing. User edits a price cell to `-50`, which is invalid. The `valueSetter` rejects it, but the cell reverts to the old value with no feedback. Users don't know why their edit didn't stick. Additionally, there's no undo for valid edits.

</details>

**Ask:** How do you add validation feedback and undo support to AG Grid editing?

<details>
<summary>✅ Expected Signals</summary>

- **Validation feedback:** use `valueSetter` to validate, return `false` to reject. Add `cellClassRules` to apply an error CSS class (red border). Show a tooltip with the validation message via `tooltipValueGetter`.
- Or: use `cellEditor` custom component with inline error display
- **Undo:** AG Grid has built-in undo/redo — enable with `undoRedoCellEditing: true`, `undoRedoCellEditingLimit: 20`. Ctrl+Z works automatically.
- For server sync: `onCellValueChanged` event fires after edit → debounce API calls, batch updates
- **Gotcha:** `undoRedoCellEditing` only works with Client-Side Row Model

</details>

<details>
<summary>🔗 Follow-up</summary>

- Full-row editing mode vs single-cell
- `stopEditing()` and `startEditing()` programmatic control
- Optimistic updates with rollback on API failure
- AG Grid `pinnedTopRowData` for "new row" entry pattern

</details>

---

## RE-M20 · AG Grid Re-Renders the Entire Grid on State Change

**Concept:** AG Grid React integration — avoiding unnecessary re-renders

<details>
<summary>📋 Scenario</summary>

AG Grid wrapped in a React component. Parent state changes (e.g., a notification badge update) cause the entire grid to re-render — 50K rows flicker and scroll position resets. The `rowData` prop is recreated on every parent render.

</details>

**Ask:** Why does the grid re-render on unrelated state changes, and how do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- `rowData` is a new array reference on every render → AG Grid detects a change and re-renders
- **Fix 1:** `useMemo` on `rowData` with proper deps so the reference is stable
- **Fix 2:** don't pass `rowData` as prop at all — use `gridApi.applyTransaction()` for updates (AG Grid manages its own data internally)
- **Fix 3:** memoize the AG Grid component with `React.memo` and stabilize all callback props with `useCallback`
- Wrap the grid in its own component that only receives grid-related props, isolated from parent re-renders
- `deltaRowDataMode: true` + `getRowId` for efficient diffing

</details>

<details>
<summary>🔗 Follow-up</summary>

- `reactiveCustomComponents` flag in AG Grid v31+
- `gridApi` vs declarative props — when to use each
- AG Grid + React Compiler interaction
- Performance profiling AG Grid with React DevTools

</details>

---

## RE-M21 · React Hook Form Registers Inputs But Validation Never Fires

**Concept:** React Hook Form basics — `register`, `handleSubmit`, validation modes

<details>
<summary>📋 Scenario</summary>

A dev sets up React Hook Form:

```jsx
const { register, handleSubmit } = useForm();
<input {...register("email", { required: true, pattern: /^\S+@\S+$/ })} />
```

Validation works on submit but users complain they don't see errors until clicking the button. Product wants real-time validation as users type.

</details>

**Ask:** Why does validation only fire on submit, and how do you change the validation timing?

<details>
<summary>✅ Expected Signals</summary>

- Default `mode` is `"onSubmit"` — validation only fires when `handleSubmit` is called
- **Fix:** `useForm({ mode: "onChange" })` for real-time, or `mode: "onBlur"` for on-field-exit
- `mode: "onTouched"` validates on first blur, then on every change (best UX balance)
- Use `formState.errors` to display per-field error messages
- **Gotcha:** `mode: "onChange"` triggers re-renders on every keystroke — for large forms, `"onBlur"` or `"onTouched"` is more performant
- `trigger("fieldName")` for manual validation of specific fields

</details>

<details>
<summary>🔗 Follow-up</summary>

- `reValidateMode` for controlling re-validation after first error
- Async validation with `validate` function
- `useFormState({ name: "email" })` to subscribe to individual field state
- React Hook Form DevTools for debugging

</details>

---

## RE-M22 · React Hook Form With Zod Validation Has Two Sources of Truth

**Concept:** React Hook Form + Zod/Yup resolver integration

<details>
<summary>📋 Scenario</summary>

A form has validation rules in both the `register` options and a Zod schema. The Zod schema says `age` must be ≥ 18, but the register says `min: 0`. Conflicting rules cause confusion — which wins? Adding a new field requires updating both places.

</details>

**Ask:** How do you use a single validation schema as the source of truth?

<details>
<summary>✅ Expected Signals</summary>

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email(),
  age: z.number().min(18),
});

const { register, handleSubmit } = useForm({
  resolver: zodResolver(schema),
});

<input {...register("age", { valueAsNumber: true })} />
```

- Use `resolver` as the **single source of truth** — remove inline validation from `register`
- `register` only handles DOM concerns (`valueAsNumber`, `valueAsDate`)
- Zod schema is reusable: same schema validates API requests on the backend
- `z.infer<typeof schema>` auto-generates the TypeScript type

</details>

<details>
<summary>🔗 Follow-up</summary>

- Yup vs Zod resolver trade-offs
- Async schema validation (e.g., checking username availability)
- Discriminated unions in Zod for conditional form sections
- `superRefine` for cross-field validation

</details>

---

## RE-M23 · React Hook Form Dynamic Fields Array Loses Data

**Concept:** React Hook Form `useFieldArray` for dynamic forms

<details>
<summary>📋 Scenario</summary>

An order form lets users add line items dynamically. Dev uses `useState` for the array and `register` per field. Adding/removing items causes fields to swap values — item 3's name appears in item 2's field after removing item 1. Users submit orders with wrong line items.

</details>

**Ask:** Why do field values get mixed up, and what's the correct approach?

<details>
<summary>✅ Expected Signals</summary>

- `register` indexes fields by array position. When items are removed, positions shift but register references don't update correctly
- **Fix:** use `useFieldArray` from react-hook-form:
  ```jsx
  const { fields, append, remove } = useFieldArray({ control, name: "items" });
  
  {fields.map((field, index) => (
    <input key={field.id} {...register(`items.${index}.name`)} />
  ))}
  ```
- `field.id` (not `index`) as the `key` prop — stable identity across add/remove
- `useFieldArray` manages the array internally, handles index shifting correctly
- `append`, `prepend`, `insert`, `remove`, `swap`, `move` for all operations

</details>

<details>
<summary>🔗 Follow-up</summary>

- Nested field arrays (e.g., order → line items → options)
- `useFieldArray` with default values from API
- Performance with 100+ dynamic fields
- `useWatch` for reactive dependent fields within the array

</details>

---

## RE-M24 · React Hook Form Can't Handle a Custom Component Library

**Concept:** React Hook Form with `Controller` for controlled components

<details>
<summary>📋 Scenario</summary>

Team uses a custom `<DatePicker>` and `<Select>` from their design system. These don't expose a native `ref` or `onChange` that `register` expects. Dev tries `register` — fields show as empty, values aren't captured on submit.

</details>

**Ask:** How do you integrate controlled third-party components with React Hook Form?

<details>
<summary>✅ Expected Signals</summary>

```jsx
import { Controller } from "react-hook-form";

<Controller
  name="startDate"
  control={control}
  rules={{ required: "Start date is required" }}
  render={({ field, fieldState }) => (
    <DatePicker
      value={field.value}
      onChange={field.onChange}
      onBlur={field.onBlur}
      error={fieldState.error?.message}
    />
  )}
/>
```

- `register` works with native HTML elements (they expose `ref` + `onChange`)
- `Controller` bridges React Hook Form with any controlled component
- `field` object provides `value`, `onChange`, `onBlur`, `ref`
- `fieldState` provides `error`, `isDirty`, `isTouched`
- **Gotcha:** `Controller` re-renders on value change (it's controlled) — for large forms, isolate heavy components

</details>

<details>
<summary>🔗 Follow-up</summary>

- `useController` hook as an alternative to `Controller` component
- `register` vs `Controller` performance characteristics
- Wrapping `Controller` in a reusable `FormField` component
- `shouldUnregister` behavior when fields conditionally mount/unmount

</details>

---

## RE-M25 · SSE Connection Drops and Client Misses Events

**Concept:** Server-Sent Events reconnection and missed event recovery

<details>
<summary>📋 Scenario</summary>

A live dashboard uses SSE (`EventSource`) to receive real-time updates. When the user's laptop goes to sleep and wakes up, the connection is dead. `EventSource` auto-reconnects, but events that occurred during the gap are lost. The dashboard shows stale data until the next event arrives.

</details>

**Ask:** How does SSE reconnection work, and how do you handle missed events?

<details>
<summary>✅ Expected Signals</summary>

- `EventSource` auto-reconnects on connection loss (built-in)
- Server sends `id:` field with each event. On reconnect, browser sends `Last-Event-ID` header
- Server must implement: on reconnect with `Last-Event-ID`, replay events since that ID (from a buffer, DB, or Redis stream)
- If the gap is too large: server sends a "full-sync" event telling the client to refetch the entire state
- `retry:` field controls reconnection delay (in ms)
- **Gotcha:** `EventSource` doesn't support custom headers — can't send JWT. Use query param token or cookie-based auth

</details>

<details>
<summary>🔗 Follow-up</summary>

- `EventSource` vs `fetch` with `ReadableStream` for SSE (the latter supports headers)
- SSE vs WebSocket decision matrix (SSE is simpler for server→client only)
- Server-side event buffering strategies (ring buffer, Redis Streams)
- `visibilitychange` event to detect tab wake and trigger manual reconnect

</details>

---

## RE-M26 · SSE Feed Causes Memory Leak from Unmounted Components

**Concept:** SSE lifecycle management in React

<details>
<summary>📋 Scenario</summary>

A notification feed component uses `EventSource` to stream updates. When the user navigates away, the component unmounts but the `EventSource` connection stays open. After navigating between pages 20 times, Chrome's network tab shows 20 open SSE connections. Memory usage grows steadily.

</details>

**Ask:** How do you properly manage SSE connection lifecycle in a React component?

<details>
<summary>✅ Expected Signals</summary>

```jsx
useEffect(() => {
  const es = new EventSource('/api/notifications/stream');

  es.onmessage = (event) => {
    setNotifications(prev => [...prev, JSON.parse(event.data)]);
  };

  es.onerror = () => {
    // EventSource auto-reconnects, but log for monitoring
  };

  return () => es.close(); // Cleanup!
}, []);
```

- `EventSource.close()` in `useEffect` cleanup — prevents leaked connections
- For StrictMode double-mount: the cleanup closes the first connection, second mount creates a new one (correct behavior)
- Use a ref to track connection state if you need to prevent duplicate connections
- **Gotcha:** `setNotifications(prev => [...prev, ...])` — unbounded array growth. Add a max length or use a ring buffer

</details>

<details>
<summary>🔗 Follow-up</summary>

- Shared SSE connection across components (via Context or module-level singleton)
- `useSyncExternalStore` for SSE-driven global state
- Reconnection backoff strategy
- Testing SSE handlers with MSW

</details>

---

## RE-M27 · SSE Renders Every Token and Kills Performance

**Concept:** Batching SSE updates for rendering performance

<details>
<summary>📋 Scenario</summary>

An AI chat component receives LLM tokens via SSE, one per event (~100 tokens/second). Each token triggers `setState` → re-render. React Profiler shows 100 renders/second. The UI stutters, especially on mobile. Typing in the input field feels laggy because renders block the main thread.

</details>

**Ask:** How do you batch high-frequency SSE events to reduce renders?

<details>
<summary>✅ Expected Signals</summary>

- Accumulate tokens in a ref, flush to state on a schedule:
  ```jsx
  const bufferRef = useRef('');

  useEffect(() => {
    const es = new EventSource('/api/chat/stream');
    es.onmessage = (e) => { bufferRef.current += e.data; };

    const interval = setInterval(() => {
      if (bufferRef.current) {
        setText(prev => prev + bufferRef.current);
        bufferRef.current = '';
      }
    }, 50); // ~20fps, smooth enough for text

    return () => { es.close(); clearInterval(interval); };
  }, []);
  ```
- `requestAnimationFrame` instead of `setInterval` for display-synced updates
- `useDeferredValue` on the displayed text so the input stays responsive
- **Alternative:** don't store each token in React state at all — append directly to a DOM element via ref for zero-render streaming, then sync to state when streaming completes

</details>

<details>
<summary>🔗 Follow-up</summary>

- `startTransition` for lower-priority streaming text updates
- Markdown rendering during streaming (don't parse until sentence boundary)
- `useOptimistic` for user message display while streaming
- Measuring rendering budget with `PerformanceObserver`

</details>

---
