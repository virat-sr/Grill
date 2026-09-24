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

