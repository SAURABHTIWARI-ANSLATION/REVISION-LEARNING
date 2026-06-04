# JavaScript Basic Questions - Q1 to Q80

> Style: 70% English + 30% Hinglish. Answer ko interview me short bolna hai, example ko practice me likhna hai.

## Basic Question Bank

| No | Question | Interview Answer | Example / Remember |
| --- | --- | --- | --- |
| 1 | What is JavaScript? | JavaScript is a high-level programming language used to add interactivity, logic, and dynamic behavior to web pages. | `button.addEventListener("click", saveData)` |
| 2 | Is JavaScript same as Java? | No. JavaScript and Java are different languages with different syntax, runtime, and use cases. | Naam similar hai, language same nahi hai. |
| 3 | Why is JavaScript important in frontend? | HTML gives structure, CSS gives style, and JavaScript gives behavior. | Form validation, dropdown, API call, modal. |
| 4 | Where can JavaScript run? | JavaScript runs in browsers and in runtimes like Node.js, Deno, or Bun. | Browser: DOM access. Node: server/filesystem APIs. |
| 5 | What is ECMAScript? | ECMAScript is the official language standard that defines JavaScript syntax and behavior. | JavaScript is implementation, ECMAScript is standard. |
| 6 | How can JavaScript be added to HTML? | Inline, internal script, or external JS file. External is preferred for maintainability. | `<script src="app.js" defer></script>` |
| 7 | What is the difference between `async` and `defer` script loading? | `defer` downloads in parallel and executes after HTML parsing. `async` executes as soon as downloaded. | `defer` is safer when script depends on DOM order. |
| 8 | What are comments in JavaScript? | Comments are ignored by JS engine and used to explain code. | `// one line` and `/* multi line */` |
| 9 | What are variables? | Variables are named containers used to store values. | `let score = 10;` |
| 10 | Difference between `var`, `let`, and `const`? | `var` is function-scoped, `let` and `const` are block-scoped. `const` cannot be reassigned. | Prefer `const`, use `let` when value changes. |
| 11 | What is declaration vs initialization? | Declaration creates a variable name. Initialization assigns its first value. | `let name; name = "Saurabh";` |
| 12 | What are JavaScript data types? | Primitive: string, number, boolean, undefined, null, bigint, symbol. Non-primitive: object. | `typeof "hi"` returns `"string"`. |
| 13 | Primitive vs non-primitive values? | Primitive values are copied by value. Objects are copied by reference. | `const a = {}; const b = a;` same object. |
| 14 | What does `typeof` do? | `typeof` returns a string describing the value type. | `typeof 10` is `"number"`. |
| 15 | Difference between `null` and `undefined`? | `undefined` means value is not assigned. `null` means intentionally empty. | `let x;` is undefined. `x = null` is intentional. |
| 16 | What is `NaN`? | `NaN` means Not-a-Number, but its type is number. | `Number("abc")` gives `NaN`. |
| 17 | What are truthy and falsy values? | Values converted to boolean in conditions. Falsy: `false`, `0`, `""`, `null`, `undefined`, `NaN`. | `if ("hello")` runs. |
| 18 | What is type coercion? | JavaScript can automatically convert one type to another. | `"5" + 1` gives `"51"`. |
| 19 | Difference between `==` and `===`? | `==` compares after coercion. `===` compares value and type without coercion. | Use `===` in interviews and real code. |
| 20 | What are operators? | Operators perform actions on values, such as arithmetic, comparison, assignment, and logical checks. | `a + b`, `a > b`, `a === b`. |
| 21 | What are template literals? | Template literals use backticks and allow interpolation and multiline strings. | `` `Hi ${name}` `` |
| 22 | Common string methods? | `trim`, `toLowerCase`, `includes`, `slice`, `replace`, `split` are common string methods. | `" JS ".trim()` gives `"JS"`. |
| 23 | Common number methods? | `toFixed`, `parseInt`, `parseFloat`, `Number.isNaN` are common number helpers. | `(12.345).toFixed(2)` gives `"12.35"`. |
| 24 | What is BigInt? | BigInt represents integers larger than safe Number integer range. | `9007199254740993n` |
| 25 | What is Symbol? | Symbol creates a unique primitive value, often used as hidden or unique object keys. | `const id = Symbol("id")` |
| 26 | What is an array? | Array is an ordered list-like object. | `const skills = ["HTML", "CSS", "JS"];` |
| 27 | What is an object? | Object stores key-value pairs. | `const user = { name: "Saurabh" };` |
| 28 | Dot notation vs bracket notation? | Dot notation is direct. Bracket notation is useful for dynamic keys or special key names. | `user.name`, `user["name"]` |
| 29 | What is a function? | Function is a reusable block of code that can accept input and return output. | `function add(a, b) { return a + b; }` |
| 30 | Function declaration vs expression? | Declaration is hoisted with body. Expression is assigned to a variable and follows variable rules. | `const add = function(a, b) { return a + b; }` |
| 31 | What are arrow functions? | Arrow functions provide shorter syntax and do not have their own `this`. | `const add = (a, b) => a + b;` |
| 32 | Parameters vs arguments? | Parameters are names in function definition. Arguments are actual values passed during call. | `function greet(name) {}` then `greet("Aman")`. |
| 33 | What are default parameters? | Default parameters give fallback values when argument is missing. | `function greet(name = "Guest") {}` |
| 34 | What does `return` do? | `return` sends a value out of function and stops execution inside that function. | `return total;` |
| 35 | What is scope? | Scope decides where a variable can be accessed. | Block, function, global. |
| 36 | Global, function, and block scope? | Global is accessible everywhere, function scope inside function, block scope inside `{}` for `let` and `const`. | `if (true) { let x = 1; }` |
| 37 | What is hoisting? | Hoisting is JavaScript behavior where declarations are processed before code execution. | Function declarations can be called before written. |
| 38 | What is Temporal Dead Zone? | TDZ is the time from block start until `let` or `const` declaration is initialized. | Accessing before declaration throws error. |
| 39 | What is control flow? | Control flow decides which code runs and when. | `if`, `else`, `switch`, loops. |
| 40 | What are loops? | Loops repeat code until a condition is complete. | `for`, `while`, `for...of`. |
| 41 | Difference between `break` and `continue`? | `break` exits loop. `continue` skips current iteration and moves next. | Use `break` when item found. |
| 42 | What is `switch`? | `switch` checks one value against multiple cases. | Useful for role, status, command. |
| 43 | What is `try...catch`? | It handles runtime errors without crashing the whole flow. | `try { JSON.parse(text) } catch (e) {}` |
| 44 | What is strict mode? | Strict mode makes JavaScript more secure by throwing errors for unsafe patterns. | `"use strict";` |
| 45 | Common console methods? | `log`, `warn`, `error`, `table`, `time` help debugging. | `console.table(users)` |
| 46 | What is DOM? | DOM is the browser's object representation of HTML document. | JS uses DOM to read/change page. |
| 47 | `querySelector` vs `getElementById`? | `querySelector` accepts CSS selector. `getElementById` finds by id only and is fast/simple. | `document.querySelector(".card")` |
| 48 | `textContent` vs `innerHTML`? | `textContent` treats text safely. `innerHTML` parses HTML and can be risky with user data. | Prefer `textContent` for user text. |
| 49 | How to create and remove elements? | Use `createElement`, `append`, `remove`, or related DOM methods. | `list.append(item)` |
| 50 | What are events? | Events are browser signals for user/browser actions. | click, input, submit, keydown. |
| 51 | What is `addEventListener`? | It attaches an event handler to an element without overwriting other handlers. | `btn.addEventListener("click", fn)` |
| 52 | What is event object? | Event object contains details about event, target, keys, mouse position, etc. | `event.target.value` |
| 53 | What is `preventDefault`? | It stops browser's default action for an event. | Stop form auto-submit. |
| 54 | What is `stopPropagation`? | It stops event from bubbling/capturing further. | Use carefully, because parent handlers stop receiving event. |
| 55 | How does JS handle forms? | JS can read inputs, validate data, and submit using browser or fetch APIs. | `new FormData(form)` |
| 56 | What is JSON? | JSON is a text format for structured data exchange. | APIs commonly send JSON. |
| 57 | `JSON.parse` vs `JSON.stringify`? | `parse` converts JSON string to JS value. `stringify` converts JS value to JSON string. | `JSON.parse('{"a":1}')` |
| 58 | What is Date object? | Date object works with dates and times. | `new Date()` |
| 59 | What is Math object? | Math provides numeric utilities like random, round, max, min. | `Math.max(2, 8)` |
| 60 | What is `setTimeout`? | It schedules code once after delay. | `setTimeout(fn, 1000)` |
| 61 | What is `setInterval`? | It repeats code after every delay until cleared. | `clearInterval(id)` stops it. |
| 62 | What is a callback? | Callback is a function passed into another function to run later. | `setTimeout(() => {}, 500)` |
| 63 | `push`, `pop`, `shift`, `unshift`? | These mutate array by adding/removing from end or start. | `push` adds end, `pop` removes end. |
| 64 | `slice` vs `splice`? | `slice` returns copy without mutating. `splice` changes original array. | `arr.slice(1, 3)` |
| 65 | What is `map`? | `map` transforms each item and returns a new array. | `[1,2].map(n => n * 2)` |
| 66 | What is `filter`? | `filter` keeps items that pass condition and returns a new array. | `users.filter(u => u.active)` |
| 67 | What is `reduce`? | `reduce` converts array into a single result. | Sum, grouping, object building. |
| 68 | `forEach` vs `map`? | `forEach` is for side effects. `map` returns transformed array. | Use `map` when new array needed. |
| 69 | `find` vs `findIndex`? | `find` returns matching item. `findIndex` returns matching index. | If not found: `undefined` or `-1`. |
| 70 | What is `includes`? | It checks if array/string contains a value. | `roles.includes("admin")` |
| 71 | What is spread operator? | Spread expands iterable/object values. | `[...oldItems, newItem]` |
| 72 | What is rest parameter? | Rest collects remaining arguments into an array. | `function sum(...nums) {}` |
| 73 | What is destructuring? | Destructuring extracts values from arrays/objects into variables. | `const { name } = user;` |
| 74 | What is optional chaining? | It safely reads nested properties and returns undefined if path is missing. | `user.profile?.city` |
| 75 | What is nullish coalescing? | It gives fallback only when value is `null` or `undefined`. | `count ?? 0` |
| 76 | What are modules? | Modules split code into reusable files with their own scope. | `export` and `import`. |
| 77 | Named export vs default export? | Named exports use exact names. Default export is one main export per module. | `export const x = 1; export default App;` |
| 78 | What is localStorage? | localStorage stores string data in browser with no automatic expiry. | `localStorage.setItem("theme", "dark")` |
| 79 | What are errors in JS? | Errors represent problems during parsing or execution. | SyntaxError, TypeError, ReferenceError. |
| 80 | How do you debug JavaScript? | Use browser DevTools, console, breakpoints, network tab, and small reproducible cases. | Debug step-by-step, guess mat karo. |

## Deep Example 1 - `var`, `let`, `const`

```js
var oldName = "A";
let score = 10;
const appName = "Revision Learning";

score = 20; // allowed
// appName = "New"; // TypeError, const reassignment not allowed

if (true) {
  var functionScoped = "visible outside block";
  let blockScoped = "visible only inside block";
}

console.log(functionScoped);
// console.log(blockScoped); // ReferenceError
```

> [!TIP]
> Interview answer: Use `const` by default, `let` when reassignment needed, and avoid `var` in modern JavaScript because its function scope can create confusion.

## Deep Example 2 - Coercion And Equality

```js
console.log("5" + 1);  // "51", string concatenation
console.log("5" - 1);  // 4, numeric conversion
console.log(5 == "5"); // true, coercion happens
console.log(5 === "5"); // false, type different
```

> [!WARNING]
> Interview me `==` vs `===` common trap hai. Professional code me mostly `===` use karo because it avoids hidden type conversion.

## Deep Example 3 - DOM Event

```html
<button id="saveBtn">Save</button>
<p id="status"></p>

<script>
  const button = document.querySelector("#saveBtn");
  const status = document.querySelector("#status");

  button.addEventListener("click", () => {
    status.textContent = "Saved successfully";
  });
</script>
```

> [!IMPORTANT]
> DOM me JS HTML ko read/change karta hai. User action event banata hai, listener callback run karta hai, and UI update hoti hai.
