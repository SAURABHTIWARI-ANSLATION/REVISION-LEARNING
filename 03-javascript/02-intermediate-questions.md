# JavaScript Intermediate Questions - Q81 to Q160

> Focus: Ab syntax se aage jaakar "why it works this way" samajhna hai. Ye section frontend interviews me bahut high value hai.

## Intermediate Question Bank

| No | Question | Interview Answer | Example / Remember |
| --- | --- | --- | --- |
| 81 | What is an execution context? | Execution context is the environment where JavaScript code runs, including variables, scope, and `this`. | Global context first, then function contexts. |
| 82 | What is the call stack? | Call stack tracks currently executing functions in last-in-first-out order. | Function call push hota hai, return par pop hota hai. |
| 83 | What is lexical environment? | Lexical environment stores local variables and reference to outer scope based on where code is written. | Scope is decided by code position. |
| 84 | What is closure? | Closure means a function remembers variables from its outer lexical scope even after outer function finishes. | Counter, private state, function factory. |
| 85 | What is IIFE? | Immediately Invoked Function Expression runs as soon as it is created. | `(function () { console.log("run"); })();` |
| 86 | What are higher-order functions? | Functions that take another function as argument or return a function. | `map`, `filter`, `reduce`. |
| 87 | What is a pure function? | Pure function returns same output for same input and has no side effects. | `add(2, 3)` always gives `5`. |
| 88 | What is immutability? | Immutability means not changing existing data, but creating updated copies. | Useful in React state updates. |
| 89 | Shallow copy vs deep copy? | Shallow copy copies first level only. Deep copy also copies nested objects. | Spread is shallow. |
| 90 | `Object.assign` vs spread? | Both can shallow-copy objects. Spread is concise, `Object.assign` can merge into target object. | `{ ...user, active: true }` |
| 91 | What is `structuredClone`? | It creates a deep clone for many structured data types supported by the structured clone algorithm. | `const copy = structuredClone(data);` |
| 92 | What are prototypes? | Every object can inherit properties/methods from another object through prototype linkage. | Arrays inherit from `Array.prototype`. |
| 93 | What is prototype chain? | If property is not found on object, JS searches its prototype chain. | `arr.map` comes from prototype. |
| 94 | What is constructor function? | A function used with `new` to create objects and set initial properties. | `function User(name) { this.name = name; }` |
| 95 | What are classes in JS? | Classes are syntax over prototype-based inheritance, used to create objects with constructor and methods. | `class User { constructor(name) {} }` |
| 96 | What are `extends` and `super`? | `extends` creates subclass. `super` calls parent constructor or methods. | `class Admin extends User {}` |
| 97 | What is `this` in global context? | In browsers non-module scripts, global `this` points to `window`. In modules, top-level `this` is different. | Always check runtime and strict mode. |
| 98 | What is `this` in object method? | In a normal method call, `this` usually refers to the object before the dot. | `user.say()` means `this` is `user`. |
| 99 | What is `this` in arrow function? | Arrow functions do not create their own `this`; they capture `this` from outer scope. | Useful in callbacks, tricky in object methods. |
| 100 | `call`, `apply`, `bind` difference? | `call` invokes with arguments, `apply` invokes with array arguments, `bind` returns new bound function. | `fn.call(obj, a)`, `fn.apply(obj, [a])`. |
| 101 | What is event bubbling? | Event starts from target and moves upward to ancestors. | Button click bubbles to parent div. |
| 102 | What is event capturing? | Event travels from root down to target before bubbling phase. | Use `{ capture: true }`. |
| 103 | What is event delegation? | Attach one listener to parent and handle events from child targets. | Useful for dynamic lists. |
| 104 | What are custom events? | Custom events are developer-created events for communication between components or DOM nodes. | `new CustomEvent("cart:add")` |
| 105 | `DOMContentLoaded` vs `load`? | `DOMContentLoaded` fires after HTML parsed. `load` waits for images, CSS, and subresources too. | Use DOMContentLoaded for DOM-ready code. |
| 106 | Reflow vs repaint? | Reflow recalculates layout. Repaint redraws pixels. Reflow is usually more expensive. | Avoid layout thrashing. |
| 107 | What is debounce? | Debounce delays execution until activity stops for a wait time. | Search input API call after typing stops. |
| 108 | What is throttle? | Throttle limits execution to once per time interval. | Scroll or resize handler. |
| 109 | What is a Promise? | Promise represents eventual completion or failure of async work. | pending, fulfilled, rejected. |
| 110 | Promise states? | A promise starts pending, then settles as fulfilled or rejected. | Settled promise cannot change state again. |
| 111 | `then`, `catch`, `finally`? | `then` handles success, `catch` handles rejection, `finally` runs cleanup after settlement. | `fetch(url).then(...).catch(...)` |
| 112 | What is `Promise.all`? | It waits for all promises to fulfill, or rejects when any one rejects. | Use for dependent batch success. |
| 113 | What is `Promise.allSettled`? | It waits for all promises to settle and returns status for each. | Useful when partial failure allowed. |
| 114 | What is `Promise.race`? | It settles with the first promise that settles, success or failure. | Timeout race pattern. |
| 115 | What is `Promise.any`? | It fulfills with first fulfilled promise and rejects only if all reject. | Use for first successful source. |
| 116 | What is `async/await`? | `async/await` is syntax over promises that makes async code look sequential. | `const data = await response.json();` |
| 117 | How to handle errors in async/await? | Use `try...catch` around awaited operations. | `try { await save() } catch (error) {}` |
| 118 | Microtasks vs macrotasks? | Microtasks run after current stack before next task. Timers and events are tasks. | Promise callbacks are microtasks. |
| 119 | What is event loop? | Event loop coordinates call stack, task queue, microtask queue, and rendering. | Single thread, async scheduling. |
| 120 | What is Fetch API? | Fetch API makes HTTP requests and returns a promise for Response. | `fetch("/api/users")` |
| 121 | Why check `response.ok`? | Fetch only rejects on network errors, not HTTP error status. `response.ok` checks 200-299 range. | Handle 404 manually. |
| 122 | How to handle HTTP status errors? | Check `response.ok`; throw custom error if false. | `if (!res.ok) throw new Error("Failed");` |
| 123 | What is AbortController? | AbortController can cancel fetch or other abortable async operations. | Useful for search and route changes. |
| 124 | What is CORS? | CORS is browser security mechanism controlling cross-origin requests. | Server must allow origin. |
| 125 | How do async scripts affect page loading? | Async scripts execute whenever downloaded, so order is not guaranteed. | Use `defer` for ordered DOM scripts. |
| 126 | How do module scripts load? | Browser module scripts are deferred by default and run in strict mode. | `<script type="module">` |
| 127 | What is Map? | Map stores key-value pairs where keys can be any value. | `map.set(user, "online")` |
| 128 | What is Set? | Set stores unique values. | `new Set([1, 1, 2])` has 1 and 2. |
| 129 | What is WeakMap? | WeakMap has object keys held weakly, so it does not prevent garbage collection. | Private metadata for objects. |
| 130 | What is WeakSet? | WeakSet stores objects weakly and is useful for tracking object presence. | Cannot iterate WeakSet. |
| 131 | What are iterables? | Iterables implement a protocol that allows `for...of` iteration. | Arrays, strings, maps, sets. |
| 132 | What is iterator protocol? | Iterator returns objects with `value` and `done` from `next()`. | Basis of custom iteration. |
| 133 | What are generators? | Generator functions can pause and resume using `yield`. | `function* ids() { yield 1; }` |
| 134 | `for...of` vs `for...in`? | `for...of` iterates values of iterable. `for...in` iterates enumerable property keys. | Use `for...of` for arrays. |
| 135 | What are property descriptors? | Descriptors define property behavior like writable, enumerable, configurable, getter, setter. | `Object.getOwnPropertyDescriptor(obj, "x")` |
| 136 | `Object.keys`, `values`, `entries`? | They return enumerable own keys, values, or key-value pairs. | `Object.entries(user)` |
| 137 | `Object.freeze` vs `Object.seal`? | `freeze` prevents adding, removing, and changing properties. `seal` prevents add/remove but allows writing existing writable props. | Both are shallow. |
| 138 | What are private class fields? | Private fields start with `#` and are accessible only inside class body. | `#balance = 0;` |
| 139 | What are static methods? | Static methods belong to the class itself, not instance. | `User.createGuest()` |
| 140 | What are getters and setters? | Getters read computed property-like values. Setters intercept assignment. | `get fullName() {}` |
| 141 | What is RegExp? | Regular expression is a pattern used to match text. | `/^[a-z]+$/i` |
| 142 | What are capture groups? | Capture groups extract matched subparts from regex. | `/(\d{4})-(\d{2})/` |
| 143 | Optional chaining pitfalls? | It only protects the chain where used. Later operations can still fail. | `user?.profile.name` can fail if profile missing after chain stops wrongly. |
| 144 | Nullish coalescing vs logical OR? | Nullish fallback runs only for `null` or `undefined`, while OR also treats `0`, `""`, and `false` as fallback. | `count ?? 10` keeps `0`. |
| 145 | What causes DOM memory leaks? | Detached DOM nodes, uncleared timers, and long-lived references can keep memory alive. | Remove listeners when components unmount. |
| 146 | localStorage vs cookies? | localStorage is JS-readable browser storage. Cookies are sent with HTTP requests and can have security flags. | Auth tokens need careful handling. |
| 147 | localStorage vs sessionStorage? | localStorage persists across sessions. sessionStorage lasts for one tab session. | Both store strings. |
| 148 | What is URLSearchParams? | It reads and builds query strings safely. | `new URLSearchParams(location.search).get("q")` |
| 149 | What is History API? | History API changes browser URL/history without full page reload. | `history.pushState({}, "", "/profile")` |
| 150 | What is File API? | File API lets browser JS read user-selected files. | `input.files[0]` |
| 151 | What is FormData? | FormData collects form fields for submit or fetch request body. | `new FormData(form)` |
| 152 | What are Web Workers? | Web Workers run JS on background threads, separate from main UI thread. | Useful for CPU-heavy work. |
| 153 | What is bundling? | Bundling combines modules/assets into optimized files for browser delivery. | Vite, Webpack, Rollup. |
| 154 | What is transpilation? | Transpilation converts modern code to another JS version or syntax target. | Babel can compile newer syntax. |
| 155 | What is a polyfill? | Polyfill implements missing API behavior in older environments. | Add `fetch` support in old browsers. |
| 156 | What is npm? | npm is package manager and registry commonly used in JavaScript projects. | `npm install lodash` |
| 157 | ESM vs CommonJS? | ESM uses `import/export`. CommonJS uses `require/module.exports`. ESM is standard JS module system. | Node supports both with rules. |
| 158 | What is tree shaking? | Tree shaking removes unused exports from final bundle when modules are statically analyzable. | Works well with ESM. |
| 159 | What are source maps? | Source maps connect bundled/minified code back to original source for debugging. | DevTools shows real file lines. |
| 160 | What should be tested in JS? | Test pure functions, edge cases, DOM behavior, async flows, and integration boundaries. | Unit + integration tests. |

## Deep Example 1 - Closure

```js
function createBankAccount(initialBalance) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      balance += amount;
      return balance;
    },
    getBalance() {
      return balance;
    },
  };
}

const account = createBankAccount(1000);
console.log(account.deposit(500)); // 1500
console.log(account.balance); // undefined
```

> [!TIP]
> Closure private state create kar sakta hai. `balance` directly accessible nahi hai, but returned methods usko remember karte hain.

## Deep Example 2 - `this`

```js
const user = {
  name: "Saurabh",
  normalMethod() {
    return this.name;
  },
  arrowMethod: () => {
    return this.name;
  },
};

console.log(user.normalMethod()); // "Saurabh"
console.log(user.arrowMethod());  // usually undefined in modules
```

> [!WARNING]
> Arrow function object method ke liye usually wrong choice hota hai when you need `this` as object.

## Deep Example 3 - Promise And Async/Await

```js
async function loadUser(id) {
  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new Error("User request failed");
  }

  return response.json();
}

loadUser(1)
  .then((user) => console.log(user.name))
  .catch((error) => console.error(error.message));
```

> [!IMPORTANT]
> `fetch` promise network error par reject hota hai. HTTP 404 or 500 par response milta hai, isliye `response.ok` manually check karo.

## Deep Example 4 - Event Delegation

```html
<ul id="todoList">
  <li data-id="1">Learn JS</li>
  <li data-id="2">Practice DOM</li>
</ul>

<script>
  const list = document.querySelector("#todoList");

  list.addEventListener("click", (event) => {
    const item = event.target.closest("li");
    if (!item) return;

    console.log("Clicked todo:", item.dataset.id);
  });
</script>
```

> [!TIP]
> Delegation dynamic elements ke liye powerful hai because parent listener future child elements ko bhi handle kar leta hai.
