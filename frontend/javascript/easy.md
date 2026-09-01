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

