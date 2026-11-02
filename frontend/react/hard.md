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

## RE-H7 · Micro-Frontend — Module Federation

**Concept:** Module Federation for independent deployment

<details>
<summary>📋 Scenario</summary>

Monolithic React app (2M LOC), 20-minute CI build. AI team (8 devs) and billing team (5 devs) are blocked by each other's merges. Leadership wants independent deployment on separate release cycles, with different React minor versions if needed.

</details>

**Ask:** Design the Module Federation architecture. What are the top 3 things that will bite you?

<details>
<summary>✅ Expected Signals</summary>

**Architecture:**
- Webpack 5 Module Federation: host app exposes shell (nav, auth, layout)
- Each team builds a "remote" exposing entry components
- Remotes loaded at runtime via `remoteEntry.js` URL
- Shared dependencies (React, react-dom) declared as singletons

**Top 3 pitfalls:**

| # | Problem | Mitigation |
|---|---------|------------|
| 1 | **React version skew** — singleton picks one version, other may break | Pin a range or test both |
| 2 | **Shared state** — global stores can't span remotes safely | Event bus or props-based contract |
| 3 | **CSS conflicts** — styles leak between remotes | CSS Modules, Shadow DOM, naming conventions |

- Error boundaries per remote are essential — crashing remote shouldn't kill the shell

</details>

<details>
<summary>🔗 Follow-up</summary>

- `import maps` as an alternative to Module Federation
- Single-SPA vs MF trade-offs
- Shared design system versioning
- Independent E2E testing per remote

</details>

---

## RE-H8 · Collaborative State with CRDTs

**Concept:** Real-time collaboration using CRDTs in React

<details>
<summary>📋 Scenario</summary>

AI writing assistant: 5 users co-edit a document. User A types at paragraph 3 while user B deletes paragraph 2. With last-write-wins via WebSocket, B's delete wipes A's concurrent edit. Users are losing work.

</details>

**Ask:** Redesign using CRDTs. How does React integrate with the CRDT state?

<details>
<summary>✅ Expected Signals</summary>

- Use **Yjs** (or Automerge) — CRDT library handling concurrent operations without conflicts
- Each character has unique ID and causal ordering; concurrent inserts/deletes converge deterministically

**React integration:**
1. Yjs doc is source of truth
2. `useSyncExternalStore` subscribes to Yjs's `observe` events
3. Mutations go through Yjs API (not `setState`)
4. Yjs triggers observer → triggers re-render
5. `y-websocket` provider handles sync
6. Awareness protocol tracks cursors/selections per user

**Trade-off:** CRDTs grow in memory (tombstones for deletes), need periodic GC

</details>

<details>
<summary>🔗 Follow-up</summary>

- Operational Transform vs CRDT trade-offs
- Undo/redo in Yjs (undo manager per user)
- Offline CRDT sync (operations queue locally, merge on reconnect)

</details>

---

## RE-H9 · Accessible AI Chat — ARIA Live Regions

**Concept:** Screen reader accessibility for dynamic streaming content

<details>
<summary>📋 Scenario</summary>

AI chatbot streams tokens into the UI. Screen reader users report:
1. New messages aren't announced
2. Streaming response is read character-by-character → gibberish
3. Code blocks are read as a wall of text with no pause
4. No indication when the AI is "thinking"

</details>

**Ask:** Fix all four issues. Explain the tension between streaming visual updates and screen reader announcements.

<details>
<summary>✅ Expected Signals</summary>

| Issue | Fix |
|-------|-----|
| Messages not announced | `role="log"` + `aria-live="polite"` on message container |
| Character-by-character reading | Buffer in a ref, announce complete sentences or at 2-3s intervals via visually-hidden element. Visual stream still updates per-token. |
| Code blocks unreadable | `<code>` with `aria-label="Code block in Python"` + "Copy code" button; `aria-hidden` on decorative syntax highlighting spans |
| No "thinking" indicator | `aria-busy="true"` on response container + `role="status"` element: "AI is generating a response" |

**Core tension:** Sighted users want real-time token streaming; screen reader users need chunked announcements — these are **different render paths** for the same data.

</details>

<details>
<summary>🔗 Follow-up</summary>

- `aria-relevant="additions text"` for controlling announcement triggers
- Focus management when user sends a message
- Reduced-motion preferences for streaming animations
- WCAG 2.2 success criteria for status messages (4.1.3)

</details>

---

## RE-H10 · Performance Budgets in CI

**Concept:** Automated performance regression prevention

<details>
<summary>📋 Scenario</summary>

Over 6 months: Lighthouse score 94 → 58, bundle 180KB → 1.4MB. Three developers each added "just one library." Nobody noticed — no automated check.

</details>

**Ask:** Design a CI pipeline that prevents this from ever happening again.

<details>
<summary>✅ Expected Signals</summary>

**CI checks:**

| Tool | What it catches |
|------|----------------|
| `size-limit` / `bundlesize` | PR fails if any bundle exceeds budget (per-route) |
| Lighthouse CI | Performance budgets: LCP < 2.5s, TBT < 200ms, CLS < 0.1 |
| `webpack-bundle-analyzer` | Treemap attached to PR as comment/artifact |
| Import cost linting | Shows gzipped size of new imports |

**Architecture:**
- Per-route code splitting (heavy page doesn't penalize others)
- RUM dashboard (Datadog, Sentry) monitoring field data with alerts on p75 LCP threshold

**Key distinction:** lab data (Lighthouse CI) vs field data (CrUX, RUM) — you need both

</details>

<details>
<summary>🔗 Follow-up</summary>

- `loading="lazy"` and `fetchpriority="high"` for resource hints
- Tree-shaking verification (sideEffects in package.json)
- Dynamic `import()` for heavy components
- Core Web Vitals as a ranking signal

</details>

---

## RE-H11 · Offline-First with Service Workers + IndexedDB

**Concept:** Offline architecture for a React app

<details>
<summary>📋 Scenario</summary>

Field-service app used by technicians in spotty connectivity. Need to fill out inspection forms, attach photos, submit. Any network drop loses the in-progress form. Product wants: fully offline, sync when back online, handle conflicts.

</details>

**Ask:** Design the offline architecture.

<details>
<summary>✅ Expected Signals</summary>

```
┌─────────────┐    ┌──────────────┐    ┌─────────┐
│ React App   │───▶│ IndexedDB    │───▶│ Sync    │───▶ Server
│ (cached SW) │    │ (forms,      │    │ Outbox  │
│             │    │  photos)     │    │         │
└─────────────┘    └──────────────┘    └─────────┘
```

- **Service Worker** (Workbox) caches app shell + static assets → app loads offline
- **IndexedDB** (via `idb`/Dexie) stores form data, photos (Blobs), sync outbox queue
- On submit: write to IndexedDB immediately → show "saved" → enqueue sync
- Online: **Background Sync API** drains the outbox
- **Conflict resolution:** server returns `409 Conflict` if modified since last sync → show diff and let user choose, or last-write-wins with timestamps
- `navigator.onLine` + events update a React context for UI indicators
- **Gotcha:** `navigator.onLine` has false positives — verify with lightweight ping

</details>

<details>
<summary>🔗 Follow-up</summary>

- Workbox strategies (StaleWhileRevalidate, NetworkFirst)
- IndexedDB storage quota and `navigator.storage.persist()`
- Encryption at rest for sensitive inspection data
- CRDT-based sync for conflict-free merging

</details>

---

## RE-H12 · State Sync Across Browser Tabs

**Concept:** Cross-tab state synchronization

<details>
<summary>📋 Scenario</summary>

User has app open in 3 tabs. They log out in tab 1. Tabs 2 and 3 still show the authenticated dashboard. User clicks "Delete account" in tab 2 → 401 error crashes the app (no handler).

</details>

**Ask:** Design cross-tab state synchronization for auth and beyond.

<details>
<summary>✅ Expected Signals</summary>

**Auth sync:**
- `BroadcastChannel` API: on logout, broadcast `{type: 'AUTH_LOGOUT'}`, all tabs listen and redirect to login

**Token refresh:**
- One tab refreshes the token, broadcasts new token → no race
- Leader election via `navigator.locks.request`

**Fallbacks:**
- `storage` event on `localStorage` for browsers without BroadcastChannel
- `visibilitychange` event — when tab becomes visible, validate session

**Implementation:**
```js
function useCrossTabSync(channel, handler) { /* setup/teardown */ }
```

**Security:** 401 responses should be caught globally (Axios interceptor) and redirect to login, not crash

</details>

<details>
<summary>🔗 Follow-up</summary>

- `navigator.locks` API for leader election
- Service Worker as centralized auth coordinator
- `SharedWorker` for shared state across tabs
- Session fixation risks with shared tokens

</details>

---

## RE-H13 · Memory Leak Diagnosis

**Concept:** Finding and fixing memory leaks in React apps

<details>
<summary>📋 Scenario</summary>

Users report app becomes sluggish after 30 minutes. Task Manager: 80MB → 600MB. The app: single-page dashboard with auto-refreshing charts, notification feed via EventSource, route-based navigation.

</details>

**Ask:** Walk through your diagnosis process and name the three most likely leak sources.

<details>
<summary>✅ Expected Signals</summary>

**Diagnosis:**
Chrome DevTools → Memory → Heap Snapshot → navigate around → another snapshot → compare. Look for growing "Detached HTMLDivElement" count.

**Three likely sources:**

| # | Leak | Fix |
|---|------|-----|
| 1 | **EventSource/WebSocket** not closed in `useEffect` cleanup — holds closure over component scope | Close in cleanup |
| 2 | **Chart library instances** not destroyed on unmount (Canvas contexts, internal registries) | `chart.destroy()` in cleanup |
| 3 | **Closures** in `setInterval`/`setTimeout` without cleanup — captures stale component refs | `clearInterval` in cleanup |

**3-snapshot technique:**
Snapshot 1 → action → snapshot 2 → undo action → snapshot 3.  
Objects in snapshot 2 but not 1 or 3 are leaked.

</details>

<details>
<summary>🔗 Follow-up</summary>

- `performance.measureUserAgentSpecificMemory()` for production monitoring
- React DevTools Profiler for identifying components that never unmount
- Chrome's "Record allocation timeline" for pinpointing allocation sites

</details>

---

## RE-H14 · Design System Component Library

**Concept:** Building a scalable component library for multiple product teams

<details>
<summary>📋 Scenario</summary>

4 product teams, each with their own Button, Modal, Input. They look slightly different, have different accessibility levels, bug fixes aren't shared. Leadership wants a unified design system.

</details>

**Ask:** Design the architecture — build system, versioning, theming, and adoption strategy.

<details>
<summary>✅ Expected Signals</summary>

**Build:**
- Monorepo (Turborepo/Nx) with library as a package
- Build with `tsup` or Rollup → ESM + CJS + TypeScript declarations
- CSS: CSS Modules or `vanilla-extract` (not runtime CSS-in-JS)

**Versioning:**
- Semver with changesets (`@changesets/cli`)
- Each PR generates a changeset, CI publishes

**Theming:**
- CSS custom properties (design tokens), overridable per product

**Tree-shaking:**
- Each component in its own entry point → unused components not bundled

**Adoption:**
- Don't force big-bang migration
- Teams adopt component-by-component
- Provide codemods for common prop changes

**Accessibility:**
- Bake ARIA patterns into the library (Modal manages focus trap, Button has type defaults)
- Product teams can't skip it

**Governance:** CODEOWNERS-based review for component API changes

</details>

<details>
<summary>🔗 Follow-up</summary>

- Storybook for visual testing and documentation
- Chromatic for visual regression CI
- `@testing-library` for behavioral component tests
- Versioned Figma ↔ code token sync

</details>

---

## RE-H15 · Testing Strategy — Integration vs Unit, MSW, Testing Library

**Concept:** Right-sized testing strategy for a React app

<details>
<summary>📋 Scenario</summary>

2,000 unit tests that mock everything. Coverage: 85%, but bugs still ship — mocks don't match real API responses, components break when composed, refactoring internals breaks 40 tests even though behavior is unchanged.

</details>

**Ask:** Redesign the testing strategy. What do you keep, what do you delete, what do you add?

<details>
<summary>✅ Expected Signals</summary>

**Shift from:** testing implementation details  
**Shift to:** testing user behavior

| Layer | What | Ratio |
|-------|------|-------|
| **Unit** (~20%) | Pure utility functions, complex business logic, edge cases in formatters/parsers | Keep |
| **Integration** (~70%) | Full page/feature, mock only network boundary with MSW (`setupServer`), assert on rendered output after user interactions | Add |
| **E2E** (~10%) | Critical paths: login → dashboard → key action (Playwright) | Add |

**Kill:** tests that assert on internal state or mock everything except the unit under test

**MSW:** intercepts `fetch`/`xhr` at network level — components, hooks, state management, data fetching all run real code

**Code smell:** mocking `useRouter` or `useContext` — render with the real provider and a test wrapper instead

</details>

<details>
<summary>🔗 Follow-up</summary>

- MSW 2.0 request handlers and network-level interception
- `userEvent` vs `fireEvent` in Testing Library
- Visual regression testing with Playwright screenshots
- Test parallelization with Vitest

</details>

---

## RE-H16 · AG Grid Custom Cell Editors Break React State Flow

**Concept:** AG Grid custom cell editors with React — managing state boundary between AG Grid and React

<details>
<summary>📋 Scenario</summary>

A team builds a custom AG Grid cell editor as a React component for a "Tags" column — a multi-select dropdown. The editor opens, the user selects tags, but: (1) the value isn't saved when clicking outside the cell, (2) the editor doesn't close on `Enter`, and (3) when the grid data is updated from an API refresh, the editor's state goes stale — it shows options that no longer exist.

</details>

**Ask:** How does AG Grid's cell editor lifecycle interact with React, and how do you fix all three issues?

<details>
<summary>✅ Expected Signals</summary>

- AG Grid cell editors must implement `getValue()` to return the final value when editing stops — React state alone isn't enough, AG Grid calls this imperatively
- Use `forwardRef` + `useImperativeHandle` to expose `getValue()`, `isCancelAfterEnd()`, and `isPopup()` to AG Grid
- **Issue 1:** implement `isCancelAfterEnd()` returning `false` and ensure `getValue()` returns current state on blur. Configure `stopEditingWhenCellsLoseFocus: true`
- **Issue 2:** listen for keyboard events in the editor, call `api.stopEditing()` on Enter
- **Issue 3:** editor should read available options from `params.context` (which stays current) or from a callback, not from stale props captured at editor mount
- Knows the tension: AG Grid manages editor lifecycle imperatively, React manages state declaratively — `useImperativeHandle` is the bridge

</details>

<details>
<summary>🔗 Follow-up</summary>

- `cellEditorPopup: true` for overlay editors
- AG Grid React Cell Editor lifecycle (`init`, `afterGuiAttached`, `getValue`, `destroy`)
- Testing custom cell editors with Playwright
- `suppressKeyboardEvent` for custom keyboard handling in cells

</details>

---

## RE-H17 · AG Grid Server-Side Row Model Breaks Grouping and Aggregation

**Concept:** AG Grid Enterprise — server-side grouping, pivoting, and aggregation

<details>
<summary>📋 Scenario</summary>

A financial reporting tool uses AG Grid with Server-Side Row Model. Product wants: group by department, then by quarter, with sum aggregation on revenue. The team implements grouping client-side — but with 2M rows, the browser freezes. Moving to server-side grouping, the expand/collapse behavior is broken: expanding a group refetches the wrong rows, and aggregated totals don't update when filters change.

</details>

**Ask:** Design the server-side grouping architecture. How does the AG Grid group/aggregate request flow work?

<details>
<summary>✅ Expected Signals</summary>

- Server-Side Row Model sends `rowGroupCols`, `groupKeys`, `valueCols`, and `pivotCols` in the `getRows` request
- Server must implement: when `groupKeys` is empty → return top-level group rows with aggregates. When `groupKeys = ["Engineering"]` → return child rows or sub-groups for that department
- SQL: `GROUP BY department` with `SUM(revenue)` for top level, then `GROUP BY quarter WHERE department = 'Engineering'` for expanded groups
- **Aggregate updates on filter:** server must re-aggregate when `filterModel` changes — can't cache aggregates independently
- `isServerSideGroup` and `getServerSideGroupKey` callbacks tell AG Grid which rows are expandable
- **Performance:** use `cacheBlockSize` and `maxBlocksInCache` to avoid memory explosion on deep expand

</details>

<details>
<summary>🔗 Follow-up</summary>

- Pivot mode with server-side data
- Partial store vs full store in Server-Side Row Model
- Pre-computed aggregate tables for dashboard-speed grouping
- AG Grid + OLAP databases (ClickHouse, DuckDB) for real-time aggregation

</details>

---

## RE-H18 · AG Grid Selection State Desyncs After Real-Time Updates

**Concept:** AG Grid row selection with real-time data streaming

<details>
<summary>📋 Scenario</summary>

A trading dashboard uses AG Grid with WebSocket updates. Users select rows to bulk-approve trades. A WebSocket update triggers `applyTransaction` to update prices. After the update, some selected rows become deselected, and rows that were scrolled out of view lose their selection entirely. Users bulk-approve the wrong trades.

</details>

**Ask:** Why does selection state break on data updates, and how do you maintain it across real-time changes?

<details>
<summary>✅ Expected Signals</summary>

- If `getRowId` isn't set, AG Grid uses row index as identity — data updates shift indexes and break selection
- **Fix 1:** always set `getRowId: (params) => params.data.tradeId` for stable identity
- **Fix 2:** use `applyTransaction({ update: [...] })` instead of replacing `rowData` — AG Grid preserves selection for updated rows
- **Fix 3:** for removes, deselect removed rows first to avoid stale selection state
- `suppressRowClickSelection: true` + checkbox column to prevent accidental deselection from data update clicks
- For server-side model: selection state is managed separately — use `serverSideSelectionState` and `api.getServerSideSelectionState()` to track selected IDs independently of loaded blocks

</details>

<details>
<summary>🔗 Follow-up</summary>

- `rangeSelection` for Excel-like behavior
- Group selection (select a group → select all children)
- Selection with pagination (remembering selections across pages)
- Flashing cells on update (`enableCellChangeFlash`) for visual feedback without breaking selection

</details>

---

## RE-H19 · AG Grid Custom Column Set Needs Runtime Configuration

**Concept:** AG Grid dynamic column definitions with runtime schema

<details>
<summary>📋 Scenario</summary>

A data explorer tool where users can query any database table. The columns aren't known at build time — they come from the API response schema. The team hardcodes column definitions and adds a new one for each table, resulting in 50 column definition files. Product wants: "show any table with auto-generated columns, plus let users pin, hide, and reorder columns."

</details>

**Ask:** How do you generate AG Grid column definitions dynamically from API schema, with user customization?

<details>
<summary>✅ Expected Signals</summary>

- Generate `colDefs` from API response schema: map field names to `{ field, headerName, type, filter }` based on data types
- Auto-detect column types: `number` → right-align + `agNumberColumnFilter`, `date` → `agDateColumnFilter`, `string` → `agTextColumnFilter`
- For user customization: `onColumnMoved`, `onColumnVisible`, `onColumnPinned` events → save to user preferences
- Merge user prefs on top of auto-generated defs: `savedColumns.map(saved => ({ ...autoGenerated[saved.colId], ...saved }))`
- **Gotcha:** updating `columnDefs` prop triggers a full column rebuild — use `gridApi.setColumnDefs()` or `gridApi.applyColumnState()` for incremental changes
- `defaultColDef` for shared settings (sortable, resizable, filter) so individual defs stay minimal

</details>

<details>
<summary>🔗 Follow-up</summary>

- Column types system (`columnTypes` for reusable configurations)
- Auto-size columns to content (`gridApi.autoSizeAllColumns()`)
- Column menu customization (adding export/chart options)
- AG Grid + GraphQL for schema-driven data exploration

</details>

---

## RE-H20 · AG Grid With 100 Columns Has Horizontal Scroll Jank

**Concept:** AG Grid column virtualization and performance with wide datasets

<details>
<summary>📋 Scenario</summary>

A data analytics grid has 150 columns. Vertical scrolling is smooth (row virtualization works), but horizontal scrolling stutters badly. Profiling shows all 150 columns are rendered in the DOM even though only ~10 are visible. Each column has a complex header component with sorting indicators, filter icons, and a context menu.

</details>

**Ask:** Why isn't column virtualization working, and how do you fix horizontal performance?

<details>
<summary>✅ Expected Signals</summary>

- AG Grid virtualizes columns by default, but pinned columns and `suppressColumnVirtualisation: true` disable it
- **Check:** are columns pinned? Pinned columns aren't virtualized — limit pinned to 2-3 max
- Complex header components: use `headerComponent` as lightweight HTML, not full React components. Or memoize heavily
- Enable `suppressColumnMoveAnimation: true` and `suppressAnimationFrame: false`
- `columnDefs` changes replace all columns — if `columnDefs` reference changes on every render (new array), AG Grid rebuilds all column DOM
- **Fix:** memoize `columnDefs` with `useMemo`, update individual columns via `gridApi.applyColumnState()`
- For extreme cases: consider grouped columns with expandable sections, loading detail columns on demand

</details>

<details>
<summary>🔗 Follow-up</summary>

- Column groups for logical organization of wide datasets
- Lazy column loading (fetch column data only when scrolled into view)
- AG Grid `alignedGrids` for synchronized horizontal scrolling across related grids
- Exporting 150-column data to Excel performance

</details>

---

## RE-H21 · React Hook Form Wizard With 5 Steps Loses Data on Back Navigation

**Concept:** React Hook Form multi-step form architecture

<details>
<summary>📋 Scenario</summary>

A 5-step form wizard where each step is a separate component. When the user goes from step 3 back to step 1, all step 1 fields are empty — the form state was lost because each step unmounts and re-mounts its own `useForm`. Additionally, validation on the final step doesn't catch errors from previous steps that were modified.

</details>

**Ask:** How do you architect a multi-step form that preserves data across steps and validates holistically?

<details>
<summary>✅ Expected Signals</summary>

- **Single `useForm` at the wizard level**, not per step — form state persists across step navigation
- Pass `control`, `register`, and `formState` down to step components via props or Context
- Each step renders a subset of fields — `register("step2.address")` with namespaced fields
- Use `trigger(["step1.name", "step1.email"])` to validate specific steps before allowing forward navigation
- `handleSubmit` on the final step validates the entire form
- `useFormContext()` in child steps to access the shared form without prop drilling
- **Gotcha:** `shouldUnregister: false` (default) keeps values for unmounted fields. If `shouldUnregister: true`, fields lose values when steps unmount.

</details>

<details>
<summary>🔗 Follow-up</summary>

- Zod `z.discriminatedUnion` for step-specific schemas with shared validation
- `useWatch` for conditional steps (skip step 3 if checkbox is off)
- Form persistence to localStorage for resume-later flows
- Progress indicator driven by `formState.dirtyFields`

</details>

---

## RE-H22 · React Hook Form With 500 Fields Causes Input Lag

**Concept:** React Hook Form performance at scale — minimizing re-renders

<details>
<summary>📋 Scenario</summary>

A complex configuration form has 500 fields across nested sections. Every keystroke in any field causes a 200ms delay. React Profiler shows the entire form re-renders on each change because `formState.errors` is watched at the top level, and `useWatch` is used to show a live preview of the entire form.

</details>

**Ask:** How do you make a 500-field form performant with React Hook Form?

<details>
<summary>✅ Expected Signals</summary>

- React Hook Form is performant by default because `register` uses **uncontrolled** inputs — but `useWatch` and `formState` subscriptions trigger re-renders
- **Fix 1:** don't destructure `formState` at the top — use `useFormState` in the component that actually needs it (error display, submit button disabled state)
- **Fix 2:** replace global `useWatch()` with scoped `useWatch({ name: "section1" })` — subscribe to only the section being previewed
- **Fix 3:** split into sub-forms with `useFormContext` — each section is a memoized component that only re-renders when its own fields change
- **Fix 4:** for the live preview, use `watch` callback form with `useRef` to avoid re-renders: `const subscription = watch((data) => previewRef.current = data)`
- `shouldDirtyCheck: false` and `shouldTouch: false` on `register` to skip unnecessary tracking for read-mostly fields

</details>

<details>
<summary>🔗 Follow-up</summary>

- React Hook Form `DevTools` for identifying re-render sources
- Virtualized form sections (render only visible fields)
- `useForm({ values })` for server-driven form values without re-renders
- Comparing RHF performance vs Formik at scale

</details>

---

## RE-H23 · React Hook Form Needs to Submit to Multiple APIs with Different Schemas

**Concept:** React Hook Form `transform` and submission to heterogeneous endpoints

<details>
<summary>📋 Scenario</summary>

A single form collects user profile data: personal info, billing address, and notification preferences. On submit, three different APIs need to be called — each expects a different payload shape. The form's flat field structure doesn't match any of them. Dev duplicates the mapping logic in `onSubmit`, and when a field is added, only 2 of 3 APIs get updated.

</details>

**Ask:** How do you structure form data transformation for multiple API consumers?

<details>
<summary>✅ Expected Signals</summary>

- **Don't** map in `onSubmit` — define transform functions per API, co-located with their schemas:
  ```ts
  const toProfileAPI = (data: FormValues) => ({
    name: data.firstName + ' ' + data.lastName,
    email: data.email,
  });
  const toBillingAPI = (data: FormValues) => ({
    address: { line1: data.street, city: data.city, zip: data.zip },
  });
  ```
- Zod schemas for each API payload with `.transform()` — validates AND transforms in one step
- Submit flow: `handleSubmit` gets form data → `Promise.allSettled([profileAPI(toProfile(data)), billingAPI(toBilling(data)), ...])`
- Partial failures: show per-API error state, allow retry of failed ones only
- **Type safety:** Zod `input` type (form shape) vs `output` type (API shape) catches mismatches at compile time

</details>

<details>
<summary>🔗 Follow-up</summary>

- `useFormState({ isSubmitting })` for submit button loading
- Optimistic rollback when one of multiple API calls fails
- Zod `z.preprocess` for input normalization (trim strings, parse dates)
- BFF (Backend for Frontend) pattern to consolidate API calls server-side

</details>

---

## RE-H24 · SSE Reconnection Storm Crashes the Server

**Concept:** SSE at scale — connection management and thundering herd

<details>
<summary>📋 Scenario</summary>

Dashboard serves 10,000 concurrent SSE connections. During a 30-second server restart, all 10K clients disconnect. When the server comes back, all 10K clients reconnect simultaneously (EventSource auto-reconnect). The thundering herd exhausts the connection pool and crashes the server again. The cycle repeats.

</details>

**Ask:** How do you prevent reconnection storms and manage SSE at scale?

<details>
<summary>✅ Expected Signals</summary>

- **Server-side `retry:` field** with jitter: send `retry: 5000` base, but each client gets a randomized value (e.g., `retry: ${3000 + Math.random() * 7000}`) — spreads reconnections over a window
- **Connection admission control:** middleware that counts active SSE connections and returns `503 Retry-After: N` when at capacity, preventing overload
- **Graceful shutdown:** before restarting, send a custom `event: reconnect-later` with a staggered delay, then close connections server-side — clients reconnect at different times
- **Architecture:** don't serve SSE from the application server — use a dedicated SSE gateway (Nginx `nchan`, Mercure, or a Redis-backed fan-out service) that scales independently
- Load balancer health checks should count SSE connections toward the pod's load score

</details>

<details>
<summary>🔗 Follow-up</summary>

- Nginx `nchan` or Mercure for SSE fan-out
- HTTP/2 multiplexing reducing SSE connection overhead
- SSE connection pooling per user (one SSE, multiple event types)
- Monitoring SSE connection counts per pod with Prometheus

</details>

---

## RE-H25 · SSE Message Ordering Breaks Optimistic UI

**Concept:** SSE event ordering guarantees and eventual consistency

<details>
<summary>📋 Scenario</summary>

A collaborative task board uses SSE for real-time updates. User A moves a task from "Todo" to "Done". The optimistic UI shows the move immediately. The SSE stream then delivers two events out of order: first a stale "task updated in Todo" event (from a concurrent edit by User B), then the "task moved to Done" event. The UI flickers: Done → Todo → Done. Users report "tasks jumping around."

</details>

**Ask:** How do you handle out-of-order SSE events without breaking optimistic UI?

<details>
<summary>✅ Expected Signals</summary>

- Assign monotonically increasing **version numbers** (or vector clocks) to each entity
- Client tracks `lastSeenVersion[entityId]` — ignore SSE events with version ≤ last seen
- Optimistic updates set a "pending" flag + expected version — SSE events with lower version are dropped while pending
- When the confirming SSE event arrives (matching or higher version), clear the pending flag
- If a conflicting event arrives with a **higher** version than expected → the optimistic update was wrong, roll back to the SSE state
- Use `event.lastEventId` to detect gaps (missed events) and trigger a full refetch
- **Architecture:** server should deliver events with `{entityId, version, data}` format, never bare data

</details>

<details>
<summary>🔗 Follow-up</summary>

- CRDTs for conflict-free collaborative state (more robust than versioning)
- Lamport clocks vs vector clocks for distributed ordering
- Debouncing optimistic UI rollback to prevent flicker
- Event sourcing on the client for undo/redo with SSE

</details>

---

## RE-H26 · SSE Authentication Token Expires Mid-Stream

**Concept:** SSE authentication and token refresh for long-lived connections

<details>
<summary>📋 Scenario</summary>

Dashboard uses SSE for live metrics. JWT access token expires after 15 minutes. The SSE connection stays open (server doesn't check token after initial handshake). After token expiry, if the connection drops and EventSource auto-reconnects, the server rejects the stale token with 401. The client enters a reconnect-reject loop — no events, no error shown to the user.

</details>

**Ask:** Design SSE authentication that handles token expiry for long-lived connections.

<details>
<summary>✅ Expected Signals</summary>

- **Don't use `EventSource` directly** — it doesn't support custom headers. Use `fetch` with `ReadableStream` for SSE, allowing you to set `Authorization` headers
- Or: pass token as a query param (`/stream?token=...`) but rotate it
- **Server-side:** periodically validate the session (every N minutes or on each event), not just on connect. Send `event: auth-required` when token is stale
- **Client-side:** intercept `auth-required` event → close the stream → refresh the token → reconnect with new token
- For `EventSource`: use cookie-based auth (auto-sent on reconnect), with a separate token refresh endpoint
- **Alternative:** server sends a short-lived session ticket on connect, stored in an in-memory map — connection is validated against the ticket, not the JWT

```js
function createAuthenticatedSSE(url, getToken) {
  const connect = async () => {
    const token = await getToken(); // Refreshes if expired
    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${token}` },
    });
    return response.body.getReader();
  };
  // Parse SSE format from ReadableStream...
}
```

</details>

<details>
<summary>🔗 Follow-up</summary>

- `fetch` + `ReadableStream` SSE parsing (handling `data:`, `event:`, `id:` fields manually)
- `AbortController` for cancelling the fetch-based SSE on unmount
- Server-side connection registry for force-disconnect on logout
- Comparison: SSE auth patterns vs WebSocket auth patterns

</details>

---
