# JavaScript / TypeScript — Easy

> 15 scenario-based questions covering JS fundamentals.  
> Each tests one concept through a realistic bug, code review, or design situation.

---

## JS-E1 · The Counter That Never Increments

**Concept:** Closures

<details>
<summary>📋 Scenario</summary>

A junior dev wrote a counter factory:

```js
function makeCounter() {
  let count = 0;
  return { get: () => count, inc: () => count++ };
}
```

Another dev argues the returned object should just store `count` as a property instead of using closures. The junior tries:

```js
return { count: 0, inc() { this.count++ } }
```

But now external code can set `counter.count = 999`.

</details>

**Ask:** Why does the closure version protect the count? What breaks if you replace it with a plain property?

<details>
<summary>✅ Expected Signals</summary>

- Closure captures `count` by reference in the function scope — inaccessible from outside
- Property version exposes internal state; any consumer can mutate it directly
- Closures create encapsulation without classes

</details>

<details>
<summary>🔗 Follow-up</summary>

- Module pattern
- `WeakMap` for private state in classes
- `#privateField` syntax in ES2022

</details>

---

## JS-E2 · The Config That Doesn't Exist Yet

**Concept:** Hoisting

<details>
<summary>📋 Scenario</summary>

Production bug: `initApp()` is called at the top of a file, before the function declaration. It works in one file (function declaration), but in another where `initApp` is a `const initApp = () => {...}`, the app crashes:

```
Cannot access 'initApp' before initialization
```

</details>

**Ask:** Why does one work and the other crash? What exactly gets hoisted?

<details>
<summary>✅ Expected Signals</summary>

- Function declarations are hoisted entirely (name + body)
- `const`/`let` declarations are hoisted but **not initialized** — they sit in the Temporal Dead Zone until the declaration line
- `var` would hoist with `undefined`, not throw
- Knows the difference between *declaration hoisting* and *initialization hoisting*

</details>

<details>
<summary>🔗 Follow-up</summary>

- TDZ in `for` loops with closures
- `class` hoisting behavior (also TDZ)
- Hoisting inside `if` blocks

</details>

---

## JS-E3 · The Loop Variable That's Always 5

**Concept:** `let` vs `var` and the Temporal Dead Zone

<details>
<summary>📋 Scenario</summary>

Classic bug:

```js
for (var i = 0; i < 5; i++) {
  setTimeout(() => console.log(i), 100);
}
// Logs: 5, 5, 5, 5, 5
```

A developer "fixes" it by changing `var` to `let`. It works, but they can't explain why.

</details>

**Ask:** Why does `let` fix it? What was `var` doing differently?

<details>
<summary>✅ Expected Signals</summary>

- `var` is function-scoped — one `i` shared across all iterations
- `let` is block-scoped — each loop iteration gets its own `i`
- The closure in `setTimeout` captures a different `i` per iteration with `let`
- Alternative fix: IIFE wrapping each iteration

</details>

<details>
<summary>🔗 Follow-up</summary>

- `const` in `for...of` vs `for`
- TDZ errors in switch cases
- `var` in `for` body vs `for` header

</details>

---

## JS-E4 · The Price Comparison That Lies

**Concept:** Type coercion (`==` vs `===`)

<details>
<summary>📋 Scenario</summary>

A checkout page compares a user-entered price (string from input) with a DB price (number):

```js
if (userPrice == dbPrice)
```

It "works" for `"10" == 10`. But then `"" == 0` passes as valid, and a customer submits a blank field treated as a $0 order.

</details>

**Ask:** Walk through the coercion rules. How do you prevent this class of bug project-wide?

<details>
<summary>✅ Expected Signals</summary>

- `==` coerces types: `""` → `0`, `"10"` → `10`, `null == undefined` is `true`
- `===` checks type first — no coercion
- Project fix: ESLint `eqeqeq` rule
- For input: explicit `Number()` or `parseFloat()` before comparison
- Knows `null == undefined` is a deliberate design choice, not a bug

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Object.is()` vs `===` (NaN, -0)
- TypeScript `strict` mode catching these at compile time
- The falsy table: `0`, `""`, `null`, `undefined`, `NaN`, `false`

</details>

---

## JS-E5 · The Click Handler That Runs After the Modal Closes

**Concept:** Event loop basics

<details>
<summary>📋 Scenario</summary>

```js
showModal();
setTimeout(() => closeModal(), 0);
doHeavySync();
```

Developer expects: modal shows → closes immediately → heavy sync runs.  
Actual: modal flashes because `doHeavySync()` runs before `closeModal()`.

</details>

**Ask:** Explain what happens, in what order, and why.

<details>
<summary>✅ Expected Signals</summary>

1. Call stack executes `showModal()`
2. Queues `closeModal` as a **macrotask**
3. Executes `doHeavySync()` synchronously
4. Only after the call stack is empty does the event loop pick up `setTimeout` callback

> `setTimeout(fn, 0)` means "as soon as the current call stack is clear," not "immediately"

</details>

<details>
<summary>🔗 Follow-up</summary>

- Microtasks (`Promise.then`) vs macrotasks (`setTimeout`)
- `queueMicrotask()`
- `requestAnimationFrame` timing
- Node.js `process.nextTick`

</details>

---

## JS-E6 · Callback Hell in the Payment Flow

**Concept:** Callbacks vs Promises

<details>
<summary>📋 Scenario</summary>

Nested callbacks in a payment flow:

```js
validateCard(card, (err, valid) => {
  if (valid) chargeCard(card, amount, (err, receipt) => {
    if (receipt) sendEmail(receipt, (err) => { ... })
  })
})
```

A new dev must add retry logic on `chargeCard` failure. The nesting makes it nearly impossible.

</details>

**Ask:** Refactor to Promises or async/await. Where does error handling go?

<details>
<summary>✅ Expected Signals</summary>

```js
// Promise chain
validateCard(card)
  .then(() => chargeCard(card, amount))
  .then(receipt => sendEmail(receipt))
  .catch(handleError);

// Or async/await with try/catch
```

- Error handling centralized in `.catch()` or one `catch` block
- Knows `util.promisify` converts callback-style Node functions

</details>

<details>
<summary>🔗 Follow-up</summary>

- `Promise.allSettled` for parallel-but-independent steps
- Unhandled rejection tracking (`unhandledrejection` event)
- Retry with exponential backoff using async/await

</details>

---

## JS-E7 · The Dashboard Numbers That Don't Add Up

**Concept:** Array methods — `map`, `filter`, `reduce`

<details>
<summary>📋 Scenario</summary>

Dashboard sums revenue:

```js
orders.map(o => o.amount).reduce((a, b) => a + b)
```

Bug: some `order.amount` values are strings from a CSV import. `"150" + 200` produces `"150200"`.

</details>

**Ask:** Why did `map` not catch this? How do you fix the pipeline and prevent recurrence?

<details>
<summary>✅ Expected Signals</summary>

```js
orders
  .map(o => Number(o.amount))
  .filter(n => !isNaN(n))
  .reduce((a, b) => a + b, 0) // 0 prevents "no orders" throw
```

- `map` doesn't transform types unless you tell it to
- `+` operator does string concatenation when either operand is a string
- TypeScript would catch this if `amount` were typed as `number`

</details>

<details>
<summary>🔗 Follow-up</summary>

- `flatMap` for one-to-many transforms
- `reduce` with an accumulator object (groupBy pattern)
- TypeScript `strict` catching the string/number mismatch

</details>

---

## JS-E8 · The Config Merge That Loses Nested Keys

**Concept:** Destructuring

<details>
<summary>📋 Scenario</summary>

```js
function init({ host, port, options: { timeout, retries } = {} }) { ... }
```

- `init({ host: 'localhost', port: 3000 })` — works ✅  
- `init({ host: 'localhost', port: 3000, options: { timeout: 5000 } })` — `retries` is `undefined`, later code does `for (let i = 0; i < retries; i++)` → infinite loop with `NaN` ❌

</details>

**Ask:** Why doesn't the default `= {}` save us here? How do you properly default nested destructured values?

<details>
<summary>✅ Expected Signals</summary>

- `= {}` only applies when `options` is `undefined`
- When `options` is `{ timeout: 5000 }`, the default is **skipped** — `retries` is simply absent
- **Fix:** default each nested field:
  ```js
  { timeout = 3000, retries = 3 } = {}
  ```
- Or use a default-merge pattern:
  ```js
  const opts = { timeout: 3000, retries: 3, ...options };
  ```

</details>

<details>
<summary>🔗 Follow-up</summary>

- Destructuring in function signatures vs body (readability trade-off)
- Rest in destructuring (`{ known, ...rest }`)
- Aliased destructuring (`{ host: hostname }`)

</details>

---

## JS-E9 · The Array Copy That Mutated the Original

**Concept:** Spread and rest operators

<details>
<summary>📋 Scenario</summary>

```js
const sorted = [...users].sort(byName); // ✅ Works — original order preserved

const copy = [...users];
copy[0].name = 'REDACTED';
// ❌ users[0].name is now 'REDACTED' too!
```

Bug filed: "copying the array doesn't work."

</details>

**Ask:** Why did spread protect against `sort` mutation but not against property mutation?

<details>
<summary>✅ Expected Signals</summary>

- Spread creates a **shallow copy** — new array, same object references
- `sort()` mutates the array itself (reorders) → new array protects original ordering
- But objects inside are shared references → property changes affect both
- **Fix:** `structuredClone(users)` or `users.map(u => ({...u}))` for one level deep

</details>

<details>
<summary>🔗 Follow-up</summary>

- `structuredClone` limitations (no functions, no DOM nodes)
- Rest parameters in functions (`...args`)
- Spread in object literals for shallow merge

</details>

---

## JS-E10 · The SQL Injection in a Template Literal

**Concept:** Template literals

<details>
<summary>📋 Scenario</summary>

```js
const q = `SELECT * FROM users WHERE name = '${userInput}'`;
```

Code review flags SQL injection risk. Dev argues "it's not string concatenation, it's a template literal, so it's safe."

</details>

**Ask:** Why is this NOT safe? What's the proper way to build parameterized queries?

<details>
<summary>✅ Expected Signals</summary>

- Template literals are syntactic sugar for concatenation, **not** sanitization
- Proper fix: parameterized queries
  ```js
  db.query('SELECT ... WHERE name = $1', [userInput])
  ```
- Tagged templates CAN sanitize (like `html` in lit-html), but bare template literals do not
- Knows the difference between *interpolation* and *parameterization*

</details>

<details>
<summary>🔗 Follow-up</summary>

- Tagged template literals (`sql`, `css` in styled-components)
- `String.raw`
- Multi-line strings vs template literals

</details>

---

## JS-E11 · The Validation That Passes for Null

**Concept:** `typeof` and `instanceof`

<details>
<summary>📋 Scenario</summary>

```js
if (typeof data === 'object') {
  processObject(data); // 💥 Crashes when data is null
}
```

`typeof null === 'object'` — `null` slips through and `processObject` tries to access `null.id`.

</details>

**Ask:** Why is `typeof null` an object? How do you properly type-check in JS?

<details>
<summary>✅ Expected Signals</summary>

- `typeof null === 'object'` is a **legacy bug** in JS (since 1995, can't be fixed without breaking the web)
- Proper null check: `data !== null && typeof data === 'object'`
- For arrays: `Array.isArray()`
- For class instances: `instanceof`
- `typeof` returns `'function'` for functions, `'undefined'` for undefined

</details>

<details>
<summary>🔗 Follow-up</summary>

- `instanceof` pitfalls across iframes/realms
- `Symbol.hasInstance`
- TypeScript type guards (`is` keyword), discriminated unions

</details>

---

## JS-E12 · The Date That Became `"undefined"` in Storage

**Concept:** JSON `parse`/`stringify` gotchas

<details>
<summary>📋 Scenario</summary>

State stored to localStorage:

```js
localStorage.setItem('state', JSON.stringify(state));
```

State includes a `Map`, a `Date`, a `Set`, and a function. After `JSON.parse`:

| Type | Result |
|------|--------|
| `Map` | `{}` |
| `Date` | ISO string (stays a string) |
| `Set` | `{}` |
| Function | Gone entirely |

</details>

**Ask:** What does `JSON.stringify` drop or transform, and how do you handle these types?

<details>
<summary>✅ Expected Signals</summary>

- Drops: functions, `undefined`, Symbols
- `Map`/`Set` → `{}` (no JSON representation)
- `Date` → ISO string (but `JSON.parse` doesn't convert back)
- **Fix:** custom `replacer`/`reviver` functions, or `superjson`, or serialize Map/Set as arrays
- Knows `toJSON()` method on objects is called by stringify

</details>

<details>
<summary>🔗 Follow-up</summary>

- Circular reference handling (`JSON.stringify` throws)
- `structuredClone` as deep copy alternative (handles Map/Set/Date natively)
- `BigInt` serialization failure

</details>

---

## JS-E13 · The Event Handler That Lost `this`

**Concept:** `this` keyword

<details>
<summary>📋 Scenario</summary>

Class-based React component (legacy codebase):

```jsx
class Timer extends Component {
  handleClick() {
    this.setState({...}) // 💥 Cannot read properties of undefined
  }
  render() {
    return <button onClick={this.handleClick}>Start</button>
  }
}
```

</details>

**Ask:** Why is `this` undefined in the handler? Give three ways to fix it.

<details>
<summary>✅ Expected Signals</summary>

`this.handleClick` is passed as a callback, losing its `this` binding (strict mode → `undefined`).

**Three fixes:**
1. `onClick={this.handleClick.bind(this)}` (in render or constructor)
2. `onClick={() => this.handleClick()}` (arrow wrapper)
3. Class field: `handleClick = () => { ... }` (arrow captures `this` lexically)

Knows this is why functional components with hooks avoid the problem entirely.

</details>

<details>
<summary>🔗 Follow-up</summary>

- `call`/`apply`/`bind` mechanics
- `this` in `setTimeout` callbacks
- `globalThis`
- How `this` works in Node.js modules vs browser scripts

</details>

---

## JS-E14 · The Arrow Function That Can't Be a Constructor

**Concept:** Arrow functions vs regular functions

<details>
<summary>📋 Scenario</summary>

A dev refactors utility functions to arrow functions. One is used as a constructor:

```js
const User = (name) => { this.name = name; };
new User('Alice'); // 💥 User is not a constructor
```

</details>

**Ask:** What can regular functions do that arrow functions cannot? When should you prefer one over the other?

<details>
<summary>✅ Expected Signals</summary>

**Arrow functions lack:**
- Own `this` (lexical instead)
- `arguments` object
- `prototype` property
- Cannot be used with `new`

**Prefer arrow for:** callbacks, lexical `this`  
**Prefer regular (or class) for:** constructors, methods that need `this` binding

`arguments` can be replaced by rest params in arrow functions.

</details>

<details>
<summary>🔗 Follow-up</summary>

- Arrow functions in object methods (`this` gotcha)
- Generator functions (can't be arrow)
- `new.target` in constructors
- Method shorthand in object literals

</details>

---

## JS-E15 · The Undo Feature That Undoes Everything

**Concept:** Shallow vs deep copy

<details>
<summary>📋 Scenario</summary>

An editor implements undo by pushing state snapshots:

```js
history.push(currentState);
```

User edits a nested property:

```js
currentState.doc.title = 'New';
// ALL history entries show the new title!
```

</details>

**Ask:** Why did this happen, and what's the right copying strategy for undo history?

<details>
<summary>✅ Expected Signals</summary>

- `history.push(currentState)` pushes a **reference**, not a copy
- Even `{...currentState}` only shallow-copies one level — `doc` is still shared
- **Fix:** `structuredClone(currentState)` for true deep copy before pushing
- Or use immutable data pattern where every edit creates new objects (like Immer's `produce`)
- Knows the performance trade-off: deep cloning large state on every edit can be expensive

</details>

<details>
<summary>🔗 Follow-up</summary>

- Immer's structural sharing for efficient immutable updates
- `structuredClone` vs `JSON.parse(JSON.stringify())` (latter drops functions/dates/Maps)
- `immutable.js` and when it's worth the dependency

</details>

---
