# React — Hard

> Architecture, internals, and production-grade problems.  
> Candidate must demonstrate system-level thinking and battle-scar awareness.

---

## RE-H1 · Fiber Reconciliation Internals

**Concept:** React Fiber architecture and the reconciliation algorithm

<details>
<summary>📋 Scenario</summary>

Drag-and-drop Kanban board. Dragging a card across columns freezes the board for 200ms. Profiler shows reconciliation diffing 3,000 Fiber nodes because every column's children array has changed keys. PM wants 60fps drag.

</details>

**Ask:** Explain how Fiber's work loop and reconciliation process this update, and what you'd change to eliminate the freeze.

<details>
<summary>✅ Expected Signals</summary>

- Fiber splits rendering into **units of work** (each fiber node is a unit) and can yield between them
- Sibling-list diffing uses keys — if keys shift positions across columns, React can't reuse fibers → rebuilds from scratch

**Fixes:**
- Stable keys (card IDs, not indices)
- Isolate dragging layer with a **portal** so only source and target columns reconcile
- `React.memo` on column components with stable prop references
- `startTransition` to mark reorder as non-urgent → keeps drag animation responsive

- Knows `requestIdleCallback` (conceptually) lets Fiber yield

</details>

<details>
<summary>🔗 Follow-up</summary>

- Fiber linked-list structure (child → sibling → return pointers)
- Time-slicing and lane priorities
- How `useDeferredValue` interacts with reconciliation batching

</details>

---

## RE-H2 · Server Components vs Client Components Boundary

**Concept:** React Server Components architecture and the `'use client'` boundary

<details>
<summary>📋 Scenario</summary>

Migrating an e-commerce product page to Next.js App Router. The page has: static product details (DB), dynamic price (WebSocket), "Add to Cart" button with quantity selector, 40 customer reviews with "helpful" vote buttons. A junior marked the entire page `'use client'` → 380KB JS bundle.

</details>

**Ask:** Redraw the server/client boundary to minimize shipped JavaScript while keeping all interactivity.

<details>
<summary>✅ Expected Signals</summary>

| Component | Type | Why |
|-----------|------|-----|
| Product details | Server | Zero JS, data fetched server-side |
| Reviews list | Server | Static content, no interactivity |
| Price ticker | Client (`'use client'`) | WebSocket subscription |
| Add-to-cart + quantity | Client | Event handlers |
| Vote buttons | Client (small, embedded) | Individual islands inside server-rendered reviews |

- **Composition pattern:** Server Component renders `<ReviewList>` that maps over data and places a `<VoteButton />` (client) inside each server-rendered review card
- Server Components can pass **serializable props** to Client Components (no functions, no classes)
- Bundle drops to ~40KB for the interactive islands

</details>

<details>
<summary>🔗 Follow-up</summary>

- Serialization boundary (what can't cross: Date, Map, functions)
- `cache()` for request deduplication in Server Components
- Streaming with `loading.tsx` per segment

</details>

---

## RE-H3 · Streaming SSR with Suspense

**Concept:** Streaming server-side rendering and progressive hydration

<details>
<summary>📋 Scenario</summary>

Dashboard SSRs a header, sidebar, and three data-heavy panels. The slowest panel (AI analytics) takes 4s to fetch. TTFB is 4.2 seconds because the entire page waits for all data before sending any HTML.

</details>

**Ask:** Redesign for streaming SSR so the user sees the shell instantly while slow panels load progressively.

<details>
<summary>✅ Expected Signals</summary>

- Wrap each slow panel in `<Suspense fallback={<Skeleton />}>`
- With `renderToPipeableStream`, React sends shell + fallbacks immediately (TTFB ~100ms)
- Streams each panel's HTML as its data resolves, with inline `<script>` tags that swap the fallback
- Hydration is **selective** — fast panels become interactive before the slow one arrives
- `onShellReady` fires when the initial shell (outside all Suspense boundaries) is ready to pipe
- **Risk:** if the shell itself suspends, nothing streams → keep the shell data-free

</details>

<details>
<summary>🔗 Follow-up</summary>

- Hydration mismatch debugging (`Hydration failed because...`)
- `onAllReady` vs `onShellReady` for bots/crawlers
- Nested Suspense boundaries for granular streaming

</details>

---

## RE-H4 · Concurrent Rendering — useTransition Deep Dive

**Concept:** `useTransition`, concurrent lanes, and interruptible rendering

<details>
<summary>📋 Scenario</summary>

Search input filters 50,000 items. With `useState` on every keystroke, typing is laggy — each character triggers a synchronous re-render of the entire list. `useDeferredValue` still janks because the list component is expensive.

</details>

**Ask:** Use `useTransition` to fix this. Explain what React does differently under the hood.

<details>
<summary>✅ Expected Signals</summary>

- `startTransition(() => setFilter(value))` marks the update as a **low-priority "transition"**
- React keeps input responsive (high-priority lane) and renders the list in background (transition lane)
- If a new keystroke arrives mid-render → React **abandons** the stale transition and starts a new one (interruptible rendering)
- `isPending` from `useTransition` shows a spinner without blocking input

**`useTransition` vs `useDeferredValue`:**

| | `useTransition` | `useDeferredValue` |
|---|---|---|
| Wraps | State setter | Value consumer |
| Gives `isPending` | ✅ | ❌ |
| Both create | Low-priority lane | Low-priority lane |

- Doesn't help if the list component isn't memoized — React still re-renders eagerly if props aren't stable

</details>

<details>
<summary>🔗 Follow-up</summary>

- React lane model (SyncLane, DefaultLane, TransitionLane)
- How `startTransition` interacts with Suspense (transitions can "wait" without showing fallback)
- `useOptimistic` in React 19

</details>

---

## RE-H5 · React Compiler (Auto-Memoization)

**Concept:** React Compiler and its impact on manual memoization

<details>
<summary>📋 Scenario</summary>

Codebase has 400+ uses of `useMemo`, `useCallback`, and `React.memo` — many added cargo-cult style. Team wants to adopt React Compiler (React 19+). A senior dev asks: "Can we just delete all manual memoization now?"

</details>

**Ask:** What does React Compiler actually do, what can you safely remove, and what breaks?

<details>
<summary>✅ Expected Signals</summary>

**What it does:** Statically analyzes components at build time and auto-inserts memoization (equivalent to `useMemo`/`useCallback`/`React.memo`) where beneficial.

**Can remove:**
- Most manual memoization — compiler handles it better with full visibility of dependency graph

**Cannot remove:**
- `useMemo` used to run expensive initialization only once (guarding side effects)
- Code relying on referential equality for non-React purposes (third-party lib `===` checks)
- `React.memo` with custom comparators

**Assumptions:**
- Compiler assumes components are **pure** — if yours mutate props or have undeclared render side effects, output is wrong
- It's a Babel plugin (build step), not a runtime change

</details>

<details>
<summary>🔗 Follow-up</summary>

- `"use no memo"` directive to opt out per-component
- Compiler's static analysis limitations (dynamic property access, eval)
- Migration strategy (gradual adoption per file, compiler ESLint plugin)

</details>

---

## RE-H6 · Custom Renderer with react-reconciler

**Concept:** Building a custom React renderer

<details>
<summary>📋 Scenario</summary>

Desktop diagramming tool renders to HTML5 Canvas. Team wants React's component model for diagram nodes — composable, declarative, with state and hooks. `react-konva` doesn't support your custom hit-testing.

</details>

**Ask:** How would you build a minimal custom React renderer for your Canvas target?

<details>
<summary>✅ Expected Signals</summary>

Use `react-reconciler` package. Implement the host config:

| Method | Purpose |
|--------|---------|
| `createInstance` | Creates your canvas shape object |
| `appendChild` / `removeChild` | Mutates your scene graph |
| `commitUpdate` | Applies prop changes to shapes |
| `prepareUpdate` | Diffs props |

- Reconciler handles the Fiber tree and diffing — you translate mutations into Canvas draw calls
- Hooks, state, context, Suspense all work **for free**
- This is how `react-three-fiber`, `react-pdf`, `ink` (terminal UI) all work
- **Hard part:** mapping React's synchronous commit phase to Canvas render loop (batch mutations + `requestAnimationFrame`)

</details>

<details>
<summary>🔗 Follow-up</summary>

- `supportsMutation` vs `supportsPersistence` mode in host config
- Text instances vs element instances
- Event handling in a custom renderer (you roll your own synthetic events)

</details>

---

