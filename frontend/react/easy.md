# React — Easy

> Fundamental React concepts tested through realistic scenarios.  
> A solid SDE3 should answer all 15 without hesitation.

---

## RE-E1 · The Mysterious `<div>` Wrapper

**Concept:** JSX compilation — what JSX actually becomes

<details>
<summary>📋 Scenario</summary>

A junior dev asks in code review: "Why can't I return two sibling `<p>` tags from my component without wrapping them in a `<div>`? The HTML spec allows adjacent `<p>` tags just fine."

</details>

**Ask:** Explain why JSX requires a single root element and what JSX compiles to under the hood.

<details>
<summary>✅ Expected Signals</summary>

- JSX compiles to `React.createElement(type, props, ...children)` — a function can only return **one value**
- Each JSX tag becomes one `createElement` call, so two siblings need a parent
- `React.Fragment` or `<>` as the zero-DOM-node wrapper
- **Bonus:** React 17+ uses `jsx()` from a separate transform, not `React.createElement`

</details>

<details>
<summary>🔗 Follow-up</summary>

- Babel JSX transform (classic vs automatic runtime)
- `React.createElement` signature
- How bundlers process JSX
- Why TypeScript needs `jsx: "react-jsx"` in tsconfig

</details>

---

## RE-E2 · The Class Component That Won't Die

**Concept:** Functional vs class components — when you'd still use a class

<details>
<summary>📋 Scenario</summary>

Your team is 100% hooks-based. A new requirement says: "If the AI response renderer throws a parsing error, show a fallback UI instead of crashing the whole page." A dev opens a PR adding a class component. The tech lead asks why they didn't use a hook.

</details>

**Ask:** Why is a class component needed here? Is there any hook alternative?

<details>
<summary>✅ Expected Signals</summary>

- Error boundaries require `componentDidCatch` and/or `getDerivedStateFromError` — both are **class-only** lifecycle methods with no hook equivalent
- Libraries like `react-error-boundary` wrap this in a reusable class component, but under the hood it's still a class
- This is the **one remaining reason** to write a class component

</details>

<details>
<summary>🔗 Follow-up</summary>

- `getDerivedStateFromError` vs `componentDidCatch` differences
- Error boundary placement strategy
- Why React hasn't added a hook for this (concurrent rendering complexities)

</details>

---

## RE-E3 · The Counter That's Always One Behind

**Concept:** `useState` basics — state updates are asynchronous

<details>
<summary>📋 Scenario</summary>

```js
setCount(count + 1);
setCount(count + 1);
// Expected: +2 per click
// Actual: +1 per click
```

</details>

**Ask:** Why does double-calling `setCount(count + 1)` not increment by 2, and how do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- Both calls read the same `count` from the closure — React batches them, second overwrites first
- **Fix:** functional updater `setCount(prev => prev + 1)` for both calls
- React 18 auto-batches **all** updates (even in setTimeout/promises)

</details>

<details>
<summary>🔗 Follow-up</summary>

- React 18 automatic batching vs React 17 behavior
- `flushSync` to opt out of batching
- `useReducer` for complex state updates

</details>

---

## RE-E4 · The Profile That Never Updates

**Concept:** `useEffect` dependency array

<details>
<summary>📋 Scenario</summary>

```js
useEffect(() => {
  fetchUser(userId);
}, []); // Empty deps!
```

Navigating from `/users/1` to `/users/2` → still shows user 1's data.

</details>

**Ask:** What's wrong, what's the fix, and what new problem does the fix create?

<details>
<summary>✅ Expected Signals</summary>

1. Empty dependency array → runs only on mount, never re-fetches when `userId` changes
2. **Fix:** add `userId` to deps: `[userId]`
3. **New problem:** rapid navigation causes race conditions (old fetch resolves after new one)
4. **Fix the race:** `AbortController` in the cleanup function
5. `exhaustive-deps` ESLint rule catches this

</details>

<details>
<summary>🔗 Follow-up</summary>

- `useEffect` cleanup timing
- Why `useEffect` for data fetching is discouraged in modern React (Suspense, Server Components)
- `AbortController` patterns

</details>

---

## RE-E5 · The Search Box That Can't Be Cleared

**Concept:** Controlled vs uncontrolled inputs

<details>
<summary>📋 Scenario</summary>

```jsx
<input defaultValue={query} />
```

Product wants a "Clear" button. Dev adds `setQuery("")` to the button handler → input text doesn't change.

</details>

**Ask:** Why doesn't clearing the state clear the input, and how do you fix it?

<details>
<summary>✅ Expected Signals</summary>

- `defaultValue` makes it **uncontrolled** — React sets the initial DOM value but doesn't control it after mount
- The DOM owns the value
- **Fix:** controlled input:
  ```jsx
  <input value={query} onChange={e => setQuery(e.target.value)} />
  ```
- **Alternative:** use a `ref` and set `ref.current.value = ""`, but loses React-driven rendering benefits

</details>

<details>
<summary>🔗 Follow-up</summary>

- When uncontrolled inputs are preferred (file inputs)
- React Hook Form using uncontrolled by default for performance
- `useRef` vs `useState` for form values

</details>

---

## RE-E6 · The Chat That Shuffles Messages

**Concept:** `key` prop in lists

<details>
<summary>📋 Scenario</summary>

Chat app renders messages with `key={index}`. When older messages are loaded and prepended, all messages flicker, re-render, scroll position jumps, and input fields inside messages lose state.

</details>

**Ask:** Why does `key={index}` cause these issues, and what should the key be?

<details>
<summary>✅ Expected Signals</summary>

- When items prepend, every index shifts → React thinks every element is new, unmounts and remounts all
- Use **stable unique IDs** (`message.id`)
- Key must be: stable across re-renders, unique among siblings
- Must NOT be generated during render (e.g., `key={Math.random()}` is **worse** than `key={index}`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- Key prop for forcing remounts (`<Component key={userId} />`)
- Virtualized list key behavior
- React reconciliation's O(n) diffing heuristic

</details>

---

## RE-E7 · The Phantom Zero

**Concept:** Conditional rendering pitfalls — the `0` renders bug

<details>
<summary>📋 Scenario</summary>

```jsx
{notifications.length && <NotificationBadge count={notifications.length} />}
```

QA reports a stray "0" on screen when there are no notifications.

</details>

**Ask:** Why does `0` render, and give two ways to fix it.

<details>
<summary>✅ Expected Signals</summary>

- `0` is falsy in JS but it's a **valid React renderable** (a number)
- `&&` short-circuits to `0`, which React renders as text

**Fixes:**
```jsx
{notifications.length > 0 && <Badge />}
{notifications.length ? <Badge /> : null}
```

- Same trap with empty string `""`
- `false`, `null`, `undefined` don't render, but `0` and `""` do

</details>

<details>
<summary>🔗 Follow-up</summary>

- Nullish vs falsy rendering in React
- `Boolean(value) && ...` pattern
- TypeScript strict null checks catching these

</details>

---

## RE-E8 · The Filter That Doesn't Talk to the Table

**Concept:** Lifting state up

<details>
<summary>📋 Scenario</summary>

`<FilterBar />` and `<ResultsTable />` are siblings. The filter bar manages filter state internally. Product wants the table to filter based on selected filters. A dev suggests using `useContext` to share the state.

</details>

**Ask:** Is Context the right solution here? What would you do instead?

<details>
<summary>✅ Expected Signals</summary>

- Context is **overkill** for one level of prop passing
- **Lift the filter state** to the shared parent component
- Parent owns state, passes `filters` to `<ResultsTable>` and `setFilters` to `<FilterBar>`
- Context is for deeply nested or widely-used state (theme, auth, locale), not sibling communication one hop away

</details>

<details>
<summary>🔗 Follow-up</summary>

- When Context IS appropriate
- Component composition pattern (children prop)
- State management library decision tree
- Inverse data flow

</details>

---

## RE-E9 · The Prop Mutation Bug

**Concept:** Props vs state — props are read-only

<details>
<summary>📋 Scenario</summary>

A child component receives a `config` object as a prop and directly mutates it:

```js
props.config.theme = "dark";
```

It "works" initially, but other components show stale data, and React DevTools shows no re-render.

</details>

**Ask:** Why doesn't this trigger a re-render, and how should the child change the theme?

<details>
<summary>✅ Expected Signals</summary>

- React detects changes by **reference comparison** — mutating a prop doesn't change its reference
- Props are conceptually read-only
- Child should call a callback prop:
  ```js
  onConfigChange({ ...config, theme: "dark" })
  ```
- Parent updates state immutably → new reference → re-render

</details>

<details>
<summary>🔗 Follow-up</summary>

- Immutability in React state updates
- `Object.freeze` for catching mutations in dev
- Structural sharing (Immer)
- Why React doesn't deep-compare props

</details>

---

## RE-E10 · The Extra `<div>` Breaking the Layout

**Concept:** `React.Fragment` usage

<details>
<summary>📋 Scenario</summary>

A table component renders rows via a child component. The child wraps `<td>` elements in a `<div>` → invalid HTML (`<div>` inside `<tr>`). The browser's error recovery breaks the table layout.

</details>

**Ask:** How do you return multiple `<td>` elements from the child without a wrapper DOM node?

<details>
<summary>✅ Expected Signals</summary>

- `<React.Fragment>` or `<>...</>` to group elements without adding a DOM node
- `<Fragment key={id}>` is needed when mapping in a list (shorthand `<>` doesn't accept `key`)
- Same solution as two-siblings-at-root but with a concrete HTML validity consequence

</details>

<details>
<summary>🔗 Follow-up</summary>

- Fragment with key prop in `.map()`
- Why React needed Fragments (single return value constraint)
- How Fragments appear in React DevTools

</details>

---

## RE-E11 · The onClick That Fires on Mount

**Concept:** Event handling — passing functions vs calling them

<details>
<summary>📋 Scenario</summary>

```jsx
<button onClick={handleDelete(item.id)}>Delete</button>
```

Every item gets deleted on page load because the handler fires immediately on render.

</details>

**Ask:** What's wrong, and what are two ways to fix it?

<details>
<summary>✅ Expected Signals</summary>

- `handleDelete(item.id)` is a function **CALL**, not a reference — executes during render

**Fixes:**
```jsx
onClick={() => handleDelete(item.id)}     // Arrow wrapper
onClick={handleDelete.bind(null, item.id)} // Partial application
```

- The arrow-function-in-JSX "performance concern" is negligible in practice

</details>

<details>
<summary>🔗 Follow-up</summary>

- Synthetic events and event pooling (pre-React 17)
- `event.persist()` legacy
- Event delegation in React (events on root, not on the element)
- `useCallback` for event handlers passed to memoized children

</details>

---

## RE-E12 · The Video Player That Won't Pause

**Concept:** `useRef` for DOM access

<details>
<summary>📋 Scenario</summary>

A dev needs to call `.pause()` on a `<video>`. They try storing the element in state:

```js
const [videoEl, setVideoEl] = useState(null);
// ref={setVideoEl}
```

It works but the component re-renders every time the ref is set.

</details>

**Ask:** What's the right way to hold a DOM reference without causing re-renders?

<details>
<summary>✅ Expected Signals</summary>

```js
const videoRef = useRef(null);
// <video ref={videoRef} />
// videoRef.current.pause()
```

- `useRef` doesn't trigger re-renders when `.current` changes — it's a **mutable box**
- `useState` as a ref callback works but causes an unnecessary render cycle

</details>

<details>
<summary>🔗 Follow-up</summary>

- `useRef` for persisting values across renders (not just DOM)
- Callback refs for dynamic ref attachment
- `useImperativeHandle` for exposing methods to parent
- `forwardRef`

</details>

---

## RE-E13 · The Layout Component That's Too Rigid

**Concept:** `children` prop and composition

<details>
<summary>📋 Scenario</summary>

A `<DashboardLayout>` hardcodes its sidebar and header. Every new page requires editing the layout component. The file has grown to 500 lines with conditionals for each page.

</details>

**Ask:** How do you refactor so each page controls its own content without touching the layout?

<details>
<summary>✅ Expected Signals</summary>

- Use `children` prop — layout renders `{children}` in its main area
- Each page: `<DashboardLayout><MyPageContent /></DashboardLayout>`
- For named slots (sidebar, header), use multiple props:
  ```jsx
  <DashboardLayout sidebar={<MySidebar />} header={<MyHeader />}>
    {children}
  </DashboardLayout>
  ```
- Composition over configuration

</details>

<details>
<summary>🔗 Follow-up</summary>

- Compound components pattern
- Render props (and when hooks replaced them)
- `React.cloneElement` for injecting props into children
- Layout patterns in Next.js App Router

</details>

---

## RE-E14 · The Error That Nukes the Whole App

**Concept:** Basic error boundaries

<details>
<summary>📋 Scenario</summary>

User uploads a malformed CSV. The parser component throws during render. The entire app goes white — no header, no navigation. Users must refresh.

</details>

**Ask:** How do you prevent one component's error from crashing the entire app?

<details>
<summary>✅ Expected Signals</summary>

- Wrap risky components in an `ErrorBoundary` with `componentDidCatch` / `getDerivedStateFromError` → shows fallback UI
- Place boundaries **strategically** — around individual panels, not just at the app root
- Error boundaries **DON'T** catch:
  - Event handler errors
  - Async errors
  - SSR errors
  - Those need `try-catch`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `react-error-boundary` library (declarative API, `resetKeys`)
- Error boundary + Suspense colocation
- Error reporting to Sentry
- Recovery via key prop remount

</details>

---

## RE-E15 · The API Call That Runs Twice

**Concept:** React Strict Mode behavior

<details>
<summary>📋 Scenario</summary>

A dev sees `useEffect` making two API calls on mount in development. They add a guard variable — doesn't help. They suspect a bug and want to remove `<React.StrictMode>`.

</details>

**Ask:** Why does the effect run twice, and should they remove StrictMode?

<details>
<summary>✅ Expected Signals</summary>

- StrictMode intentionally **double-invokes effects in development** to surface missing cleanup functions
- Does **NOT** happen in production
- Correct fix: add proper cleanup (return a cleanup function in `useEffect`), not remove StrictMode
- If the effect is idempotent and has proper cleanup, the double-mount is harmless
- Catches bugs like: missing AbortController, event listener leaks, unclosed subscriptions

</details>

<details>
<summary>🔗 Follow-up</summary>

- Why React 18 added strict effect behavior (preparation for reusable state/offscreen)
- Cleanup patterns for timers/subscriptions/fetches
- How to verify effects are resilient to remounting

</details>

---
