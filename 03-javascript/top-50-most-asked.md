# Top 50 Most Asked JavaScript Interview Questions

> Limited time hai to ye file pehle revise karo. Har answer ko 30-60 seconds me explain karne ka target rakho.

## Must-Prepare List

| No | Question | Short Interview Answer | Example Hook |
| --- | --- | --- | --- |
| 1 | What is JavaScript? | A high-level language used for web interactivity and also server-side runtime code. | Browser DOM + Node.js. |
| 2 | `var` vs `let` vs `const`? | `var` is function-scoped, `let`/`const` are block-scoped, `const` cannot be reassigned. | Prefer `const`, then `let`. |
| 3 | What are JS data types? | Primitive types plus object. Primitive values copy by value, objects by reference. | string, number, boolean, null, undefined. |
| 4 | `null` vs `undefined`? | `undefined` means not assigned, `null` means intentionally empty. | `let x; x = null;` |
| 5 | `==` vs `===`? | `==` coerces types, `===` checks type and value. | Use `===`. |
| 6 | What are truthy/falsy values? | Values converted to boolean in conditions. | Falsy: `0`, `""`, `null`, `undefined`, `NaN`, `false`. |
| 7 | What is type coercion? | Automatic type conversion by JavaScript. | `"5" + 1` becomes `"51"`. |
| 8 | What is hoisting? | Declarations are processed before code execution. | Function declarations are callable early. |
| 9 | What is TDZ? | Time before `let`/`const` initialization where access throws ReferenceError. | `console.log(x); let x = 1;` |
| 10 | What is scope? | Scope controls where variables are accessible. | global, function, block. |
| 11 | What is closure? | Function remembers outer lexical scope variables after outer function finishes. | Counter/private state. |
| 12 | What is callback? | Function passed into another function to run later. | `setTimeout(callback, 1000)`. |
| 13 | Higher-order function? | Function that receives or returns another function. | `map`, `filter`, `reduce`. |
| 14 | Arrow function vs normal function? | Arrow is shorter and has lexical `this`. Normal function has dynamic `this`. | Avoid arrow for object method needing `this`. |
| 15 | What is `this`? | `this` is value decided mostly by function call-site. | `obj.method()` gives `this = obj`. |
| 16 | `call`, `apply`, `bind`? | Explicitly set `this`; `bind` returns a new function. | `fn.call(obj)`. |
| 17 | What is prototype? | Object inheritance mechanism used by JavaScript. | `Array.prototype.map`. |
| 18 | What is prototype chain? | JS searches object, then prototypes until property found or chain ends. | `obj -> prototype -> null`. |
| 19 | Class in JS? | Syntax over prototype-based object creation/inheritance. | `class User {}` |
| 20 | `map` vs `forEach`? | `map` returns transformed array. `forEach` is for side effects. | Use `map` for new array. |
| 21 | `filter` vs `find`? | `filter` returns all matches array. `find` returns first match. | Active users vs one user. |
| 22 | What is `reduce`? | Converts array into single result. | Sum, group, object. |
| 23 | Shallow vs deep copy? | Shallow copies first level. Deep copies nested data too. | Spread is shallow. |
| 24 | Spread vs rest? | Spread expands values. Rest collects values. | `[...arr]`, `function fn(...args)`. |
| 25 | Destructuring? | Extract array/object values into variables. | `const { name } = user;` |
| 26 | Optional chaining? | Safely reads nested properties. | `user.profile?.city`. |
| 27 | Nullish coalescing? | Fallback only for `null` or `undefined`. | `count ?? 0`. |
| 28 | What is Promise? | Object representing eventual async success/failure. | pending, fulfilled, rejected. |
| 29 | `Promise.all` vs `allSettled`? | `all` fails fast. `allSettled` returns every result status. | Batch APIs. |
| 30 | `async/await`? | Promise syntax that makes async code look sequential. | `const data = await fetchData()`. |
| 31 | Event loop? | Runtime mechanism that coordinates stack, queues, async callbacks, and rendering. | Promise before timer. |
| 32 | Microtask vs task? | Microtasks run before next task after stack is empty. | Promise callbacks are microtasks. |
| 33 | `setTimeout(fn, 0)` behavior? | Runs after current stack and microtasks, not immediately. | Delay is minimum scheduling. |
| 34 | What is DOM? | Browser object model of HTML document. | `document.querySelector`. |
| 35 | `textContent` vs `innerHTML`? | `textContent` sets safe text. `innerHTML` parses HTML and can be risky. | XSS risk. |
| 36 | Event bubbling? | Event moves from target to ancestors. | Button click reaches parent. |
| 37 | Capturing vs bubbling? | Capturing goes top-down, bubbling goes bottom-up. | `{ capture: true }`. |
| 38 | Event delegation? | One parent listener handles child events using bubbling. | Dynamic list items. |
| 39 | `preventDefault` vs `stopPropagation`? | `preventDefault` stops default browser action. `stopPropagation` stops event travel. | Form submit vs parent click. |
| 40 | localStorage vs sessionStorage vs cookies? | localStorage persists, sessionStorage per tab, cookies can be sent with requests. | Cookies have security flags. |
| 41 | JSON parse/stringify? | Convert between JSON string and JS value. | API data exchange. |
| 42 | Fetch API? | Promise-based HTTP request API. | Check `response.ok`. |
| 43 | What is CORS? | Browser security rule for cross-origin requests. | Server must allow origin. |
| 44 | AbortController? | Cancels supported async operations like fetch. | Search input cleanup. |
| 45 | ES modules? | Standard module system using import/export with file scope. | `import { x } from "./x.js"`. |
| 46 | ESM vs CommonJS? | ESM is standard static module syntax, CommonJS uses `require`. | Node supports both with rules. |
| 47 | Map vs Object? | Map allows any key type and preserves insertion order. Object is plain key-value structure. | `map.set(obj, value)`. |
| 48 | Set use case? | Stores unique values. | Remove duplicates. |
| 49 | Debounce vs throttle? | Debounce waits until activity stops. Throttle limits frequency. | Search vs scroll. |
| 50 | How to optimize JS performance? | Measure first, reduce DOM work, split long tasks, use async APIs/workers, and avoid memory leaks. | Performance panel + batching. |

## First 20 To Prepare

1. `var`, `let`, `const`
2. Data types
3. `null` vs `undefined`
4. `==` vs `===`
5. Truthy/falsy
6. Type coercion
7. Hoisting and TDZ
8. Scope
9. Closure
10. Arrow function
11. `this`
12. Prototype chain
13. `map`, `filter`, `reduce`
14. Shallow vs deep copy
15. Promise
16. Async/await
17. Event loop
18. DOM events
19. Event delegation
20. Fetch API

## 10 Detailed Answers For Mock Interview

### 1. Closure

```js
function outer() {
  let count = 0;

  return function inner() {
    count += 1;
    return count;
  };
}

const counter = outer();
console.log(counter()); // 1
console.log(counter()); // 2
```

Answer:

> Closure means inner function apne outer lexical scope ke variables ko remember karta hai, even after outer function has returned. Iska use private state, function factory, and callbacks me hota hai.

### 2. Event Loop

```js
console.log("start");
setTimeout(() => console.log("timer"), 0);
Promise.resolve().then(() => console.log("promise"));
console.log("end");
```

Output:

```text
start
end
promise
timer
```

Answer:

> Synchronous code pehle call stack par run hota hai. Stack empty hone ke baad microtasks run hoti hain, then task queue se timer callback run hota hai.

### 3. `this`

```js
const user = {
  name: "Saurabh",
  greet() {
    return this.name;
  },
};

console.log(user.greet());
```

Answer:

> Normal function me `this` call-site se decide hota hai. `user.greet()` me method object ke through call hua, so `this` is `user`.

### 4. Prototype Chain

```js
const arr = [1, 2, 3];
console.log(arr.map((n) => n * 2));
```

Answer:

> `map` array instance ke own property me nahi hota. JS prototype chain me `Array.prototype` tak search karta hai and method milta hai.

### 5. Shallow Copy

```js
const user = {
  name: "A",
  address: { city: "Delhi" },
};

const copy = { ...user };
copy.address.city = "Mumbai";

console.log(user.address.city); // Mumbai
```

Answer:

> Spread object ka first level copy karta hai. Nested object reference same rahta hai, isliye nested mutation original ko affect kar sakta hai.

### 6. Promise Error Handling

```js
async function loadData() {
  try {
    const response = await fetch("/api/data");
    if (!response.ok) throw new Error("Request failed");
    return await response.json();
  } catch (error) {
    console.error(error.message);
  }
}
```

Answer:

> `async/await` promises ko readable banata hai. Errors handle karne ke liye `try...catch` use karte hain, and fetch me HTTP status manually check karna hota hai.

### 7. Debounce

```js
function debounce(fn, delay) {
  let timerId;

  return function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn(...args), delay);
  };
}
```

Answer:

> Debounce waits until repeated activity stops. Search input me use karte hain taaki every keypress par API call na ho.

### 8. Event Delegation

```js
document.querySelector("#list").addEventListener("click", (event) => {
  const item = event.target.closest("li");
  if (!item) return;
  console.log(item.dataset.id);
});
```

Answer:

> Parent par listener lagakar child events handle karna event delegation hai. Ye bubbling ka use karta hai and dynamic items ke liye useful hai.

### 9. XSS Risk

```js
const output = document.querySelector("#output");
output.textContent = userInput;
```

Answer:

> Untrusted user input ko `innerHTML` me directly daalna risky hai because browser HTML parse karega. `textContent` text ke roop me output karta hai.

### 10. Performance

```js
const fragment = document.createDocumentFragment();

for (const user of users) {
  const li = document.createElement("li");
  li.textContent = user.name;
  fragment.append(li);
}

list.append(fragment);
```

Answer:

> DOM updates ko batch karne se repeated layout and paint cost reduce hoti hai. Performance optimize karne se pehle DevTools se bottleneck measure karna chahiye.
