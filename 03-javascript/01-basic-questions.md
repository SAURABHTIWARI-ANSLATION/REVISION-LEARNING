# JavaScript Basic Questions - Q1 to Q80

> Style: 70% English + 30% Hinglish. `Samjho` block concept clear karne ke liye hai, `Interview Answer` block hu-be-hu bolne ke liye hai.

**Is file ko kaise padhein:**

1. Pehle **Quick Revision Table** ek baar upar se neeche scan karo - 5 minute.
2. Jo question atka, uske **Detailed Answer** pe jao (Q number same hai).
3. Interview se pehle sirf `Interview Answer` blockquotes dubara padho.

## Quick Revision Table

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

---

# Detailed Answers - Q1 to Q80

### Q1. What is JavaScript?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Web page ko insaan maano to HTML uska dhaancha hai, CSS uske kapde, aur JavaScript uska dimaag.
1995 me Brendan Eich ne ise Netscape ke liye banaya tha, sirf isliye ki page pe kuch "hone" lage —
click par kuch badle, form check ho, poora page reload na karna pade.
High-level hai (memory engine sambhalta hai), dynamically typed hai (type value se decide hota hai),
aur single-threaded hai — par event loop ki wajah se async kaam bina ruke chalta rehta hai.

**Interview Answer:**

> JavaScript is a high-level, dynamically typed, multi-paradigm programming language that adds logic and
> interactive behavior to web pages. It is single-threaded with an event loop, which lets it handle
> asynchronous work like network calls without blocking. Built for browsers in 1995, it now also runs on
> servers through runtimes like Node.js.

**Code:**

```js
// Dynamically typed: one variable, different types over time
let value = 42;
console.log(typeof value); // "number"

value = "forty two";
console.log(typeof value); // "string"

// Multi-paradigm: functional style works out of the box
console.log([1, 2, 3].map((n) => n * 2)); // [ 2, 4, 6 ]
```

> [!NOTE]
> JavaScript is **interpreted with JIT compilation** — engines like V8 parse the source, then compile hot
> paths to machine code at runtime. Calling it "purely interpreted" is outdated.

### Q2. Is JavaScript same as Java?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Naam ka dhoka hai. 1995 me Java popular tha, to Netscape ne marketing ke liye LiveScript ka naam badal kar
JavaScript rakh diya. Bas itna hi rishta hai.
Famous line: "Java is to JavaScript what ham is to hamster" — naam milta hai, cheez alag hai.
Java statically typed aur compiled hai, JVM par chalta hai, class-based inheritance use karta hai.
JavaScript dynamically typed hai, browser/Node runtime par chalta hai, aur prototype-based hai.

**Interview Answer:**

> No, they are completely different languages that only share a marketing-driven name. Java is a statically
> typed, compiled, class-based language running on the JVM. JavaScript is a dynamically typed, JIT-compiled,
> prototype-based language standardised as ECMAScript that runs in browsers and Node.js.

| Aspect | Java | JavaScript |
| --- | --- | --- |
| Typing | Static, checked at compile time | Dynamic, checked at runtime |
| Execution | Bytecode on the JVM | Parsed and JIT-compiled by an engine |
| Inheritance | Class-based | Prototype-based (`class` is sugar) |
| Standard body | Oracle / JCP | TC39 (ECMAScript) |

**Code:**

```js
// JS decides the type at runtime — no declaration needed
let x = 10;
x = "now a string"; // perfectly legal
console.log(typeof x); // "string"

// The Java equivalent would not compile:
// int x = 10; x = "now a string"; // incompatible types
```

> [!WARNING]
> **Trap:** "Then why the similar syntax?" — both borrowed C-family syntax (braces, semicolons).
> Syntax family same hai, language design bilkul alag.

### Q3. Why is JavaScript important in frontend?

**Tags:** `Must Know`

**Samjho (Hinglish):**

HTML aur CSS milkar ek poster banate hain — sundar dikhta hai, par kuch karta nahi.
JavaScript us poster ko machine bana deta hai: button dabao to kuch ho, type karo to validate ho.
Teenon ka clean division of labour hai — structure, style, behavior.
Iske bina har chhoti cheez ke liye page reload hota, jaise 1998 me hota tha. Aaj React, Vue, Angular —
sab isi ek language ke upar khade hain, kyunki browser me natively yahi chalti hai.

**Interview Answer:**

> HTML provides structure, CSS provides presentation, and JavaScript provides behavior. It is the only
> language that runs natively in the browser, so all client-side interactivity — validation, DOM updates,
> API calls, routing, state — goes through it. Every modern frontend framework is ultimately an abstraction
> over JavaScript and the DOM.

**Diagram:**

```mermaid
flowchart LR
  A["HTML - structure"] --> D["Rendered page"]
  B["CSS - presentation"] --> D
  C["JavaScript - behavior"] --> D
  D --> E["User action"]
  E --> F["JS updates DOM, no reload"]
  F --> D
```

**Code:**

```js
// Behavior layer: validate and update the UI without a page reload
const form = document.querySelector("#signup");
form.addEventListener("submit", (event) => {
  event.preventDefault(); // stop the browser's default full-page submit
  const ok = form.email.value.includes("@");
  form.querySelector(".msg").textContent = ok ? "Looks good" : "Invalid email";
});
```

> [!TIP]
> Interview me ye line achhi lagti hai: "HTML is the noun, CSS is the adjective, JavaScript is the verb."

### Q4. Where can JavaScript run?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Galatfehmi ye hai ki JS sirf browser ki cheez hai. Chalane ke liye do cheezein chahiye — ek **engine**
(V8, SpiderMonkey, JavaScriptCore) jo code samajhta hai, aur ek **runtime** jo extra APIs deta hai.
Engine same reh sakta hai, runtime badal jaata hai: browser `document` aur `fetch` deta hai, Node.js `fs`
aur `process`. Isiliye `document.querySelector` Node me crash karega — wo JS ka part hi nahi, browser ka hai.

**Interview Answer:**

> JavaScript runs anywhere there is an engine plus a host runtime. In browsers the engine is V8,
> SpiderMonkey, or JavaScriptCore, and the runtime supplies DOM and Web APIs. On servers, Node.js, Deno, and
> Bun embed an engine and supply filesystem, network, and process APIs instead — the language core is
> identical, only the host APIs differ.

**Diagram:**

```mermaid
flowchart TD
  A["ECMAScript core language"] --> B["Engine e.g. V8"]
  B --> C["Browser runtime"]
  B --> D["Node.js runtime"]
  C --> E["DOM, window, fetch, localStorage"]
  D --> F["fs, process, http, Buffer"]
```

**Code:**

```js
console.log(typeof globalThis); // "object" — portable global, ES2020

if (typeof window !== "undefined") {
  console.log("Browser", typeof document); // "object"
} else {
  console.log("Node", process.versions.node); // e.g. "22.22.3"
  console.log(typeof document); // "undefined" — no DOM here
}
```

> [!IMPORTANT]
> `globalThis` is the portable way to reach the global object. Hardcoding `window` breaks in Node,
> hardcoding `global` breaks in the browser.

### Q5. What is ECMAScript?

**Tags:** `Must Know`

**Samjho (Hinglish):**

ECMAScript ek **rulebook** hai, JavaScript us rulebook ko follow karne wala **player**.
TC39 committee naye features propose karti hai, unhe stage 0 se stage 4 tak le jaati hai,
aur har saal June me ek naya version release hota hai — ES2015, ES2016, ... ES2024.
"ES6" aur "ES2015" ek hi cheez hai; 2015 ke baad naming year-based ho gayi.
Engine banane wale is spec ko implement karte hain, isiliye same code Chrome aur Firefox me same chalta hai.

**Interview Answer:**

> ECMAScript is the standardised language specification, maintained by TC39 under Ecma International, that
> defines JavaScript's syntax, types, and semantics. JavaScript is an implementation of that specification.
> Since ES2015 the spec ships yearly, and features are added only after reaching stage 4 of the TC39 process.

**Diagram:**

```mermaid
flowchart LR
  A["TC39 proposal stage 0"] --> B["Stage 1 to 3 refinement"]
  B --> C["Stage 4 accepted"]
  C --> D["Yearly ECMAScript spec"]
  D --> E["V8, SpiderMonkey, JavaScriptCore implement it"]
```

**Code:**

```js
const list = [1, 2, 3];

const [first] = list;              // ES2015 destructuring
console.log(first);                // 1
console.log(list.includes(2));     // ES2016 -> true
console.log([[1, 2], [3]].flat()); // ES2019 -> [ 1, 2, 3 ]
console.log(null ?? "fallback");   // ES2020 -> "fallback"
console.log(list.at(-1));          // ES2022 -> 3
```

> [!NOTE]
> ECMAScript defines the **language only**. DOM, `fetch`, and `localStorage` come from WHATWG/W3C web
> standards, not from ECMAScript. Ye distinction interviewers ko impress karta hai.

### Q6. How can JavaScript be added to HTML?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Teen tareeke hain. Inline — attribute me seedha code (`onclick="..."`), sabse bura, kyunki markup aur logic
mix ho jaate hain aur strict CSP ise block karta hai. Internal — `<script>` block, chhote demos ke liye theek.
External — alag `.js` file, jo cacheable hai aur multiple pages reuse kar sakte hain; production ka default yahi.
Position bhi matter karta hai: `<head>` me bina `defer` ke script daala to HTML parsing ruk jaati hai.

**Interview Answer:**

> There are three ways: inline event attributes, an internal `<script>` block, and an external file loaded
> with `<script src>`. External files are preferred because they are cacheable, reusable across pages, and
> keep markup separate from logic. The standard pattern is `<script src="app.js" defer></script>` in the
> head, or a plain script tag just before `</body>`.

| Method | Syntax | When to use |
| --- | --- | --- |
| Inline attribute | `<button onclick="save()">` | Avoid — mixes concerns, blocked by strict CSP |
| Internal block | `<script> ... </script>` | Tiny demos, one-off page scripts |
| External file | `<script src="app.js" defer>` | Default choice, cacheable and maintainable |

**Code:**

```html
<head>
  <!-- Preferred: external + defer, safe even in head -->
  <script src="app.js" defer></script>
</head>

<body>
  <button id="saveBtn">Save</button>
  <script>
    document.querySelector("#saveBtn")
      .addEventListener("click", () => console.log("saved")); // "saved" on click
  </script>
</body>
```

> [!TIP]
> Modules load differently: `<script type="module">` is deferred by default, runs in strict mode, and gets
> its own scope — so no extra `defer` attribute is needed.

### Q7. What is the difference between `async` and `defer` script loading?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Plain `<script>` ek ziddi mehmaan hai — HTML parsing rok deta hai jab tak download aur execute na ho jaaye.
`defer` kehta hai "download parallel me karo, chalao tab jab poora HTML parse ho jaaye" — aur multiple defer
scripts document order me chalte hain. Analogy: sab guests aa gaye, dinner sab ke baithne ke baad.
`async` kehta hai "jo pehle download hua wahi pehle chalega" — order ki guarantee nahi, aur execution ke waqt
parsing pause hoti hai. Isiliye dependent scripts ke liye `defer`, independent analytics ke liye `async`.

**Interview Answer:**

> `defer` downloads the script in parallel with HTML parsing and executes it only after parsing completes,
> preserving document order across multiple deferred scripts. `async` also downloads in parallel but executes
> as soon as the download finishes, interrupting parsing and running in unpredictable order. Use `defer` for
> scripts with dependencies or DOM access, and `async` for standalone scripts like analytics.

**Diagram:**

```mermaid
flowchart TD
  A["script tag found while parsing"] --> B["Plain - parsing blocked now"]
  A --> C["defer - parallel download"]
  A --> D["async - parallel download"]
  C --> E["Runs after parsing, in document order"]
  D --> F["Runs on arrival, any order"]
```

**Code:**

```html
<!-- Order guaranteed: lib.js runs before uses-lib.js, both after parsing -->
<script src="lib.js" defer></script>
<script src="uses-lib.js" defer></script>

<!-- Order NOT guaranteed; may run before lib.js finishes -->
<script src="analytics.js" async></script>
```

> [!WARNING]
> **Trap:** "Which one is the default?" — neither. A plain `<script>` is fully render-blocking. Also both
> attributes are ignored on inline scripts; they only apply when `src` is present.

### Q8. What are comments in JavaScript?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Comments wo lines hain jinhe engine parse karke phenk deta hai — behaviour par zero asar.
Do form hain: `//` single line ke liye, `/* ... */` multi-line ke liye.
Teesra flavour JSDoc (`/** ... */`) hai, jise editors padhkar autocomplete aur type hints dete hain.
Achha comment "kya ho raha hai" nahi, "aisa kyun kiya" batata hai — "kya" to code khud dikha raha hai.
Debugging me code temporarily comment-out karna sabse common use hai.

**Interview Answer:**

> Comments are annotations ignored by the JavaScript engine. Single-line comments start with `//` and
> multi-line comments are wrapped in `/* */`. The JSDoc variant `/** */` is additionally parsed by editors
> and tooling to supply type information and documentation. Good comments explain intent, not mechanics.

**Code:**

```js
// Single-line comment — engine skips this entirely

/*
  Multi-line comment. Handy for disabling a block.
*/

/**
 * Adds two numbers.
 * @param {number} a
 * @param {number} b
 * @returns {number}
 */
function add(a, b) {
  return a + b; // trailing comment also works
}

console.log(add(2, 3)); // 5
// console.log("never runs");
```

> [!WARNING]
> **Trap:** Block comments do **not** nest — `/* outer /* inner */ rest */` ends at the first `*/` and the
> remainder becomes a syntax error. Inside an HTML `<script>`, a literal `</script>` in a comment also
> closes the tag early.

### Q9. What are variables?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Variable ek naam wala dabba hai jisme value rakhi jaati hai. Aur precisely kehna ho to: variable value ke
upar chipka hua **label** hai — value memory me hai, variable us tak pahunchne ka raasta.
Naming rules: letters, digits, `_`, `$` chal sakte hain, par digit se shuru nahi kar sakte,
aur reserved words (`class`, `return`) use nahi kar sakte. Case-sensitive hai — `name` aur `Name` alag hain.
Convention camelCase hai, aur module-level constants ke liye kabhi UPPER_SNAKE_CASE.

**Interview Answer:**

> A variable is a named binding that references a value in memory, declared with `let`, `const`, or the
> legacy `var`. Names are case-sensitive, may contain letters, digits, `$` and `_`, cannot begin with a
> digit, and cannot be reserved keywords. Modern practice is `const` by default and `let` only when the
> binding must be reassigned.

**Code:**

```js
const appName = "Revision Learning"; // cannot be reassigned
let score = 10;                      // reassignable
score = 20;
console.log(appName, score); // Revision Learning 20

const $el = "dollar ok", _private = "underscore ok";
console.log($el, _private); // dollar ok underscore ok

// const 1st = "x";   // SyntaxError: cannot start with a digit
// const class = "x"; // SyntaxError: reserved word

console.log(typeof Score); // "undefined" — case-sensitive, Score !== score
```

> [!NOTE]
> A variable holds a **reference** to a value, not the value itself, for objects. That one idea explains
> Q13 (copy by value vs reference) and why `const obj = {}` still allows `obj.key = 1`.

### Q10. Difference between `var`, `let`, and `const`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`var` purani duniya hai — function-scoped, redeclare ho sakta hai, aur hoisting ke baad `undefined` ban jaata
hai, isliye bugs chup-chaap chhup jaate hain. `let` aur `const` ES2015 me aaye, dono block-scoped hain, aur
TDZ ki wajah se declaration se pehle access karo to ReferenceError milta hai — jo actually achhi baat hai.
`const` ka matlab "constant value" nahi, "constant binding" hai — object ki properties badal sakti hain.

**Interview Answer:**

> `var` is function-scoped, can be redeclared, and is hoisted as `undefined`. `let` and `const` are
> block-scoped and sit in the Temporal Dead Zone until initialised, so accessing them early throws a
> ReferenceError. `const` prevents reassignment of the binding but does not freeze the object it points to.

| | `var` | `let` | `const` |
| --- | --- | --- | --- |
| Scope | Function | Block | Block |
| Redeclare in same scope | Yes | No | No |
| Reassign | Yes | Yes | No |
| Before declaration | `undefined` | TDZ error | TDZ error |

**Code:**

```js
if (true) { var v = "var"; let l = "let"; }
console.log(v);    // "var" — escaped the block
// console.log(l); // ReferenceError: l is not defined

const cfg = { theme: "dark" };
cfg.theme = "light"; // mutating a const object is allowed
// cfg = {};         // TypeError: Assignment to constant variable.

const a = [], b = [];
for (var i = 0; i < 3; i++) a.push(() => i);
for (let j = 0; j < 3; j++) b.push(() => j);
console.log(a.map((f) => f())); // [ 3, 3, 3 ] — one shared i
console.log(b.map((f) => f())); // [ 0, 1, 2 ] — fresh binding per iteration
```

> [!IMPORTANT]
> The `[3, 3, 3]` vs `[0, 1, 2]` loop is the most common follow-up here. `let` creates a **new binding on
> every iteration**; `var` creates one binding for the whole function.

### Q11. What is declaration vs initialization?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Declaration matlab naam register karna; initialization matlab us naam me **pehli baar** value daalna.
Uske baad har change assignment kehlata hai. Analogy: bank account kholna = declaration, pehla deposit =
initialization, baaki deposits = assignment. `var`/`let` bina value ke declare karo to `undefined` milta hai,
par `const` bina initialization ke declare ho hi nahi sakta — SyntaxError.

**Interview Answer:**

> Declaration introduces a variable name into a scope; initialization assigns it its first value. They
> usually happen in one statement but are two separate steps. A declared but uninitialized `var` or `let`
> holds `undefined`, whereas `const` must be initialized at declaration time or it is a SyntaxError.

**Diagram:**

```mermaid
flowchart LR
  A["let name;"] --> B["Declared, value is undefined"]
  B --> C["name = 'Saurabh'"]
  C --> D["Initialized, first value set"]
  D --> E["name = 'Aman' is reassignment"]
```

**Code:**

```js
let name;          // declaration only
console.log(name); // undefined

name = "Saurabh";  // initialization (first assignment)
name = "Aman";     // reassignment, not initialization
console.log(name); // Aman
// const missing;  // SyntaxError: Missing initializer in const declaration

try { console.log(later); let later = 1; }
catch (e) { console.log(e.constructor.name); } // "ReferenceError" — declared, not initialized
```

> [!NOTE]
> TDZ exists precisely because a `let`/`const` binding is **declared but uninitialized** between block start
> and its declaration line. The name exists; the value slot is empty, so the engine refuses to read it.

### Q12. What are JavaScript data types?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Do family hain. Primitives 7 hain: `string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol` —
immutable, value se copy hote hain. Doosra hai `object`, jisme arrays, functions, `Date`, `Map` sab aate hain —
ye reference se copy hote hain. `number` ek hi numeric type hai (64-bit IEEE 754 float), isiliye
`0.1 + 0.2 !== 0.3` aata hai; `bigint` (ES2020) bade integers ke liye. Trick: "7 primitives + 1 object".

**Interview Answer:**

> JavaScript has seven primitive types — string, number, boolean, undefined, null, bigint, and symbol — plus
> the object type, which covers arrays, functions, dates, and maps. Primitives are immutable and copied by
> value; objects are mutable and copied by reference. Numbers are IEEE 754 doubles, which is why decimal
> arithmetic can be imprecise.

**Diagram:**

```mermaid
flowchart TD
  A["JavaScript value"] --> B["Primitive"]
  A --> C["Object"]
  B --> D["string, number, boolean"]
  B --> E["undefined, null"]
  B --> F["bigint, symbol"]
  C --> G["Array, Function, Date, Map, Set"]
```

**Code:**

```js
console.log(typeof "hi", typeof 42, typeof true); // string number boolean
console.log(typeof undefined, typeof 10n);        // undefined bigint
console.log(typeof Symbol("id"), typeof {});      // symbol object
console.log(typeof null); // "object" <- historic bug, null IS a primitive

console.log(0.1 + 0.2, 0.1 + 0.2 === 0.3);            // 0.30000000000000004 false
console.log(Number.MAX_SAFE_INTEGER);                 // 9007199254740991
console.log(9007199254740991n + 2n);                  // 9007199254740993n — BigInt is exact
```

> [!IMPORTANT]
> `typeof null === "object"` is a 1995 bug kept for backward compatibility. `null` is still a primitive —
> confirm with `Object.prototype.toString.call(null)`, which returns `"[object Null]"`.

### Q13. Primitive vs non-primitive values?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Primitive copy karo to uski **photocopy** banti hai — dono alag, ek badlo doosra safe.
Object copy karo to sirf **address** copy hota hai — dono variables ek hi ghar ka pata rakhte hain, ek se
paint karo to doosre ko bhi naya rang dikhega. Isiliye `{} === {}` false hai.
Practical asar: function me object bhejkar mutate karo to caller ka data bhi badal jaata hai.

**Interview Answer:**

> Primitives are immutable and assigned by value, so copying creates an independent value. Objects, arrays,
> and functions are assigned by reference, so two variables can point at the same object and see each
> other's mutations. Primitives compare by value, objects compare by identity.

**Diagram:**

```mermaid
flowchart LR
  A["let p1 = 10"] --> B["value 10"]
  C["let p2 = p1"] --> D["separate copy 10"]
  E["const o1"] --> F["one object in heap"]
  G["const o2 = o1"] --> F
```

**Code:**

```js
let p1 = 10, p2 = p1;
p2 = 20;
console.log(p1, p2); // 10 20 — independent copies

const o1 = { n: 1 }, o2 = o1;
o2.n = 99;
console.log(o1.n, o1 === o2); // 99 true — same reference, o1 changed too

const c1 = { n: 1 }, c2 = { ...c1 }; // shallow copy breaks the top-level link
c2.n = 5;
console.log(c1.n, c1 === c2, {} === {}); // 1 false false
```

> [!WARNING]
> **Trap:** "Is a shallow copy enough?" — no. `{...obj}` copies nested objects by reference, so
> `copy.address.city = "X"` still mutates the original. Use `structuredClone(obj)` for a deep copy.

### Q14. What does `typeof` do?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`typeof` ek unary operator hai jo value ka type ek **string** ke roop me return karta hai.
Do famous kamiyaan hain: `typeof null` deta hai `"object"` (1995 ka bug, ab fix karo to poora web toot jaayega),
aur arrays bhi `"object"` dete hain — isliye array check ke liye hamesha `Array.isArray()` use karo.
Ek kaam jo sirf `typeof` kar sakta hai: undeclared variable check karna bina crash kiye.
Par dhyaan rakho, `let`/`const` ke TDZ me `typeof` bhi throw karta hai.

**Interview Answer:**

> `typeof` returns a string describing the type of its operand. It is the only operator that can safely query
> an undeclared variable without throwing a ReferenceError. Its known quirks are `typeof null` returning
> `"object"` and all non-callable objects, including arrays, returning `"object"`.

| Value | `typeof` | Note |
| --- | --- | --- |
| `null` | `"object"` | Legacy bug, now spec-mandated |
| `[]` | `"object"` | Use `Array.isArray()` instead |
| `function(){}` | `"function"` | Only callable objects |
| `NaN` | `"number"` | NaN is a numeric value |

**Code:**

```js
console.log(typeof "hi", typeof NaN);  // string number
console.log(typeof null, typeof []);   // object object
console.log(typeof function () {});    // "function"
console.log(typeof class A {});        // "function"
console.log(Array.isArray([]));        // true — the correct array check

console.log(typeof neverDeclared); // "undefined" — no crash

try { console.log(typeof tdzVar); let tdzVar = 1; }
catch (e) { console.log(e.constructor.name); } // "ReferenceError" — TDZ beats typeof
```

> [!TIP]
> For precise checks use `Object.prototype.toString.call(value)` — it returns `"[object Null]"`,
> `"[object Array]"`, `"[object Date]"`, where `typeof` just says `"object"`.

### Q15. Difference between `null` and `undefined`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`undefined` matlab "JavaScript ne khud yahan kuch nahi rakha" — engine ki default state.
`null` matlab "developer ne jaan-boojh kar khali rakha" — intentional emptiness.
Analogy: `undefined` = form ka wo field jo aapne bhara hi nahi; `null` = field me aapne likha "None".
Engine `undefined` deta hai: uninitialized variable, missing argument, missing property, bina `return` wala
function. `null` khud se kabhi nahi aata. Default params sirf `undefined` par trigger hote hain — classic trap.

**Interview Answer:**

> `undefined` is the engine's default for a value that was never assigned — uninitialized variables, missing
> arguments, absent properties, and functions with no return. `null` is an explicit assignment meaning
> "intentionally no value". They are loosely equal but not strictly equal, and only `undefined` triggers
> default parameters.

| | `undefined` | `null` |
| --- | --- | --- |
| Set by | JavaScript engine | Developer |
| `typeof` | `"undefined"` | `"object"` (legacy bug) |
| Triggers default param | Yes | No |
| In `JSON.stringify` | Key dropped | Kept as `null` |

**Code:**

```js
let u;
console.log(u, typeof u);       // undefined "undefined"
console.log(null, typeof null); // null "object"
console.log(null == undefined, null === undefined); // true false

function greet(name = "Guest") { return name; }
console.log(greet(undefined)); // "Guest" — default kicks in
console.log(greet(null));      // null    — null is a real value

console.log(JSON.stringify({ a: undefined, b: null })); // {"b":null}
console.log(null + 1, undefined + 1); // 1 NaN — null coerces to 0
```

> [!IMPORTANT]
> `null == undefined` is `true` but neither is loosely equal to anything else — `null == 0` is `false`.
> That is why `value == null` is a legitimate shorthand for "is it null or undefined".

### Q16. What is `NaN`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`NaN` ka matlab "Not a Number", par mazedaar baat ye hai ki uska type `"number"` hi hai — kyunki wo
IEEE 754 standard ki ek special numeric value hai, "invalid number result" ka signal.
Ye tab aata hai jab arithmetic meaningful number produce nahi kar paata: `Number("abc")`, `0/0`, `Math.sqrt(-1)`.
Sabse ajeeb property: `NaN === NaN` false hai — duniya ki ekmatra value jo apne aap ke barabar nahi.
Isiliye check karne ke liye `Number.isNaN()` chahiye, purana global `isNaN()` nahi (wo pehle coerce karta hai).

**Interview Answer:**

> `NaN` is a special numeric value from the IEEE 754 standard representing an invalid or undefined arithmetic
> result, and `typeof NaN` is `"number"`. It is the only JavaScript value not equal to itself, so
> `NaN === NaN` is false. Use `Number.isNaN()` for a reliable check, because the global `isNaN()` coerces its
> argument first.

**Code:**

```js
console.log(Number("abc"), 0 / 0);       // NaN NaN
console.log(Math.sqrt(-1), parseInt("abc")); // NaN NaN
console.log(undefined + 1);              // NaN

console.log(typeof NaN);  // "number"
console.log(NaN === NaN); // false

console.log(isNaN("abc"));        // true  — coerces "abc" to NaN first
console.log(Number.isNaN("abc")); // false — "abc" is a string, not NaN
console.log(Number.isNaN(NaN));   // true  — the correct check
console.log(Object.is(NaN, NaN)); // true  — SameValue comparison

console.log([NaN].indexOf(NaN));  // -1   — uses strict equality
console.log([NaN].includes(NaN)); // true — uses SameValueZero
```

> [!WARNING]
> **Trap:** "Why does `[NaN].indexOf(NaN)` fail but `includes` work?" — `indexOf` uses `===`, while
> `includes` uses SameValueZero, which treats `NaN` as equal to itself.

### Q17. What are truthy and falsy values?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Jab koi value boolean context me aati hai (`if`, `&&`, `||`, `!`), JS use `true` ya `false` me convert karta hai.
Yaad rakhne layak baat: falsy values sirf **8** hain — `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.
Baaki **sab kuch** truthy hai — empty array `[]`, empty object `{}`, aur string `"0"` bhi.
Practical trap: `if (count)` likh diya aur `count` genuinely `0` hai, to condition skip ho jaayegi.
Aise case me `??` use karo, `||` nahi.

**Interview Answer:**

> Truthy and falsy describe how values behave when coerced to boolean in a conditional context. There are
> exactly eight falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. Everything else
> is truthy, including empty arrays, empty objects, and the string `"0"`.

**Code:**

```js
// The complete falsy list — prints false eight times
[false, 0, -0, 0n, "", null, undefined, NaN].forEach((v) => console.log(Boolean(v)));

// Surprising truthies
console.log(Boolean([]), Boolean({}));   // true true
console.log(Boolean("0"), Boolean(" ")); // true true
console.log(Boolean("false"));           // true

// The real-world bug
let count = 0;
console.log(count || 10); // 10 — wrong when 0 is valid data
console.log(count ?? 10); // 0  — correct, ?? only checks null/undefined

console.log(!!"hi"); // true — double bang is an explicit boolean cast
```

> [!TIP]
> "Empty array is falsy, right?" — No. `Boolean([])` is `true`, yet `[] == false` is also `true` because
> loose equality converts `[]` to `""` then to `0`. Two completely different mechanisms.

### Q18. What is type coercion?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Coercion matlab JS ka apne aap ek type ko doosre me badal dena. Do flavour: **implicit** (JS khud kare,
jaise `"5" - 1`) aur **explicit** (aap kaho, jaise `Number("5")`).
Sabse confusing operator `+` hai — koi bhi operand string ho to concatenation, warna addition. Baaki
arithmetic operators hamesha number me convert karte hain, isiliye `"5" + 1` = `"51"` par `"5" - 1` = `4`.

**Interview Answer:**

> Type coercion is JavaScript's automatic conversion of a value from one type to another. Implicit coercion
> happens during operations like `+` or `==`, while explicit coercion uses `Number()`, `String()`, or
> `Boolean()`. The key rule is that `+` concatenates if either operand is a string, whereas `-`, `*`, `/`,
> and `%` always coerce to numbers.

**Diagram:**

```mermaid
flowchart TD
  A["Operation with mixed types"] --> B{"Operator is plus?"}
  B -->|"yes"| C{"Either operand a string?"}
  B -->|"no"| D["Coerce both to number"]
  C -->|"yes"| E["String concatenation"]
  C -->|"no"| F["Numeric addition"]
```

**Code:**

```js
console.log("5" + 1, "5" - 1); // "51" 4 — plus concatenates, minus forces number
console.log(1 + 2 + "3");      // "33" — left to right: 3, then "33"
console.log("3" + 2 + 1);      // "321" — once a string, always a string

console.log(true + true);   // 2   — booleans become 1
console.log(null + 1);      // 1   — null becomes 0
console.log(undefined + 1); // NaN
console.log([] + {});       // "[object Object]"

console.log(Number("  7 "), Number(""), Number("abc")); // 7 0 NaN
```

> [!WARNING]
> **Trap:** "What is `1 + 2 + '3'` vs `'3' + 2 + 1`?" — `"33"` and `"321"`. Operators evaluate left to
> right, so *where* the string appears changes everything.

### Q19. Difference between `==` and `===`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`===` strict equality hai — pehle type check karta hai, type alag hua to seedha `false`, koi conversion nahi.
`==` loose equality hai — types alag hue to pehle coerce karta hai, phir compare karta hai. Yahi coercion
weird results deta hai: `"" == 0` true, `"0" == false` true, `[] == ![]` true.
Exception: `null == undefined` true hai par `null == 0` false. Rule — hamesha `===` use karo.

**Interview Answer:**

> `===` compares value and type with no conversion, while `==` applies the abstract equality algorithm and
> coerces operands when their types differ. Because that coercion produces surprising results like `"" == 0`
> being true, `===` is the default in production code. The common exception is `value == null`, which checks
> for both `null` and `undefined` at once.

**Diagram:**

```mermaid
flowchart TD
  A["Compare a with b"] --> B{"Same type?"}
  B -->|"yes"| C["Compare values directly"]
  B -->|"no, strict equality"| D["false immediately"]
  B -->|"no, loose equality"| E["Coerce, then compare"]
```

**Code:**

```js
console.log(5 == "5", 5 === "5");                   // true false
console.log(null == undefined, null === undefined); // true false
console.log(null == 0);    // false — null only ever equals undefined

console.log("" == 0);      // true
console.log("" == "0");    // false — both strings, no coercion
console.log("0" == false); // true
console.log([] == ![]);    // true  — ![] is false, [] becomes "" becomes 0

console.log(NaN === NaN);       // false
console.log([1, 2] === [1, 2]); // false — different references
```

> [!WARNING]
> **Trap:** `"" == 0` is `true` but `"" == "0"` is `false`. Coercion only kicks in when the **types differ**;
> two strings are compared character by character.

### Q20. What are operators?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Operators wo symbols hain jo values (operands) par kaam karke ek nayi value return karte hain.
Categories yaad rakho: arithmetic (`+ - * / % **`), assignment (`= += -=`), comparison (`> < === !==`),
logical (`&& || !`), aur modern ones (`?.`, `??`, ternary `? :`).
Important: `&&` aur `||` boolean nahi, **operand return karte hain** — `0 || "fb"` deta hai `"fb"`.

**Interview Answer:**

> Operators are symbols that perform an operation on one or more operands and produce a value. The main
> categories are arithmetic, assignment, comparison, logical, bitwise, and special operators like the
> ternary, optional chaining, and nullish coalescing. Note that `&&` and `||` short-circuit and return one
> of the operands rather than a boolean.

| Category | Examples |
| --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**`, `++`, `--` |
| Assignment | `=`, `+=`, `??=`, `&&=` |
| Comparison | `>`, `<`, `==`, `===`, `!==` |
| Logical | `&&`, `\|\|`, `!` |
| Special | `? :`, `?.`, `??`, `typeof`, `in`, `instanceof` |

**Code:**

```js
let n = 5;
console.log(7 / 2, 7 % 2, 2 ** 10); // 3.5 1 1024
console.log(n++, n); // 5 6 — postfix returns the old value first

// Short-circuit: returns an operand, not a boolean
console.log(0 || "fallback"); // "fallback"
console.log(0 ?? "fallback"); // 0 — ?? only falls back on null/undefined
console.log("a" && "b");      // "b"

const user = { profile: null };
console.log(user.profile?.city, user.missing?.x); // undefined undefined
console.log(2 + 3 * 4, (2 + 3) * 4);              // 14 20 — precedence matters
```

> [!NOTE]
> `1 < 2 < 3` is `true` but `3 > 2 > 1` is `false`. Comparison is left-associative: `3 > 2` gives `true`,
> then `true > 1` coerces `true` to `1`, and `1 > 1` is false. Never chain comparison operators.

### Q21. What are template literals?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Purane time me string jodne ke liye `"Hi " + name + ", total " + (price * 2)` likhna padta tha — plus signs ka jungle ban jaata tha.
Template literal backtick `` ` `` use karta hai aur `${}` ke andar koi bhi expression daal sakte ho.
Socho ise ek fill-in-the-blanks form ki tarah — text pehle se likha hai, blanks runtime pe bhar jaate hain.
Bonus: multiline string ke liye `\n` ki zaroorat hi nahi, Enter dabao aur line break aa gaya.
ES6 (2015) me isi liye add hua tha ki string building readable ho jaye.

**Interview Answer:**

> Template literals are strings written with backticks that support `${expression}` interpolation and real multiline text without escape characters. Any JavaScript expression can go inside `${}` and its result is converted to a string. They also power tagged templates, where a function receives the static string parts and the interpolated values separately.

**Code:**

```js
const name = "Saurabh";
const price = 100;

console.log(`Hi ${name}, total is ${price * 2}`); // Hi Saurabh, total is 200

// real multiline, no \n needed
console.log(`line1
line2`);
// line1
// line2

// any expression works inside ${}
console.log(`Status: ${price > 50 ? "big" : "small"}`); // Status: big

// tagged template: fn gets string parts and values separately
const tag = (strings, ...values) => strings.raw[0] + "|" + values.join(",");
console.log(tag`Hello ${1} and ${2}`); // Hello |1,2
```

> [!TIP]
> **Say this:** Interpolation only works with backticks. `'Hi ${name}'` in single or double quotes stays a literal `Hi ${name}` string — a very common typo in code reviews.

### Q22. Common string methods?

**Tags:** `Practical`

**Samjho (Hinglish):**

String methods mostly do kaam karte hain — clean karna ya extract karna.
Sabse important baat: JavaScript me string **immutable** hai, matlab koi bhi method original string ko badalta nahi, naya string return karta hai.
Isliye `s.trim()` likh dena bekaar hai — `s = s.trim()` karna padega.
Form input handle karte waqt `trim` + `toLowerCase` combo roz kaam aata hai.

**Interview Answer:**

> Strings in JavaScript are immutable, so every string method returns a new string instead of modifying the original. The most used ones are `trim`, `toLowerCase`/`toUpperCase`, `includes`, `slice`, `replace`/`replaceAll`, `split` and `padStart`. `replace` with a string pattern only replaces the first match, so `replaceAll` or a global regex is needed for all occurrences.

| Method | Kaam | Returns |
| --- | --- | --- |
| `trim()` | Dono taraf ki whitespace hatao | new string |
| `slice(a, b)` | Portion nikaalo, negative index allowed | new string |
| `split(sep)` | String ko array me todo | array |
| `replaceAll(a, b)` | Saare matches badlo (ES2021) | new string |

**Code:**

```js
console.log("  JS  ".trim());             // JS
console.log("Hello".includes("ell"));     // true
console.log("Hello".slice(1, 3));         // el
console.log("Hello".slice(-2));           // lo
console.log("a-b-a".replace("a", "X"));   // X-b-a   <- only the FIRST match
console.log("a-b-a".replaceAll("a", "X"));// X-b-X
console.log("a,b,c".split(","));          // [ 'a', 'b', 'c' ]
console.log("5".padStart(3, "0"));        // 005
console.log("abc".indexOf("z"));          // -1  (not found)

const s = "hi";
s.toUpperCase();
console.log(s); // hi  <- original unchanged, strings are immutable
```

> [!WARNING]
> **Trap:** "Ye string ko uppercase kar do" bolke interviewer `s.toUpperCase();` likhwata hai and then asks why `s` didn't change. Answer: strings are immutable, you must reassign the returned value.

### Q23. Common number methods?

**Tags:** `Practical` · `Tricky`

**Samjho (Hinglish):**

Number helpers price formatting aur user input parsing me sabse zyada use hote hain.
Yaad rakhne wali baat: `toFixed` number nahi, **string** return karta hai — isliye uske baad `+` karoge to concatenation ho jayega.
`parseInt` thoda relaxed hai, jitna padh sakta hai padh leta hai ("12px" se 12 nikaal dega), jabki `Number()` strict hai — thoda sa bhi kachra mila to `NaN`.
Aur `Number.isNaN` vs global `isNaN` ka difference: global wala pehle coerce karta hai, isliye jhoothe positives deta hai.

**Interview Answer:**

> `toFixed` rounds to a fixed number of decimals but returns a string, not a number. `parseInt` and `parseFloat` parse leading numeric characters and ignore the rest, while `Number()` is strict and returns `NaN` if the whole string isn't numeric. `Number.isNaN` checks without coercion and should be preferred over the legacy global `isNaN`.

**Code:**

```js
console.log((12.345).toFixed(2));         // 12.35
console.log(typeof (12.345).toFixed(2));  // string   <- NOT a number
console.log((1.005).toFixed(2));          // 1.00     <- float precision, not 1.01

console.log(parseInt("12px"));            // 12
console.log(parseFloat("3.5rem"));        // 3.5
console.log(Number("12px"));              // NaN      <- stricter than parseInt
console.log(Number("  12  "));            // 12       <- whitespace is trimmed

console.log(Number.isNaN("abc"));         // false    <- no coercion, correct
console.log(isNaN("abc"));                // true     <- coerces first, misleading

console.log(0.1 + 0.2);                   // 0.30000000000000004
console.log((0.1 + 0.2).toFixed(2));      // 0.30
console.log((255).toString(2));           // 11111111 (binary)
```

> [!IMPORTANT]
> **Follow-up:** "Why is `0.1 + 0.2 !== 0.3`?" Because JavaScript numbers are IEEE-754 doubles — 0.1 and 0.2 have no exact binary representation. For money, store integer paise/cents instead of floats.

### Q24. What is BigInt?

**Tags:** `Advanced`

**Samjho (Hinglish):**

Normal `Number` sirf `9007199254740991` (2^53 - 1) tak hi integers ko exactly rakh sakta hai — uske baad silently galat jawab deta hai, error bhi nahi deta.
BigInt (ES2020) isi problem ke liye aaya: arbitrary size ke integers, bina precision loss ke.
Bana'ne ke liye number ke aage `n` lagao — `10n` — ya `BigInt(10)` call karo.
Bank balance, database IDs (Twitter/Discord snowflake IDs), cryptography — yahan BigInt zaroori hota hai.

**Interview Answer:**

> BigInt is a primitive type that represents integers of arbitrary size, beyond the `Number.MAX_SAFE_INTEGER` limit of 2^53 - 1. It's created with an `n` suffix or the `BigInt()` function, and `typeof` returns `"bigint"`. BigInt cannot be mixed with Number in arithmetic — that throws a TypeError — and it only does integer division, discarding any remainder.

| | `Number` | `BigInt` |
| --- | --- | --- |
| Safe range | up to 2^53 - 1 | unlimited |
| Decimals | yes | no, integers only |
| `Math` methods | work | throw TypeError |
| `JSON.stringify` | works | throws TypeError |

**Code:**

```js
console.log(Number.MAX_SAFE_INTEGER);  // 9007199254740991
console.log(9007199254740991 + 2);     // 9007199254740992  <- WRONG, precision lost
console.log(9007199254740991n + 2n);   // 9007199254740993n <- exact

console.log(typeof 10n);               // bigint
console.log(10n == 10);                // true   (loose, value compared after coercion)
console.log(10n === 10);               // false  (types differ)
console.log(5n / 2n);                  // 2n     <- integer division, remainder dropped

try { 1n + 1; }               catch (e) { console.log(e.name); } // TypeError
try { Math.sqrt(4n); }        catch (e) { console.log(e.name); } // TypeError
try { JSON.stringify({a:1n});} catch (e) { console.log(e.name); } // TypeError
```

> [!WARNING]
> **Trap:** `1n + 1` throws `TypeError: Cannot mix BigInt and other types`. You must convert explicitly — `1n + BigInt(1)` or `Number(1n) + 1`. Also remember `JSON.stringify` cannot serialize BigInt.

### Q25. What is Symbol?

**Tags:** `Advanced`

**Samjho (Hinglish):**

Symbol ek primitive hai jo hamesha **unique** hota hai — do symbols kabhi equal nahi hote, chahe description same ho.
Isko ek duplicate-proof ID card samjho: naam same ho sakta hai, card number kabhi nahi.
Main use case: object me aisi key daalna jo kisi doosre library ki key se clash na kare, aur jo `Object.keys` / `JSON.stringify` me dikhe bhi na.
Doosra bada use: well-known symbols jaise `Symbol.iterator`, jinse aap apne object ko `for...of` me chalne layak bana sakte ho.

**Interview Answer:**

> Symbol is a primitive type whose every instance is guaranteed unique, even if two symbols share the same description. It's mainly used as a non-colliding object key that stays hidden from `Object.keys`, `for...in` and `JSON.stringify`. Well-known symbols such as `Symbol.iterator` let objects hook into built-in language protocols.

**Code:**

```js
const id1 = Symbol("id");
const id2 = Symbol("id");
console.log(id1 === id2);     // false  <- always unique
console.log(typeof id1);      // symbol
console.log(id1.description); // id     <- just a debug label

const user = { name: "Saurabh", [id1]: 101 };
console.log(user[id1]);            // 101
console.log(Object.keys(user));    // [ 'name' ]           <- symbol key hidden
console.log(JSON.stringify(user)); // {"name":"Saurabh"}   <- skipped here too
console.log(Object.getOwnPropertySymbols(user).length); // 1  <- reachable if you ask

console.log(Symbol.for("app") === Symbol.for("app")); // true (global registry)

// console.log("x" + id1); // TypeError: Cannot convert a Symbol value to a string
console.log(String(id1));  // Symbol(id)  <- explicit conversion is allowed
```

> [!NOTE]
> **Remember:** Symbol keys are *hidden, not private*. `Object.getOwnPropertySymbols()` and `Reflect.ownKeys()` still expose them. For real privacy use `#privateField` class syntax.

### Q26. What is an array?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Array ek ordered list hai jahan har item ka ek index hota hai, 0 se shuru.
Andar se ye ek special object hai — indexes actually string keys hain, aur `length` ek auto-maintained property hai.
Isliye `typeof []` "object" deta hai, "array" nahi. Sahi check `Array.isArray()` hai.
Train ke coaches socho: order fixed hai, har coach ka number hai, aur aap coach number se seedha pahunch sakte ho.

**Interview Answer:**

> An array is an ordered, index-based collection that is technically a specialised object, which is why `typeof` returns `"object"`. `Array.isArray()` is the correct way to detect one. Its `length` property is writable, so assigning a smaller length truncates the array.

**Code:**

```js
const skills = ["HTML", "CSS", "JS"];
console.log(skills[0], skills.length); // HTML 3
console.log(typeof skills);            // object   <- not "array"
console.log(Array.isArray(skills));    // true     <- correct check
console.log(Object.keys(skills));      // [ '0', '1', '2' ]  <- indexes are string keys

skills.length = 2;
console.log(skills);                   // [ 'HTML', 'CSS' ]  <- length is writable

const nums = [1, 2, 3];
delete nums[1];
console.log(nums, nums.length);        // [ 1, <1 empty item>, 3 ] 3
// delete leaves a HOLE and does not shrink length -> use splice(1, 1) instead

console.log([10, 1, 2].sort());        // [ 1, 10, 2 ]  <- default sort compares strings
```

> [!TIP]
> **Say this:** "Arrays are objects with integer-like keys and a managed `length`." Then add that `sort()` without a comparator converts elements to strings — `[10,1,2].sort()` gives `[1,10,2]`, so numeric sorting needs `sort((a,b) => a - b)`.

### Q27. What is an object?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Object key-value pairs ka collection hai — array me position se access karte ho, object me naam se.
Ise ek labelled drawer samjho: `user.name`, `user.email` — har cheez apne label ke peeche.
Important internal rule: keys sirf **string** ya **symbol** ho sakti hain. Number ya object key doge to JS chupke se string bana dega.
Yahi wajah hai ki `obj[1]` and `obj["1"]` ek hi property hain.

**Interview Answer:**

> An object is an unordered collection of key-value pairs where keys are always strings or symbols and values can be any type. Non-string keys are implicitly converted to strings, so `obj[1]` and `obj["1"]` refer to the same property. `Object.keys`, `Object.values` and `Object.entries` are the standard ways to iterate over an object's own enumerable properties.

**Code:**

```js
const user = { name: "Saurabh", 1: "one" };

console.log(Object.keys(user));  // [ '1', 'name' ]  <- integer-like keys sort first
console.log(user[1], user["1"]); // one one          <- same property

console.log(Object.entries({ a: 1, b: 2 })); // [ [ 'a', 1 ], [ 'b', 2 ] ]

const objKey = {};
const store = {};
store[objKey] = "v";
console.log(Object.keys(store)); // [ '[object Object]' ] <- object key stringified

console.log(typeof null); // object  <- historic language bug, null is NOT an object
```

> [!IMPORTANT]
> **Follow-up:** "How do I use an object as a key?" You can't with plain objects — every object stringifies to `"[object Object]"` and collides. Use a `Map`, which accepts any value (including objects) as a real key.

### Q28. Dot notation vs bracket notation?

**Tags:** `Practical`

**Samjho (Hinglish):**

Dot notation tab use karo jab key aapko likhte waqt pata ho aur wo ek valid identifier ho: `user.name`.
Bracket notation tab chahiye jab key ek **variable** me ho, ya key me space/dash/number ho: `user[key]`, `user["user age"]`.
Sabse common beginner bug: `const key = "name"` hone ke baad bhi `user.key` likh dena — wo literally `"key"` naam ki property dhoondhta hai, `undefined` deta hai.
Yaad rakhne ka trick: dot ke baad jo likha hai wo **literal text** hai, bracket ke andar jo hai wo **evaluate** hota hai.

**Interview Answer:**

> Dot notation takes a literal, hard-coded property name that must be a valid identifier. Bracket notation evaluates the expression inside the brackets, so it's required for dynamic keys stored in variables and for keys containing spaces, dashes or leading digits. Both read the same underlying property.

**Diagram:**

```mermaid
flowchart TD
  A["Need to read a property"] --> B{"Is the key fixed and a valid identifier?"}
  B -->|"Yes, like name"| C["Dot notation, user dot name"]
  B -->|"No, key sits in a variable"| D["Bracket notation with a computed key"]
  B -->|"Key has space, dash or digit"| D
```

Left branch = compile-time known key, right branch = runtime key.

**Code:**

```js
const user = { name: "Saurabh", "user age": 30 };
const key = "name";

console.log(user.name);       // Saurabh
console.log(user[key]);       // Saurabh  <- variable evaluated
console.log(user.key);        // undefined <- looks for a literal "key" property
console.log(user["user age"]);// 30        <- dot cannot express this key

const cfg = {};
cfg["dark-mode"] = true;      // dash is invalid in dot notation
console.log(cfg);             // { 'dark-mode': true }

console.log(user?.city?.pin); // undefined <- optional chaining, no crash
```

> [!TIP]
> **Say this:** "Dot is for known keys, bracket is for computed keys." The one-line rule that instantly explains why `user.key` fails while `user[key]` works.

### Q29. What is a function?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Function ek reusable block hai — input leta hai, kaam karta hai, output return karta hai.
Kitchen ka mixer socho: ingredients daalo (arguments), button dabao (call), juice nikle (return value).
JavaScript me functions **first-class citizens** hain — matlab inhe variable me store kar sakte ho, dusre function ko pass kar sakte ho, aur return bhi kar sakte ho.
Yahi property callbacks, `map`/`filter` aur closures ki foundation hai.

**Interview Answer:**

> A function is a reusable block of code that optionally takes parameters and returns a value. In JavaScript functions are first-class values, so they can be assigned to variables, passed as arguments and returned from other functions. Every function is also an object, which is why it has properties like `name` and `length`.

**Diagram:**

```mermaid
flowchart LR
  A["Call with arguments"] --> B["Parameters bound"]
  B --> C["Function body executes"]
  C --> D["return sends a value out"]
  D --> E["Caller receives the result"]
```

**Code:**

```js
function add(a, b) {
  return a + b;
}

console.log(add(2, 3));   // 5
console.log(typeof add);  // function
console.log(add.name);    // add  <- functions are objects with properties
console.log(add.length);  // 2    <- declared parameter count
console.log(add(2));      // NaN  <- missing arg becomes undefined, 2 + undefined

// first-class: a function taking and using another function
const twice = (fn, value) => fn(fn(value));
console.log(twice(n => n + 1, 5)); // 7
```

> [!NOTE]
> **Remember:** "Functions are first-class values in JavaScript" is the sentence that unlocks callbacks, higher-order functions and closures — interviewers often use this answer as the launchpad for those follow-ups.

### Q30. Function declaration vs expression?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Declaration wo hai jo `function name() {}` se shuru hoti hai — ye poori ki poori hoist hoti hai, body ke saath.
Expression wo hai jo kisi variable ko assign hoti hai — `const fn = function () {}` — aur phir wo variable ke rules follow karti hai.
Matlab declaration ko aap likhne se pehle bhi call kar sakte ho, expression ko nahi.
Error type bhi alag aata hai: `const/let` expression → **ReferenceError** (TDZ), `var` expression → **TypeError** (kyunki `var` undefined hota hai).

**Interview Answer:**

> A function declaration is hoisted with its full body, so it can be called before the line where it appears. A function expression is assigned to a variable and follows that variable's hoisting rules — with `const` or `let` it sits in the temporal dead zone and throws a ReferenceError, and with `var` the variable is `undefined`, so calling it throws a TypeError.

**Diagram:**

```mermaid
flowchart TD
  A["Creation phase of the scope"] --> B["function declaration stored with body"]
  A --> C["const or let expression name in TDZ"]
  A --> D["var expression name set to undefined"]
  B --> E["Callable before its line"]
  C --> F["ReferenceError before its line"]
  D --> G["TypeError, it is not a function yet"]
```

**Code:**

```js
console.log(hoisted()); // declaration works  <- callable before definition
function hoisted() { return "declaration works"; }

try { notYet(); } catch (e) { console.log(e.name, e.message); }
// ReferenceError Cannot access 'notYet' before initialization
const notYet = function () { return "x"; };

console.log(typeof varExpr);              // undefined <- var IS hoisted
try { varExpr(); } catch (e) { console.log(e.name, e.message); }
// TypeError varExpr is not a function
var varExpr = function () { return 1; };
```

> [!WARNING]
> **Trap:** The interviewer shows both broken calls and asks "same error?" — no. `const`/`let` gives **ReferenceError** (TDZ), `var` gives **TypeError** (the name exists but holds `undefined`).

### Q31. What are arrow functions?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Arrow function ES6 ka short syntax hai, par asli baat syntax nahi — asli baat `this` hai.
Arrow ka apna `this` hota hi nahi; wo apne surrounding (lexical) scope se `this` uthata hai.
Pehle log `const self = this` likhte the callbacks ke andar — arrow ne wo hack khatam kar diya.
Isliye callbacks aur array methods me arrow perfect hai, par object method ya constructor ke liye galat choice hai.

**Interview Answer:**

> Arrow functions provide shorter syntax with an implicit return for single-expression bodies. More importantly, they have no `this` binding of their own — they inherit `this` lexically from the enclosing scope. They also have no `arguments` object and no `prototype`, so they cannot be used with `new` or as constructors.

| | Normal function | Arrow function |
| --- | --- | --- |
| `this` | set by call site | inherited lexically |
| `arguments` | own object | none, uses outer one |
| `new` | works | TypeError |
| Hoisting | declaration hoists | follows variable rules |

**Code:**

```js
const add = (a, b) => a + b;         // implicit return
const square = n => n * n;           // single param, parens optional
const makeUser = () => ({ id: 1 });  // object literal needs wrapping parens
console.log(add(1, 2), square(4), makeUser()); // 3 16 { id: 1 }

const timer = {
  label: "TIMER",
  bad()  { return [1].map(function () { return this?.label; })[0]; },
  good() { return [1].map(() => this.label)[0]; }
};
console.log(timer.bad());  // undefined  <- normal fn gets its own this
console.log(timer.good()); // TIMER      <- arrow keeps this from the method

const arrow = () => {};
console.log(typeof arrow.prototype); // undefined
// new arrow(); // TypeError: arrow is not a constructor
```

> [!IMPORTANT]
> **Follow-up:** "Can I use an arrow as an object method?" Technically yes, but `this` will point at the outer scope (module/global), not the object — so `obj.method()` won't see `obj`. Use shorthand methods for objects, arrows for callbacks.

### Q32. Parameters vs arguments?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Parameter = function likhte waqt ke placeholder naam. Argument = call karte waqt bheji hui actual value.
Recipe wali soch: "2 cup flour" recipe me parameter hai, kitchen me jo asli aata daala wo argument hai.
JavaScript strict nahi hai — kam arguments doge to baaki parameters `undefined` ban jayenge, zyada doge to extra chup-chaap ignore ho jayenge (par `arguments` me dikh jayenge).
`fn.length` sirf first default/rest se pehle wale parameters ginta hai — ye ek favourite follow-up hai.

**Interview Answer:**

> Parameters are the named placeholders in a function definition; arguments are the actual values supplied at call time. JavaScript does not enforce arity, so missing parameters become `undefined` and extra arguments are ignored by name but still available via the `arguments` object. Note that `fn.length` counts only the parameters before the first default or rest parameter.

**Code:**

```js
function greet(name, greeting = "Hi", ...rest) {
  return [name, greeting, rest, arguments.length];
}

console.log(greet("Aman"));
// [ 'Aman', 'Hi', [], 1 ]                <- only 1 argument actually passed

console.log(greet("Aman", "Hello", "x", "y"));
// [ 'Aman', 'Hello', [ 'x', 'y' ], 4 ]

console.log(greet.length); // 1  <- stops counting at the first default param

function outer() {
  const inner = () => arguments[0]; // arrows have no own arguments
  return inner();
}
console.log(outer("from outer")); // from outer  <- taken from outer's arguments
```

> [!NOTE]
> **Remember:** `arguments` is array-*like*, not an array — no `map` or `filter` on it. In modern code prefer rest parameters (`...args`), which give a real array and work inside arrow functions too.

### Q33. What are default parameters?

**Tags:** `Practical` · `Tricky`

**Samjho (Hinglish):**

Default parameter matlab: agar argument mila hi nahi, to ye fallback value use kar lo.
Pehle `name = name || "Guest"` likhte the, par usme bug tha — `""` ya `0` bhi falsy hone ki wajah se replace ho jaate the.
ES6 default parameter sirf ek hi condition pe trigger hota hai: value `undefined` ho.
`null`, `0`, `""` — ye sab "valid values" maane jaate hain, default trigger nahi hoga.

**Interview Answer:**

> Default parameters provide a fallback value that is used only when the argument is `undefined` — either missing or explicitly passed as `undefined`. Passing `null`, `0` or an empty string does not trigger the default. Defaults are evaluated at call time, so they can be function calls and can even reference earlier parameters.

**Diagram:**

```mermaid
flowchart LR
  A["Function called"] --> B{"Is the argument undefined?"}
  B -->|"Yes or missing"| C["Default value used"]
  B -->|"No, even null or zero"| D["Passed value used"]
```

**Code:**

```js
function greet(name = "Guest") { return `Hi ${name}`; }

console.log(greet());          // Hi Guest
console.log(greet(undefined)); // Hi Guest  <- explicit undefined still defaults
console.log(greet(null));      // Hi null   <- null is a real value, NO default
console.log(greet(""));        // Hi        <- empty string is a real value too

// evaluated at call time, not once at definition time
let calls = 0;
function withDefault(x = ++calls) { return x; }
console.log(withDefault(), withDefault(), withDefault(99), calls); // 1 2 99 2

// a later default can reference an earlier parameter
function combo(a, b = a * 2) { return a + b; }
console.log(combo(3)); // 9
```

> [!IMPORTANT]
> **Follow-up:** "Is `x = x || fallback` the same as a default parameter?" No. `||` also replaces `0`, `""` and `false`. Default params only react to `undefined`; `??` is the closest operator equivalent.

### Q34. What does `return` do?

**Tags:** `Must Know`

**Samjho (Hinglish):**

`return` do kaam ek saath karta hai: value bahar bhejta hai aur function ko wahi rok deta hai.
Uske baad likha koi bhi code kabhi run nahi hoga — dead code ban jaata hai.
Agar aap `return` likhte hi nahi, to function `undefined` return karta hai — JavaScript me har function kuch na kuch return karta hi hai.
Sabse khatarnak trap: `return` aur value ko alag line pe likh dena — JavaScript automatic semicolon insertion (ASI) kar deta hai aur aapko chup-chaap `undefined` mil jaata hai.

**Interview Answer:**

> `return` sends a value back to the caller and immediately stops execution of that function — any code after it is unreachable. A function without an explicit `return`, or with a bare `return`, evaluates to `undefined`. Because of automatic semicolon insertion, the returned expression must start on the same line as the `return` keyword.

**Code:**

```js
function noReturn() { let x = 1; }
console.log(noReturn()); // undefined  <- every function returns something

function classify(n) {
  if (n < 0) return "negative"; // early exit, guard clause pattern
  return "positive";
}
console.log(classify(-1), classify(5)); // negative positive

function stops() {
  return 1;
  console.log("never runs"); // unreachable
}
console.log(stops()); // 1

function asi() {
  return
  { ok: true };
}
console.log(asi()); // undefined  <- ASI inserted a semicolon after return
```

> [!WARNING]
> **Trap:** The ASI question is a classic. `return` followed by a newline becomes `return;` and the object literal below is dead code. Always keep the value on the same line, or open the bracket right after `return (`.

### Q35. What is scope?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Scope decide karta hai ki kaunsa variable kahan se dikhega.
Sochna aasan hai: har function/block ek kamra hai. Andar wala bahar dekh sakta hai, bahar wala andar nahi.
Jab JS ko koi variable nahi milta, wo scope chain ke through ek-ek level bahar dhoondhta hai — apna scope, phir parent, phir global.
Global tak bhi na mila to `ReferenceError`. Ye lookup direction hamesha **inward se outward** hai, kabhi ulta nahi.

**Interview Answer:**

> Scope determines where a variable is accessible in your code. JavaScript uses lexical scoping, meaning scope is decided by where code is physically written, not by where a function is called from. When a variable is referenced, the engine walks the scope chain outward through parent scopes to global, and throws a ReferenceError if it isn't found anywhere.

**Diagram:**

```mermaid
flowchart TD
  A["Inner block looks up x"] --> B["Not declared here"]
  B --> C["Check enclosing function scope"]
  C --> D["Still not found"]
  D --> E["Check global scope"]
  E --> F["Found, or ReferenceError"]
```

Lookup only travels outward — a parent can never look into a child's scope.

**Code:**

```js
const appName = "Revision";

function outer() {
  const outerVar = "outer";
  function inner() {
    const innerVar = "inner";
    return [appName, outerVar, innerVar].join(" | "); // sees all three levels
  }
  return inner();
}

console.log(outer()); // Revision | outer | inner

// a parent can never look inside a child scope
try { console.log(innerVar); } catch (e) { console.log(e.name, e.message); }
// ReferenceError innerVar is not defined
```

> [!NOTE]
> **Remember:** "JavaScript is lexically scoped" — scope is fixed by where the function is *written*, not where it is *called*. That single fact is also the foundation of how closures work.

### Q36. Global, function, and block scope?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Teen levels hain. Global — file/script ke top pe, sab jagah se dikhta hai.
Function scope — `var` aur function ke andar declare kiya sab kuch, sirf us function ke andar.
Block scope — `{ }` ke andar `let`/`const`, sirf usi block me.
Bada gotcha: `var` block ko bilkul ignore karta hai. `if` block ke andar `var` likho, wo bahar bhi zinda milega — isliye modern code me `let`/`const` prefer karte hain.

**Interview Answer:**

> Global scope is accessible everywhere, function scope is created by every function and holds its `var` declarations and parameters, and block scope is created by any `{ }` block but only applies to `let`, `const` and `class`. `var` ignores blocks entirely and leaks to the nearest function or global scope, which is the main reason modern code prefers `let` and `const`.

**Diagram:**

```mermaid
flowchart TD
  A["Global scope"] --> B["Function scope, holds var and params"]
  B --> C["Block scope, holds let const class"]
  A --> D["var inside a block escapes to B or A"]
```

**Code:**

```js
if (true) {
  var fnScoped = "var leaks";
  let blockScoped = "stays in block";
}

console.log(fnScoped); // var leaks  <- var ignored the block
try { console.log(blockScoped); } catch (e) { console.log(e.name, e.message); }
// ReferenceError blockScoped is not defined

for (var i = 0; i < 3; i++) {}
console.log(i); // 3  <- i survived the loop

for (let j = 0; j < 3; j++) {}
try { console.log(j); } catch (e) { console.log(e.name); } // ReferenceError
```

> [!TIP]
> **Say this:** "`var` is function-scoped, `let`/`const` are block-scoped." Then give the loop example — `var i` leaking after the loop is exactly why the classic `setTimeout` in a loop bug happens.

### Q37. What is hoisting?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Hoisting ka matlab ye nahi ki code physically upar chala jaata hai. Asli baat ye hai ki JS scope me enter karte hi ek **creation phase** chalata hai, jisme saare declarations register ho jaate hain — uske baad line-by-line execution shuru hoti hai.
Isliye function declaration pehle se hi ready hoti hai (body ke saath), aur `var` pehle se exist karta hai par value `undefined` hoti hai.
`let` and `const` bhi hoist hote hain — ye surprise wali baat hai — par unhe initialize nahi kiya jaata, isliye TDZ me rehte hain.
Ek shop ke shelves lagane jaisa: naam plates pehle lag jaati hain, saaman baad me aata hai.

**Interview Answer:**

> Hoisting is the behaviour where declarations are registered during the creation phase of a scope, before any code executes. Function declarations are hoisted with their full body, so they're callable early; `var` is hoisted and initialised to `undefined`; and `let`, `const` and `class` are hoisted but left uninitialised in the temporal dead zone. Only declarations are hoisted — assignments always stay in place.

**Diagram:**

```mermaid
flowchart LR
  A["Scope entered"] --> B["Creation phase"]
  B --> C["var set to undefined"]
  B --> D["function declaration stored fully"]
  B --> E["let and const uninitialised in TDZ"]
  C --> F["Execution phase runs line by line"]
  D --> F
  E --> F
```

**Code:**

```js
console.log(sayHi()); // works before declaration
function sayHi() { return "works before declaration"; }

console.log(count); // undefined  <- declared, not yet assigned
var count = 10;
console.log(count); // 10

try { console.log(total); } catch (e) { console.log(e.name, e.message); }
// ReferenceError Cannot access 'total' before initialization
let total = 5;
```

> [!WARNING]
> **Trap:** "Are `let` and `const` hoisted?" Saying "no" is wrong. They *are* hoisted, but they stay uninitialised in the TDZ until their declaration line runs — that's why the error says "cannot access before initialization", not "is not defined".

### Q38. What is Temporal Dead Zone?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

TDZ wo window hai jo block start hone se lekar `let`/`const` ki declaration line chalne tak rehti hai.
Us window me variable exist to karta hai, par usko chhoona mana hai — access karoge to `ReferenceError`.
Ye deliberately design kiya gaya tha: `var` chup-chaap `undefined` deke bug chhupa deta tha, TDZ turant chilla ke bata deta hai.
Killer detail: TDZ me `typeof` bhi throw karta hai — jabki undeclared variable pe `typeof` safely `"undefined"` deta hai.

**Interview Answer:**

> The temporal dead zone is the period from entering a scope until a `let` or `const` declaration is actually evaluated. The binding exists but is uninitialised, so any read or write throws a ReferenceError. Unlike undeclared variables, even `typeof` throws inside the TDZ, which makes accidental early access loud instead of silent.

**Diagram:**

```mermaid
flowchart LR
  A["Block starts"] --> B["Binding created but uninitialised"]
  B --> C["Access here throws ReferenceError"]
  B --> D["Declaration line runs"]
  D --> E["Initialised and usable"]
```

**Code:**

```js
{
  try { console.log(score); } catch (e) { console.log(e.name, e.message); }
  // ReferenceError Cannot access 'score' before initialization

  try { console.log(typeof score); } catch (e) { console.log("typeof throws:", e.name); }
  // typeof throws: ReferenceError

  let score = 50;
  console.log(score); // 50  <- TDZ ends here
}

console.log(typeof neverDeclared); // undefined  <- no TDZ, safe

const t = "outer";
{
  try { console.log(t); } catch (e) { console.log(e.name); } // ReferenceError
  const t = "inner"; // this shadowing declaration created a TDZ above
}
```

> [!IMPORTANT]
> **Follow-up:** The shadowing case is the real interview question — the outer `t` is *not* used inside the block, because the inner `const t` shadows it for the entire block, TDZ included.

### Q39. What is control flow?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Control flow decide karta hai ki kaunsi line kab chalegi.
Default me JS upar se neeche chalta hai, par `if`, `switch`, loops, `try...catch` aur `return` us raaste ko modh dete hain.
Traffic signal ki tarah socho — condition batati hai kaunsa raasta khulega.
Modern code me nested `if` ki jagah "guard clause" style prefer karo: galat case pe jaldi `return` karo, main logic flat rakho.

**Interview Answer:**

> Control flow is the order in which statements are executed. By default it's top to bottom, and constructs like `if/else`, `switch`, loops, `try...catch`, `return` and `break` change that order based on conditions. The ternary operator and short-circuit operators like `||` and `??` provide the same branching inline as expressions.

**Diagram:**

```mermaid
flowchart TD
  A["Statement reached"] --> B{"Condition true?"}
  B -->|"Yes"| C["Run if block"]
  B -->|"No"| D["Run else block"]
  C --> E["Continue after the branch"]
  D --> E
```

**Code:**

```js
function grade(score) {
  if (score >= 90) return "A";
  else if (score >= 60) return "B";
  return "F";
}
console.log(grade(95), grade(70), grade(20)); // A B F

switch ("admin") {
  case "admin": console.log("full access"); break; // full access
  case "user":  console.log("limited"); break;
  default:      console.log("guest");
}

console.log(0 ? "yes" : "no");  // no  <- ternary is inline branching
console.log("" || "fallback");  // fallback  <- || reacts to any falsy value
console.log("" ?? "fallback");  // (empty string) <- ?? only reacts to null/undefined
```

> [!TIP]
> **Say this:** Mention guard clauses — "I return early for invalid cases so the happy path stays flat." Interviewers read that as readable, production-grade code style.

### Q40. What are loops?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Loop ek hi code ko baar-baar chalane ka tarika hai, jab tak condition poori na ho.
Classic `for` tab jab index chahiye; `for...of` tab jab sirf values chahiye (arrays, strings, Map, Set); `for...in` **keys** deta hai aur wo mainly objects ke liye hai.
`while` tab use karo jab pata na ho kitni baar chalega, aur `do...while` tab jab body kam se kam ek baar chalni hi chahiye.
Classic beginner mistake: array pe `for...in` chalana — wo indexes deta hai as **strings**, aur inherited enumerable properties bhi utha leta hai.

**Interview Answer:**

> Loops repeat a block of code until a condition becomes false. `for` gives index control, `for...of` iterates values of any iterable, and `for...in` iterates enumerable string keys, which makes it suited to objects rather than arrays. `while` checks the condition before each run while `do...while` always executes the body at least once.

**Diagram:**

```mermaid
flowchart LR
  A["Initialise i equals 0"] --> B{"Condition true?"}
  B -->|"Yes"| C["Run loop body"]
  C --> D["Update, i plus plus"]
  D --> B
  B -->|"No"| E["Exit loop"]
```

**Code:**

```js
const arr = ["a", "b", "c"];

for (let i = 0; i < arr.length; i++) {}  // index control
for (const v of arr) {}                  // for...of gives VALUES

for (const k in arr) console.log(k, typeof k);
// 0 string
// 1 string
// 2 string   <- for...in gives KEYS, and they are strings

let n = 0;
while (n < 3) n++;
console.log(n); // 3

let m = 5;
do { m++; } while (m < 3);
console.log(m); // 6  <- body ran once even though the condition was false

for (const [k, v] of Object.entries({ a: 1, b: 2 })) console.log(k, v);
// a 1
// b 2
```

> [!NOTE]
> **Remember:** `for...of` works on iterables (array, string, Map, Set) but **not** on plain objects — those need `Object.keys/values/entries`. Also, `break` and `continue` work in loops but not inside `forEach`.

### Q41. Difference between `break` and `continue`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`break` matlab "poora loop band karo" — jaise line me khade the, jo cheez chahiye thi mil gayi, ab rukne ka matlab nahi.
`continue` matlab "sirf ye iteration chhodo, agle pe jao" — attendance me ek absent naam skip kiya, par list padhna jaari hai.
Ye isliye bane taki har baar deep `if/else` nesting na likhni pade: item mil gaya to `break`, invalid row aaya to `continue`.

**Interview Answer:**

> `break` terminates the entire loop immediately and control moves to the statement after it. `continue` only skips the remaining statements of the current iteration and jumps to the next one. Both accept a label to control an outer loop from inside a nested one.

**Diagram:**

```mermaid
flowchart TD
  A["iteration starts"] --> B{"break hit"}
  B -- "yes" --> C["exit whole loop"]
  B -- "no" --> D{"continue hit"}
  D -- "yes" --> E["skip rest of body"]
  D -- "no" --> F["run rest of body"]
  E --> A
  F --> A
```

**Code:**

```js
for (const n of [1, 2, 3, 4, 5]) {
  if (n === 3) continue; // skip only this pass
  if (n === 5) break;    // leave the loop entirely
  console.log(n);        // 1, then 2, then 4
}

outer: for (let i = 0; i < 3; i++) {   // labels target an outer loop
  for (let j = 0; j < 3; j++) {
    if (j === 1) continue outer;
    if (i === 2) break outer;
    console.log(`i${i}j${j}`);         // "i0j0", then "i1j0"
  }
}
```

> [!WARNING]
> **Trap:** Neither works inside `forEach`. There `return` behaves like `continue` and breaking early is impossible — switch to `for...of`, or use `some` / `every`.

### Q42. What is `switch`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`switch` ek value ko multiple possible values se compare karta hai aur lambe `if / else if` ladder ko flat, readable bana deta hai.
Vending machine socho — code dabaya, machine dekhti hai "A1? B2? C3?" aur matching slot chala deti hai.
Do baatein yaad rakho: comparison strict (`===`) hota hai, aur `break` na likho to control neeche wale case me gir jaata hai (fall-through).

**Interview Answer:**

> `switch` compares one expression against multiple `case` values using strict equality and runs the matching block. Without a `break` or `return`, execution falls through into the following cases, which is sometimes used deliberately to group them. The `default` clause runs when nothing matches.

**Diagram:**

```mermaid
flowchart TD
  A["switch value"] --> B{"matches case 1"}
  B -- "yes" --> C["run block then break"]
  B -- "no" --> D{"matches case 2"}
  D -- "yes" --> E["run block then break"]
  D -- "no" --> F["default block"]
```

**Code:**

```js
function access(role) {
  switch (role) {
    case "admin":
    case "owner":  return "full";  // intentional fall-through, shared block
    case "editor": return "write";
    default:       return "read";
  }
}
console.log(access("owner")); // "full"
console.log(access("guest")); // "read"

switch ("1") {
  case 1:   console.log("number"); break;
  case "1": console.log("string"); break; // this runs: switch uses ===
}
```

> [!IMPORTANT]
> All cases share one block scope, so declaring `let x` in two cases throws `SyntaxError: Identifier 'x' has already been declared`. Wrap each case body in `{ }` to fix it.

### Q43. What is `try...catch`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`try...catch` runtime error pakad leta hai taki poora script crash na ho — helmet samjho, girna phir bhi ho sakta hai par damage controlled rehta hai.
`try` me risky code, `catch` me plan-B, aur `finally` me cleanup jo har haal me chalta hai (error aaye ya na aaye).
Sabse common real use: server ke gande response par `JSON.parse`, ya `fetch` ka network failure.

**Interview Answer:**

> `try...catch` runs code that might throw and handles the error gracefully instead of crashing execution. The `catch` block receives the thrown error object, and an optional `finally` block always runs for cleanup. It only catches synchronous errors in that block, so async callbacks need their own handling.

**Diagram:**

```mermaid
flowchart TD
  A["try block starts"] --> B{"error thrown"}
  B -- "no" --> C["rest of try runs"]
  B -- "yes" --> D["catch block runs"]
  C --> E["finally always runs"]
  D --> E
  E --> F["code after continues"]
```

**Code:**

```js
function parseConfig(text) {
  try {
    return JSON.parse(text);
  } catch (err) {
    console.log(err.name);  // "SyntaxError"
    return {};              // safe fallback
  } finally {
    console.log("cleanup always runs");
  }
}

console.log(parseConfig("{bad}"));
// "SyntaxError"
// "cleanup always runs"
// {}
```

> [!WARNING]
> **Trap:** `try { setTimeout(() => { throw Error("x"); }, 0); } catch {}` catches nothing — the callback runs later on an empty stack. Also a `return` inside `finally` silently overrides the one from `try` or `catch`.

### Q44. What is strict mode?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Strict mode JavaScript ka "sakht teacher" mode hai — purani sloppy galtiyan jo chupchap ignore ho jaati thi, ab loudly error throw karti hain.
Enable karne ke liye file ya function ke sabse upar `"use strict";` likho. ES modules aur `class` bodies me ye by default on hai, isliye modern React/Vite code me likhna hi nahi padta.
Fayda: typo se banne wala accidental global ab `ReferenceError` deta hai, silent bug nahi banta.

**Interview Answer:**

> Strict mode is an opt-in restricted variant of JavaScript enabled by the `"use strict"` directive. It turns silent failures into thrown errors, forbids assigning to undeclared variables, makes `this` `undefined` in plain function calls, and disallows duplicate parameter names. ES modules and class bodies are always strict automatically.

| Behaviour | Sloppy mode | Strict mode |
| --- | --- | --- |
| `x = 5` (undeclared) | creates a global | `ReferenceError` |
| `this` in a plain call | `globalThis` | `undefined` |
| Write to a frozen prop | silently ignored | `TypeError` |

**Code:**

```js
"use strict"; // must be the first statement of the file or function

try { undeclared = 5; } catch (e) { console.log(e.name); } // "ReferenceError"

function who() { return this; }
console.log(who()); // undefined  (sloppy mode would give globalThis)

const frozen = Object.freeze({ a: 1 });
try { frozen.a = 2; } catch (e) { console.log(e.name); }   // "TypeError"
```

> [!NOTE]
> Do not confuse this with React's `<StrictMode>`. One is a language directive; the other is a dev-only React wrapper that double-invokes renders to surface side effects.

### Q45. Common console methods?

**Tags:** `Practical`

**Samjho (Hinglish):**

Sabko sirf `console.log` yaad rehta hai, par console ek pura debugging toolbox hai.
Array of objects ko `console.table` se dekho — DevTools me proper spreadsheet banta hai, padhna 10x fast.
Slow code kahan hai? `console.time` / `timeEnd`. Loop kitni baar chala? `console.count`. Related logs fold karne ke liye `console.group`.

**Interview Answer:**

> The console API provides `log`, `warn`, and `error` for severity-tagged output, `table` for tabular data, `time` and `timeEnd` for quick timing, `group` for nesting, `count` for occurrence tracking, and `assert` for conditional logging. `warn` and `error` write to stderr in Node and attach a stack trace in browser DevTools.

| Method | Use it for |
| --- | --- |
| `log` / `info` | general output |
| `warn` / `error` | severity, stderr in Node |
| `table` | arrays of objects |
| `time` / `timeEnd` | measuring duration |
| `count` / `group` / `assert` | counting, nesting, conditions |

**Code:**

```js
console.table([{ name: "A", age: 1 }, { name: "B", age: 2 }]); // grid output

console.time("load");
console.timeEnd("load");               // "load: 0.01ms"

console.count("hit");                  // "hit: 1"
console.count("hit");                  // "hit: 2"
console.assert(1 === 2, "math broke"); // "Assertion failed: math broke"
```

> [!TIP]
> In browser DevTools `console.log(obj)` stores a live reference, so expanding it later shows the object's *current* state, not the state at log time. Log `structuredClone(obj)` when you need a frozen snapshot.

### Q46. What is DOM?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Browser HTML text padhta hai aur usse ek object tree bana deta hai — usi tree ka naam DOM (Document Object Model) hai.
HTML file bas recipe hai; DOM wo actual dish hai jo memory me bani hai aur jise tum chhoo sakte ho. JS nodes change karta hai, browser turant repaint kar deta hai.
Important: DOM JavaScript ka hissa nahi hai, ye browser ki API hai (WHATWG standard) — isiliye plain Node.js me `document` exist nahi karta.

**Interview Answer:**

> The DOM is the browser's in-memory, tree-shaped object representation of a parsed HTML document, standardised by WHATWG. Every element, attribute, and text node becomes an object that JavaScript can read and mutate, and the browser re-renders when the tree changes. It is a host API supplied by the browser, not part of the ECMAScript language.

**Diagram:**

```mermaid
flowchart TD
  A["document"] --> B["html"]
  B --> C["head"]
  B --> D["body"]
  C --> E["title"]
  D --> F["h1"]
  D --> G["ul"]
  G --> H["li text node"]
```

**Code:**

```html
<ul id="list"><li>One</li></ul>
```

```js
const list = document.getElementById("list");

console.log(list.tagName);           // "UL"  (always uppercase for HTML)
console.log(list.children.length);   // 1
console.log(document.body.nodeType); // 1  -> ELEMENT_NODE

list.querySelector("li").textContent = "Changed"; // page updates instantly
```

> [!IMPORTANT]
> Expect the follow-up "Is the DOM part of JavaScript?" — No. JavaScript is the language; the DOM is a browser API. That is exactly why `document` is undefined in plain Node.js.

### Q47. `querySelector` vs `getElementById`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`getElementById` sirf id se dhoondhta hai — ek kaam, bahut fast, bilkul simple. `querySelector` koi bhi CSS selector le sakta hai, isliye modern code me default yahi hai.
Speed ka fark real code me negligible hai; readability zyada matter karti hai.
Asli difference return type me hai: `querySelectorAll` **static** NodeList deta hai, jabki `getElementsByClassName` **live** HTMLCollection deta hai jo DOM badalne par khud update ho jaata hai.

**Interview Answer:**

> `getElementById` looks up one element by its `id` and returns the element or `null`. `querySelector` accepts any CSS selector and returns the first match, while `querySelectorAll` returns a static NodeList of all matches. The older `getElementsBy*` methods return live HTMLCollections that update automatically as the DOM changes.

| Method | Argument | Returns |
| --- | --- | --- |
| `getElementById` | id string only | Element or `null` |
| `querySelector` | any CSS selector | first Element or `null` |
| `querySelectorAll` | any CSS selector | static `NodeList` (has `forEach`) |
| `getElementsByClassName` | class name | live `HTMLCollection` |

**Code:**

```html
<div id="card" class="card"><p class="title">Hi</p></div>
```

```js
document.getElementById("card");        // <div id="card">
document.querySelector("#card");        // same element
document.querySelector(".card .title"); // <p>, first match only

const snapshot = document.querySelectorAll("p");
document.body.append(document.createElement("p"));
console.log(snapshot.length);           // 1  -> static list did NOT grow
```

> [!WARNING]
> **Trap:** `getElementById` takes the raw id, but `querySelector` needs the `#` prefix. Passing `"card"` to `querySelector` searches for a `<card>` tag and returns `null`.

### Q48. `textContent` vs `innerHTML`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`textContent` sab kuch plain text maankar set karta hai — `<b>` likhoge to screen par literally `<b>` dikhega, tag nahi banega.
`innerHTML` string ko HTML samajh kar parse karta hai aur real elements banata hai. Powerful hai, par yahi XSS ka darwaza hai.
Rule: user ka data kabhi `innerHTML` me mat daalo. Bonus, `textContent` `innerText` se tez hai kyunki wo CSS layout trigger nahi karta.

**Interview Answer:**

> `textContent` reads or writes a node's raw text and escapes everything, so markup in the string is shown literally. `innerHTML` parses the string as HTML and creates real child elements, which makes it an XSS risk with untrusted input. Prefer `textContent` for user data, and `innerText` only when you need layout-aware visible-text semantics.

**Code:**

```html
<p id="out"></p>
```

```js
const out = document.getElementById("out");
const userInput = '<img src=x onerror="alert(1)">Hi';

out.textContent = userInput;
console.log(out.children.length); // 0  -> stored as text, nothing parsed

out.innerHTML = userInput;
console.log(out.children.length); // 1  -> a real <img> element was created
// its onerror handler actually fires: this is stored XSS
```

> [!WARNING]
> **Trap:** "Is `innerHTML` safe if I strip `<script>` tags?" — No. Per the HTML spec a `<script>` inserted via `innerHTML` never executes anyway, but inline handlers like `onerror` and `onload` do.

### Q49. How to create and remove elements?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Teen step: element banao (`createElement`), configure karo (text, class, attributes), phir DOM me jodo (`append`). Jab tak append nahi kiya, element memory me akela pada hai — page par kuch nahi dikhega.
Hatane ka modern one-liner hai `el.remove()`; purana `parent.removeChild(el)` aaj bhi chalta hai par lamba hai.
500 rows add karni ho to har row alag append mat karo — `DocumentFragment` me collect karke ek baar append karo, reflow bachta hai.

**Interview Answer:**

> Use `document.createElement` to build a detached element, set its text and attributes, then insert it with `append`, `prepend`, or `insertBefore`. Remove it with `element.remove()`, or `parent.removeChild(element)` in older code. For bulk insertion, build the nodes in a `DocumentFragment` and append once to minimise reflows.

**Diagram:**

```mermaid
flowchart LR
  A["createElement"] --> B["set text and attributes"]
  B --> C["parent.append"]
  C --> D["live in the DOM"]
  D --> E["element.remove"]
  E --> F["detached from tree"]
```

**Code:**

```html
<ul id="list"></ul>
```

```js
const list = document.getElementById("list");

const li = document.createElement("li"); // exists, but not on the page yet
li.textContent = "New task";
li.className = "item";
list.append(li);                          // now visible

list.prepend(li.cloneNode(true));         // deep copy at the top
console.log(list.children.length);        // 2
li.remove();
console.log(list.children.length);        // 1
```

> [!TIP]
> `append` accepts multiple nodes *and* plain strings and returns `undefined`; `appendChild` takes exactly one Node and returns it. Interviewers love this small distinction.

### Q50. What are events?

**Tags:** `Must Know`

**Samjho (Hinglish):**

Event browser ka signal hai ki "kuch hua" — user ne click kiya, type kiya, page load hua, form submit hua.
Doorbell samjho: bell bajti hai (event) aur jo listener tumne rakha hai wahi darwaza kholta hai (callback).
JS event-driven hai — code ruk kar wait nahi karta, listener register karke aage badh jaata hai aur browser sahi waqt par callback bula leta hai.

**Interview Answer:**

> Events are signals the browser dispatches when something happens, such as user interaction, resource loading, or page lifecycle changes. You respond by registering a listener that the browser invokes with an Event object describing what occurred. This event-driven model keeps the UI responsive without blocking the main thread.

**Diagram:**

```mermaid
sequenceDiagram
  participant User
  participant Browser
  participant Listener
  participant DOM
  User->>Browser: clicks the button
  Browser->>Browser: builds the Event object
  Browser->>Listener: invokes callback with event
  Listener->>DOM: updates text or class
```

**Code:**

```html
<button id="save">Save</button>
```

```js
const btn = document.getElementById("save");

btn.addEventListener("click", (e) => console.log(e.type, e.isTrusted));

// A real user click logs: "click true"
btn.click();
// A scripted click logs:  "click false"  -> isTrusted marks synthetic events
```

> [!NOTE]
> `e.isTrusted` is `true` only for events generated by real user action. Security-gated browser features, like opening a popup, rely on exactly this distinction.

### Q51. What is `addEventListener`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`addEventListener` handler attach karta hai bina purane ko mitaye. Purana `el.onclick = fn` sirf ek handler rakh sakta hai — dusri baar assign kiya to pehla gaya.
Isliye library, analytics aur tumhara code sab ek hi button par saath-saath sun sakte hain.
Third argument me options milte hain: `{ once }`, `{ capture }`, `{ passive }`, aur `{ signal }` (AbortController se bulk removal).

**Interview Answer:**

> `addEventListener(type, handler, options)` registers a handler on a target without overwriting existing ones, unlike the `onclick` property which holds only one. Options include `once`, `capture`, `passive`, and an AbortController `signal`. Removing with `removeEventListener` requires the identical function reference and a matching capture flag.

**Code:**

```js
const btn = document.querySelector("#save");
function onSave() { console.log("saved"); }

btn.addEventListener("click", onSave);
btn.addEventListener("click", () => console.log("analytics")); // both run

btn.onclick = () => console.log("A");
btn.onclick = () => console.log("B"); // overwrites A, only "B" survives

btn.addEventListener("click", onSave);    // duplicate identical listener: ignored
btn.removeEventListener("click", onSave); // works, same reference

const ctrl = new AbortController();
btn.addEventListener("click", onSave, { signal: ctrl.signal });
ctrl.abort(); // removes every listener registered with this signal
```

> [!IMPORTANT]
> `addEventListener("click", () => {})` followed by `removeEventListener("click", () => {})` removes nothing — two arrow functions are different objects. Keep the handler in a variable, or use `{ once: true }` / an AbortController.

### Q52. What is event object?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

Jab event fire hota hai, browser handler ko ek object deta hai jisme poori detail hoti hai — kya hua, kahan hua, kaunsi key dabi, mouse kahan tha. Delivery slip samjho.
Sabse zyada pucha jaane wala pair: `e.target` vs `e.currentTarget`. `target` = jis exact element par click hua, `currentTarget` = jis element par listener laga hai.
Yahi difference event delegation ka poora base hai.

**Interview Answer:**

> Every handler receives an Event object holding metadata about what happened, plus the control methods `preventDefault` and `stopPropagation`. `target` is the deepest element the event originated from, while `currentTarget` is the element whose listener is currently running. Subclasses like MouseEvent and KeyboardEvent add properties such as `clientX` or `key`.

| Property | Meaning |
| --- | --- |
| `type` | `"click"`, `"input"`, `"submit"` |
| `target` | element that actually triggered it |
| `currentTarget` | element the listener is attached to |
| `key` / `code` | character typed vs physical key |
| `clientX` / `clientY` | mouse position in the viewport |

**Code:**

```html
<div id="box"><button id="btn">Click</button></div>
```

```js
document.getElementById("box").addEventListener("click", (e) => {
  console.log(e.type);             // "click"
  console.log(e.target.id);        // "btn"  -> what was actually clicked
  console.log(e.currentTarget.id); // "box"  -> where the listener lives
});
```

> [!TIP]
> With a regular `function` handler `this === e.currentTarget`, but with an arrow function it does not, because arrows inherit `this` lexically. Classic follow-up.

### Q53. What is `preventDefault`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Har event ke saath browser ka apna default behaviour juda hai — form submit karo to reload, link click karo to navigate, checkbox par click karo to toggle.
`e.preventDefault()` sirf us default action ko rokta hai; handler ka baaki code aur event ka bubbling dono chalte rehte hain.
Sabse common use SPA form hai: reload rok kar `fetch` se data bhejo aur page wahi rakho. Ye tabhi kaam karta hai jab event `cancelable` ho.

**Interview Answer:**

> `preventDefault()` cancels the browser's built-in action for an event, such as form submission, link navigation, or a checkbox toggle. It does not stop propagation, and it works only when the event's `cancelable` flag is `true`. After calling it, `event.defaultPrevented` becomes `true`.

**Code:**

```html
<form id="f"><input name="email" /><button>Send</button></form>
<a id="link" href="https://example.com">Open</a>
```

```js
document.getElementById("f").addEventListener("submit", (e) => {
  e.preventDefault();              // page does NOT reload
  console.log(e.cancelable);       // true
  console.log(e.defaultPrevented); // true
});

document.getElementById("link").addEventListener("click", (e) => {
  e.preventDefault();              // navigation blocked, stays on the page
});
```

> [!WARNING]
> **Trap:** `preventDefault` is silently ignored inside a passive listener, and browsers make `touchstart`, `touchmove`, and `wheel` passive by default on window, document, and body. Pass `{ passive: false }` if you truly need to cancel them.

### Q54. What is `stopPropagation`?

**Tags:** `Tricky` · `Practical`

**Samjho (Hinglish):**

Event ek chain me travel karta hai: upar se neeche (capturing), phir target par, phir neeche se upar wapas (bubbling).
`e.stopPropagation()` us chain ko wahi kaat deta hai — parent ke listeners ko event milega hi nahi. Real use: modal ke andar click par "click outside to close" wala parent handler fire na ho.
Par carefully use karo — analytics, dropdown-close logic aur event delegation parent level par bharosa karte hain, aur tum unko chupchap tod dete ho.

**Interview Answer:**

> `stopPropagation()` prevents an event from travelling further along the capture or bubble path, so ancestor listeners never receive it. It does not stop other listeners on the same element — `stopImmediatePropagation()` does that too. Use it sparingly, because it silently breaks event delegation and third-party listeners higher up the tree.

**Diagram:**

```mermaid
flowchart TD
  A["document capture"] --> B["div capture"]
  B --> C["button target"]
  C --> D["div bubble"]
  D --> E["document bubble"]
  C -. "stopPropagation cuts here" .-> F["ancestors never notified"]
```

**Code:**

```html
<div id="outer"><button id="inner">Click</button></div>
```

```js
outer.addEventListener("click", () => console.log("outer"));

inner.addEventListener("click", (e) => {
  console.log("inner");
  e.stopPropagation();  // the outer handler never runs
});
inner.addEventListener("click", () => console.log("second on inner"));

// Clicking the button logs "inner", then "second on inner". "outer" never appears.
```

> [!WARNING]
> **Trap:** People mix this up with `preventDefault`. `preventDefault` cancels the browser's action but the event keeps travelling; `stopPropagation` stops the travel but the default action still happens.

### Q55. How does JS handle forms?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Form ka default behaviour hai submit par page reload — modern apps me wo nahi chahiye. Isliye pattern fix hai: `submit` suno, `preventDefault()` karo, values padho, validate karo, `fetch` se bhejo.
Values padhne ka saaf tarika `new FormData(form)` hai — saare named inputs ek saath utha leta hai.
Free validation bhi milti hai: `required`, `type="email"`, `minlength` — `checkValidity()` sab ek call me check kar leta hai.

**Interview Answer:**

> Attach a `submit` listener to the form, call `preventDefault()` to stop the full-page reload, then read the values. `new FormData(form)` collects all named fields and `Object.fromEntries` turns it into a plain object for a JSON request. Built-in constraint validation via `checkValidity()` and `reportValidity()` covers most basic rules before sending.

**Diagram:**

```mermaid
flowchart TD
  A["user submits form"] --> B["submit event fires"]
  B --> C["preventDefault stops reload"]
  C --> D["read values with FormData"]
  D --> E{"validation passes"}
  E -- "yes" --> F["send with fetch"]
  E -- "no" --> G["show error message"]
```

**Code:**

```html
<form id="signup">
  <input name="email" type="email" required />
  <button type="submit">Join</button>
</form>
```

```js
const form = document.getElementById("signup");

form.addEventListener("submit", async (e) => {
  e.preventDefault();
  if (!form.checkValidity()) return form.reportValidity();

  const data = new FormData(form);
  console.log(data.get("email"));           // "a@b.com"
  const payload = Object.fromEntries(data); // { email: "a@b.com" }

  await fetch("/api/signup", { method: "POST", body: JSON.stringify(payload) });
});
```

> [!IMPORTANT]
> `FormData` only picks up controls that have a `name`, and an unchecked checkbox is omitted entirely rather than sent as `false`. Also listen on the `<form>`, not the button — Enter submits without any button click.

### Q56. What is JSON?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

JSON (JavaScript Object Notation) ek **text format** hai structured data transfer karne ke liye. Ye JavaScript object nahi hai, sirf dikhne me similar hai.
Network sirf text bhej sakta hai, isliye APIs data ko JSON string bana kar bhejti hain aur dusri taraf wapas object bana liya jaata hai.
Rules sakht hain: keys hamesha double quotes me, na comments, na trailing comma, na single quotes. Allowed types sirf 6 — string, number, boolean, null, array, object.

**Interview Answer:**

> JSON is a language-independent text format for structured data, derived from JavaScript object syntax but not identical to it. It supports only strings, numbers, booleans, null, arrays, and objects, and requires double-quoted keys with no comments or trailing commas. It is the default payload format for REST APIs and for storing structured data in `localStorage`.

**Code:**

```js
const text = '{"name":"Saurabh","active":true,"tags":["js","react"]}';
const user = JSON.parse(text);

console.log(user.tags[0]);             // "js"
console.log(typeof text, typeof user); // "string" "object"

// Values JSON cannot represent
console.log(JSON.stringify({ fn() {}, u: undefined, n: null }));
// '{"n":null}'  -> function and undefined keys are dropped
console.log(JSON.stringify([undefined, function () {}]));
// "[null,null]" -> inside arrays they become null instead
```

> [!NOTE]
> Remember both behaviours for unsupported values: **dropped** when they are object properties, converted to **`null`** when they are array items.

### Q57. `JSON.parse` vs `JSON.stringify`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Dono ulte kaam karte hain. `JSON.stringify` = JS value ko string banao (bhejne ya store karne ke liye). `JSON.parse` = string ko wapas JS value banao (use karne ke liye).
Trick: "stringify" me hi *string* likha hai — output string milta hai. localStorage sirf strings rakhta hai, isliye save par `stringify` aur read par `parse` lagta hai.
Round trip perfect nahi hota — `Date` jaakar string ban jaata hai aur wapas string hi rehta hai.

**Interview Answer:**

> `JSON.stringify` serialises a JavaScript value into a JSON string, and `JSON.parse` deserialises a JSON string back into a JavaScript value. `stringify` accepts a replacer and an indent argument for pretty printing, while `parse` accepts a reviver function. The round trip is lossy: Dates become ISO strings, and functions and `undefined` disappear.

**Diagram:**

```mermaid
flowchart LR
  A["JS object"] -- "JSON.stringify" --> B["JSON string"]
  B -- "network or localStorage" --> C["stored text"]
  C -- "response body" --> D["JSON string"]
  D -- "JSON.parse" --> E["JS object"]
```

**Code:**

```js
const user = { name: "Saurabh", when: new Date(0) };

const json = JSON.stringify(user);
console.log(json);
// '{"name":"Saurabh","when":"1970-01-01T00:00:00.000Z"}'

console.log(typeof JSON.parse(json).when);   // "string" -> Date did not survive
console.log(JSON.stringify(user, ["name"])); // '{"name":"Saurabh"}'  replacer

const cyc = {}; cyc.self = cyc;
try { JSON.stringify(cyc); } catch (e) { console.log(e.name); } // "TypeError"
```

> [!WARNING]
> **Trap:** "Is `JSON.parse(JSON.stringify(obj))` a good deep clone?" — Only for plain JSON-safe data. It loses Dates, functions, `Map`, `Set`, and `undefined`, and throws on circular references. Use `structuredClone(obj)`.

### Q58. What is Date object?

**Tags:** `Practical` · `Tricky`

**Samjho (Hinglish):**

`Date` internally sirf ek number rakhta hai: 1 January 1970 UTC se ab tak ke milliseconds. Baaki sab getters usi number ka formatted view hain.
Sabse bada trap: months **0-indexed** hain. `getMonth()` 7 de to wo August hai, July nahi. Days normal hain, 1 se start.
Invalid date crash nahi karta, chupchap `Invalid Date` ban jaata hai jiska `getTime()` `NaN` hota hai — isliye validate karna zaroori hai.

**Interview Answer:**

> `Date` represents a moment in time as milliseconds since the Unix epoch, with getters for year, month, day, and time in either local or UTC form. Months are zero-indexed and `getDay()` returns the weekday with 0 as Sunday. Invalid input yields an `Invalid Date` object rather than throwing, so parsed dates must be validated.

**Code:**

```js
const d = new Date("2026-08-17T10:30:00Z");

console.log(d.toISOString()); // "2026-08-17T10:30:00.000Z"
console.log(d.getUTCMonth()); // 7  -> 0-indexed, so 7 is August
console.log(d.getUTCDate());  // 17 -> day of month, 1-indexed
console.log(d.getUTCDay());   // 1  -> 0 is Sunday, so 1 is Monday

console.log(typeof Date.now());               // "number"  ms since epoch
console.log(new Date(2026, 0, 1).getMonth()); // 0  -> January

const bad = new Date("2026-13-45");
console.log(bad.toString());              // "Invalid Date"
console.log(Number.isNaN(bad.getTime())); // true  -> how you validate
```

> [!WARNING]
> **Trap:** `new Date("2026-08-17")` is parsed as **UTC** midnight, but `new Date("2026-08-17T00:00:00")` without `Z` is parsed as **local** time. In a negative-offset timezone the first one displays as 16 August.

### Q59. What is Math object?

**Tags:** `Practical`

**Samjho (Hinglish):**

`Math` ek plain namespace object hai jisme numeric helpers aur constants hain — constructor nahi hai, isliye `new Math()` TypeError deta hai.
Rounding family yaad rakho: `round` nearest, `floor` neeche, `ceil` upar, `trunc` sirf decimal kaat deta hai. Negatives me `floor` aur `trunc` alag behave karte hain.
`Math.random()` 0 (inclusive) se 1 (exclusive) ke beech float deta hai — integer chahiye to multiply karke `Math.floor` lagao.

**Interview Answer:**

> `Math` is a built-in namespace object holding numeric utilities and constants such as `PI` and `E`. It provides rounding through `round`, `floor`, `ceil`, and `trunc`, comparison through `max` and `min`, and pseudo-random values through `random`. All members are static, so it is never instantiated.

**Code:**

```js
console.log(Math.round(2.5), Math.round(-2.5));  // 3 -2  -> .5 goes toward +Infinity
console.log(Math.floor(-2.1), Math.trunc(-2.1)); // -3 -2 -> differ on negatives
console.log(Math.ceil(-2.1));                    // -2

console.log(Math.max(2, 8), Math.min(2, 8));     // 8 2
console.log(Math.max(...[3, 9, 1]));             // 9  -> arrays need spread
console.log(Math.max());                         // -Infinity  (no arguments)

console.log(Math.floor(Math.random() * 6) + 1);  // random integer 1..6
console.log(2 ** 10, Math.abs(-7), Math.sqrt(16)); // 1024 7 4
```

> [!IMPORTANT]
> `Math.random()` is not cryptographically secure. For tokens, OTPs, or anything security-related use `crypto.getRandomValues()` or `crypto.randomUUID()`.

### Q60. What is `setTimeout`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`setTimeout(fn, delay)` browser se kehta hai "ye function `delay` ms baad chala dena" aur turant aage badh jaata hai — code rukta nahi.
Delay ek **minimum** hai, guarantee nahi. Stack busy hua to callback intezaar karega; blocking loop ke saath 0 ms bhi seconds ban sakta hai.
Timer callback macrotask queue me jaata hai, promises microtask queue me — microtasks pehle drain hoti hain, isliye `setTimeout(fn, 0)` promise ke *baad* chalta hai.

**Interview Answer:**

> `setTimeout` schedules a callback to run once after a minimum delay and returns a timer id that `clearTimeout` can cancel. It is a host API, not part of the language, and the callback is queued as a macrotask, so it always runs after the current synchronous code and after all pending microtasks. The delay is a lower bound, not a precise guarantee.

**Diagram:**

```mermaid
flowchart LR
  A["Call Stack"] --> B["setTimeout registered"]
  B --> C["Timer in Web API"]
  C --> D["Callback Queue"]
  D --> E["Event Loop waits for empty stack"]
  E --> A
```

**Code:**

```js
console.log("A");
setTimeout(() => console.log("C"), 0);
Promise.resolve().then(() => console.log("B"));
console.log("A2");
// Order: "A", "A2", "B", "C"  -> the microtask beats the 0ms timer

const id = setTimeout(() => console.log("never"), 10);
clearTimeout(id);                                    // cancelled
setTimeout((a, b) => console.log(a, b), 5, "x", "y"); // "x y" extra args passed

for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 20); // 3, 3, 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j), 25); // 0, 1, 2
```

> [!TIP]
> The `var` vs `let` loop above is the most common `setTimeout` follow-up. `var` has one function-scoped binding shared by every callback, while `let` creates a fresh binding per iteration.

### Q61. What is `setInterval`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`setTimeout` ek baar chalta hai, `setInterval` baar-baar — jaise deewar ki ghadi ka har second wala tick.
Ye ek numeric id return karta hai jise `clearInterval` me dena zaroori hai, warna timer page band hone tak chalta rahega aur memory leak banega.
Sabse badi galatfehmi: 1000ms ka matlab "exactly 1 second baad" nahi, balki "kam se kam 1 second wait, phir queue me lago" — main thread busy hua to tick late aayega.

**Interview Answer:**

> `setInterval` schedules a callback to run repeatedly with a minimum fixed delay, and returns an ID that `clearInterval` uses to stop it.
> The delay is a minimum, not a guarantee — if the main thread is busy, the tick runs late. For work whose duration varies, a self-scheduling `setTimeout` chain is safer because it guarantees a gap between runs.

**Diagram:**

```mermaid
flowchart LR
  A["setInterval called"] --> B["wait delay"]
  B --> C["callback queued"]
  C --> D["event loop runs it"]
  D --> B
  D --> E["clearInterval stops timer"]
```

**Code:**

```js
let count = 0;
const id = setInterval(() => {
  count++;
  console.log("tick", count); // tick 1, tick 2, tick 3
  if (count === 3) clearInterval(id);
}, 100);
// Safer when duration varies: const loop = () => setTimeout(() => { work(); loop(); }, 100);
```

> [!WARNING]
> **Trap:** "Does `setInterval(fn, 1000)` run exactly every second?" No. It only guarantees a minimum wait. Also, forgetting `clearInterval` on component unmount is a classic React memory-leak bug.

### Q62. What is a callback?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Callback matlab ek function jo aap doosre function ko argument ki tarah de dete ho, taki wo "baad me" call kar sake.
Analogy: restaurant me order dene ke baad aap kitchen ke saamne khade nahi rehte — phone number de dete ho, khaana ready hone par wo call karte hain. Wahi call = callback.
JS single-threaded hai, isliye waiting wale kaam ke liye ye "mujhe baad me bula lena" pattern hi asli mechanism hai. Callback sync bhi ho sakta hai (`map`) aur async bhi (`setTimeout`).

**Interview Answer:**

> A callback is a function passed as an argument to another function so it can be invoked later.
> Synchronous callbacks like the one in `map` run immediately during the call; asynchronous callbacks like `setTimeout` are invoked by the runtime after the current call stack empties. Callbacks are the foundation of non-blocking work in JavaScript, and Promises are a structured wrapper over the same idea.

**Diagram:**

```mermaid
flowchart LR
  A["your function"] --> B["passed as argument"]
  B --> C["higher order function"]
  C --> D["work finishes, callback invoked"]
```

**Code:**

```js
function fetchUser(id, callback) {
  console.log("fetching");                     // 1st
  callback({ id });                            // sync callback runs immediately
}
fetchUser(7, (u) => console.log("got", u.id)); // got 7  (2nd)
console.log("after");                          // after  (3rd)

setTimeout(() => console.log("later"), 0);     // async callback
console.log("now");                            // "now" prints BEFORE "later"
```

> [!NOTE]
> Nesting async callbacks deeply creates "callback hell". The follow-up is always: how do Promises and `async/await` fix it? Answer: they flatten nesting and give a single error channel.

### Q63. `push`, `pop`, `shift`, `unshift`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Ye chaaron array ko **mutate** karte hain — original hi badalta hai, naya array nahi banta.
`push`/`pop` end pe kaam karte hain, `shift`/`unshift` start pe. Trick: "sh" wale **sh**uruaat pe kaam karte hain.
Return value dhyaan se: `push` aur `unshift` **nayi length** dete hain, `pop` aur `shift` **hataayi hui item**. Start wale operations sab indexes re-number karte hain, isliye O(n) hain.

**Interview Answer:**

> All four mutate the original array. `push` and `pop` add and remove from the end; `unshift` and `shift` add and remove from the front.
> `push` and `unshift` return the new length, while `pop` and `shift` return the removed element, or `undefined` on an empty array. Front operations are O(n) because every remaining index shifts, so prefer end operations in hot loops.

**Diagram:**

```mermaid
flowchart LR
  A["unshift adds here"] --> B["index 0"]
  B --> C["middle items"]
  C --> D["last index"]
  D --> E["push adds here, pop removes here"]
  B --> F["shift removes here"]
```

**Code:**

```js
const arr = ["a", "b", "c"];
console.log(arr.push("d"));    // 4          new length
console.log(arr.pop());        // "d"        removed item
console.log(arr.shift());      // "a"        removed item
console.log(arr.unshift("z")); // 3          new length
console.log(arr);              // [ 'z', 'b', 'c' ]
console.log([].pop());         // undefined  empty array is safe
```

> [!IMPORTANT]
> Follow-up: "how do I do this without mutating?" Use `[...arr, x]` instead of `push`, `arr.slice(0, -1)` instead of `pop`, and `[x, ...arr]` instead of `unshift`. ES2023 also adds `toSorted`, `toReversed` and `toSpliced` as non-mutating versions.

### Q64. `slice` vs `splice`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`slice` = photocopy nikalna. Original file waisi ki waisi rehti hai, aapko ek naya tukda milta hai.
`splice` = original kagaz me se kaat dena. Original badal jaata hai, aur kaate hue tukde wapas milte hain.
Signature alag hai: `slice(start, end)` jisme `end` exclusive hai, aur `splice(start, deleteCount, ...items)`. Spelling se yaad rakho — spl**i**ce "**i**n place" change karta hai.

**Interview Answer:**

> `slice(start, end)` returns a shallow copy of a portion of the array without touching the original, and `end` is exclusive.
> `splice(start, deleteCount, ...items)` mutates the array in place, removing and optionally inserting elements, and it returns an array of the removed items — not the modified array. Negative indices in `slice` count from the end, so `arr.slice(-2)` takes the last two elements.

**Diagram:**

```mermaid
flowchart TD
  A["original array"] --> B["slice"]
  A --> C["splice"]
  B --> D["new array returned, original unchanged"]
  C --> F["removed items returned"]
  C --> G["original mutated"]
```

**Code:**

```js
const nums = [10, 20, 30, 40, 50];
console.log(nums.slice(1, 3)); // [ 20, 30 ]  end index excluded
console.log(nums);             // [ 10, 20, 30, 40, 50 ]  untouched
const removed = nums.splice(1, 2, 99); // remove 2 from index 1, insert 99
console.log(removed);          // [ 20, 30 ]  the REMOVED items
console.log(nums);             // [ 10, 99, 40, 50 ]  mutated
console.log(nums.slice(-2));   // [ 40, 50 ]  negative index counts from the end
```

> [!WARNING]
> **Trap:** `const x = arr.splice(1, 2)` does not give you the shortened array — it gives you the removed chunk. Assuming otherwise is one of the most common array bugs in interviews.

### Q65. What is `map`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`map` matlab "har item ko ek machine se guzaaro aur usi length ka naya array le lo".
Analogy: factory conveyor belt — 5 kachche aam andar gaye, 5 packed aam bahar aaye. Count kabhi nahi badalta.
Original array safe rehta hai, isliye React lists ka default tool yahi hai. Callback ko 3 arguments milte hain — `(item, index, wholeArray)` — aur yahi doosra argument sabse bada trap banata hai.

**Interview Answer:**

> `map` calls a callback for every element and returns a new array of the same length containing the returned values.
> It does not mutate the original array, which makes it ideal for immutable data flows like React rendering. The callback receives `(element, index, array)`, so passing a multi-argument built-in such as `parseInt` directly produces wrong results.

**Diagram:**

```mermaid
flowchart LR
  A["1"] --> B["callback n times 2"]
  C["2"] --> B
  D["3"] --> B
  B --> E["new array 2 4 6"]
  E --> F["original 1 2 3 unchanged"]
```

**Code:**

```js
const nums = [1, 2, 3];
console.log(nums.map((n) => n * 2)); // [ 2, 4, 6 ]
console.log(nums);                   // [ 1, 2, 3 ]  unchanged
console.log(["1", "2", "3"].map(Number));   // [ 1, 2, 3 ]
console.log(["1", "2", "3"].map(parseInt)); // [ 1, NaN, NaN ]
// map passes the index as radix: parseInt("2", 1) is NaN
console.log([1, 2, 3].map((n) => { n * 2; })); // [ undefined, undefined, undefined ]
```

> [!WARNING]
> **Trap:** Two classics — `map(parseInt)` because `map` passes the index as the radix, and forgetting `return` inside a block-bodied arrow, which fills the array with `undefined`.

### Q66. What is `filter`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`filter` chhalni hai. Har item se poochta hai "tu pass hua ya nahi?" — jo truthy deta hai wahi naye array me jaata hai.
`map` length preserve karta hai, `filter` length **ghata** sakta hai (0 se lekar original length tak).
Kuch nahi milta to `null` nahi, **empty array** `[]` milta hai — isliye result ko `.length` se check karna padta hai.

**Interview Answer:**

> `filter` returns a new array containing only the elements for which the callback returns a truthy value, leaving the original untouched.
> The result length ranges from zero to the original length, and when nothing matches it returns an empty array rather than `undefined` or `null`. A common idiom is `arr.filter(Boolean)` to strip out all falsy values in one pass.

**Diagram:**

```mermaid
flowchart LR
  A["all users"] --> B["predicate u dot active"]
  B --> C["truthy keeps item"]
  B --> D["falsy drops item"]
  C --> E["new filtered array"]
```

**Code:**

```js
const users = [{ name: "A", active: true }, { name: "B", active: false }, { name: "C", active: true }];
console.log(users.filter((u) => u.active).length);   // 2
console.log([1, 2, 3].filter((n) => n > 10));        // []  empty, not undefined
console.log([0, 1, "", "hi", null].filter(Boolean)); // [ 1, 'hi' ]
console.log(users.filter((u) => u.active).map((u) => u.name)); // [ 'A', 'C' ]
```

> [!TIP]
> If you need one item, say `find` instead of `filter(...)[0]` — `find` stops at the first match, so it is both clearer and cheaper. Interviewers notice this.

### Q67. What is `reduce`?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`reduce` array ko ek single value me "fold" kar deta hai — sum, object, string, kuch bhi.
Analogy: snowball pahaad se lurhak raha hai. Har item pe wo thoda aur bada hota hai; jo aakhir me bacha, wahi result.
Signature: `reduce((acc, current, index, array) => newAcc, initialValue)`. `initialValue` dena hamesha safe hai — bina uske empty array pe ye **TypeError** throw karta hai.

**Interview Answer:**

> `reduce` folds an array into a single value by running an accumulator callback over each element.
> If you pass an initial value, iteration starts at index 0; if you omit it, the first element becomes the accumulator and iteration starts at index 1. Calling `reduce` on an empty array without an initial value throws a TypeError, so always supply the seed.

**Diagram:**

```mermaid
flowchart LR
  A["acc 0"] --> B["plus 1 gives 1"]
  B --> C["plus 2 gives 3"]
  C --> D["plus 3 gives 6"]
  D --> E["plus 4 gives 10"]
```

**Code:**

```js
const nums = [1, 2, 3, 4];
console.log(nums.reduce((acc, n) => acc + n, 0)); // 10
console.log(nums.reduce((acc, n) => acc + n));    // 10  first item is the seed
const words = ["a", "b", "a"]; // building an object: frequency count
console.log(words.reduce((acc, w) => { acc[w] = (acc[w] || 0) + 1; return acc; }, {}));
// { a: 2, b: 1 }
console.log([].reduce((a, b) => a + b, 0)); // 0
// [].reduce((a, b) => a + b);  // TypeError: Reduce of empty array with no initial value
```

> [!IMPORTANT]
> Two guaranteed follow-ups: what happens without an initial value on an empty array (TypeError), and forgetting to `return acc` inside the callback, which makes the accumulator `undefined` on the very next iteration.

### Q68. `forEach` vs `map`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Dono har item pe ghoomte hain, par **intent** alag hai. `forEach` bolta hai "kuch kaam kar do" (side effect), `map` bolta hai "kuch bana ke do" (transform).
`forEach` hamesha `undefined` return karta hai — isliye uske aage `.filter()` ya `.map()` chain nahi kar sakte.
Rule of thumb: result variable me store karna hai to `map`; sirf DOM update ya logging karni hai to `forEach`. Dono ko `break` se rok nahi sakte — uske liye `for...of` ya `some`/`every` chahiye.

**Interview Answer:**

> `forEach` executes a callback for each element purely for side effects and always returns `undefined`, so it cannot be chained.
> `map` returns a new array of the transformed values with the same length, which makes it the right choice whenever the result is needed.
> Neither can be stopped early with `break`; for early exit use `for...of`, `some`, or `every`.

| | `forEach` | `map` |
| --- | --- | --- |
| Returns | `undefined` | new array, same length |
| Chainable | No | Yes |
| Intent | side effects | transformation |
| Early exit | not possible | not possible |
| Mutates original | no (unless you do) | no |

**Code:**

```js
const nums = [1, 2, 3];
console.log(nums.forEach((n) => n * 2)); // undefined
console.log(nums.map((n) => n * 2));     // [ 2, 4, 6 ]

// using map only for side effects is a code smell:
// nums.map((n) => console.log(n));  <- builds a throwaway [undefined, undefined, undefined]
nums.forEach((n) => console.log(n));     // 1 2 3  correct tool
```

> [!TIP]
> Interview line worth memorising: "I use `map` when I need the result and `forEach` when I only need the effect." That one sentence answers the whole question.

### Q69. `find` vs `findIndex`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Dono pehle matching item par ruk jaate hain — poora array scan nahi karte, isliye `filter` se fast hain.
Farq sirf itna: `find` **item** deta hai, `findIndex` uska **position**. Not-found case yaad rakho — `find` deta hai `undefined`, `findIndex` deta hai `-1`.
`findIndex` tab chahiye jab us position par kuch karna ho, jaise `splice` ya us index ko replace karna.

**Interview Answer:**

> Both scan the array and stop at the first element for which the predicate returns true.
> `find` returns that element, or `undefined` if nothing matches; `findIndex` returns its index, or `-1`.
> Use `findIndex` when you need the position to update or remove the item, and `find` when you just need the value.

| | Found | Not found |
| --- | --- | --- |
| `find` | the element | `undefined` |
| `findIndex` | the index | `-1` |
| `filter` | array of all matches | `[]` |
| `includes` | `true` | `false` |

**Code:**

```js
const users = [{ id: 1, name: "A" }, { id: 2, name: "B" }];
console.log(users.find((u) => u.id === 2));      // { id: 2, name: 'B' }
console.log(users.findIndex((u) => u.id === 2)); // 1
console.log(users.find((u) => u.id === 9));      // undefined
console.log(users.findIndex((u) => u.id === 9)); // -1

console.log([1, 2, 3].findLast((n) => n < 3));   // 2   ES2023, searches backwards
```

> [!WARNING]
> **Trap:** `if (users.findIndex(fn))` is buggy — index `0` is falsy, so a match at position 0 looks like "not found". Always compare explicitly with `!== -1`.

### Q70. What is `includes`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`includes` ek simple haan/naa sawaal hai: "ye value andar hai ya nahi?" Array par bhi chalta hai aur string par bhi.
Purane din me log `indexOf(x) !== -1` likhte the — `includes` usi ka readable version hai (ES2016). Ek important farq: `includes` `NaN` dhoondh leta hai, `indexOf` nahi, kyunki `NaN === NaN` false hota hai.
Objects par ye reference compare karta hai, value nahi — dikhne me same do objects ko ye alag maanta hai.

**Interview Answer:**

> `includes` returns a boolean indicating whether an array or string contains a given value, using SameValueZero comparison.
> Unlike `indexOf`, it correctly detects `NaN`, and it reads far better than an `!== -1` check.
> For arrays of objects it compares by reference, so you need `some` with a predicate to match by property value.

| Check | `includes` | `indexOf` |
| --- | --- | --- |
| Returns | `true` / `false` | index or `-1` |
| Finds `NaN` | yes | no |
| Second arg | start index | start index |
| Objects | by reference | by reference |

**Code:**

```js
console.log(["admin", "user"].includes("admin")); // true
console.log("javascript".includes("script"));     // true
console.log([NaN].includes(NaN));                 // true
console.log([NaN].indexOf(NaN));                  // -1
console.log([1, 2, 3].includes(2, 2));            // false  starts searching at index 2
console.log([{ a: 1 }].includes({ a: 1 }));       // false  different reference
console.log([{ a: 1 }].some((o) => o.a === 1));   // true   correct way for objects
```

> [!NOTE]
> `includes` is case-sensitive on strings. For case-insensitive matching, lowercase both sides first: `text.toLowerCase().includes(q.toLowerCase())`.

### Q71. What is spread operator?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Spread (`...`) ka kaam hai container ko **kholna** aur uske items bahar bikhera dena.
Analogy: gift box kholke saara saamaan mez par rakh dena — ab usme aur cheezein mila kar naya box bana sakte ho.
Array, string, Set jaise iterables par chalta hai, aur ES2018 se plain objects par bhi. Sabse zaroori baat: ye **shallow** copy banata hai — top level naya, par nested objects abhi bhi share hote hain.

**Interview Answer:**

> The spread syntax expands an iterable or an object's own enumerable properties into individual elements or key-value pairs.
> It is the standard way to copy and extend arrays and objects immutably, and to pass an array as separate function arguments. The copy is shallow, so nested objects are still shared by reference between the original and the copy.

**Diagram:**

```mermaid
flowchart LR
  A["source object"] --> B["top level values copied"]
  B --> C["new object"]
  A --> D["nested object shared by reference"]
  C --> D
```

**Code:**

```js
console.log([...[1, 2], 3]);                             // [ 1, 2, 3 ]
console.log({ ...{ name: "A", city: "X" }, city: "Y" }); // { name: 'A', city: 'Y' }
console.log(Math.max(...[3, 9, 4]));                     // 9   spread as arguments
console.log([..."hi"]);                                  // [ 'h', 'i' ]
const nested = { p: { c: 1 } };
const copy = { ...nested };
copy.p.c = 99;           // mutating the copy's nested object...
console.log(nested.p.c); // 99  ...changes the original too, spread is shallow
```

> [!WARNING]
> **Trap:** "Is spread a deep copy?" No. For a true deep copy use `structuredClone(obj)` (modern browsers and Node 17+), not `{ ...obj }`.

### Q72. What is rest parameter?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Rest bilkul spread ka ulta hai — spread kholta hai, rest **collect** karta hai.
Syntax dono ka `...` hi hai, par jagah se pata chalta hai: function ke **parameter** me ya destructuring ke **left side** me ho to wo rest hai.
Ye hamesha ek asli array deta hai, purane `arguments` ki tarah array-like nahi — isliye `map`/`reduce` seedha chalte hain. Rule: rest hamesha last parameter ho, aur ek hi ho sakta hai.

**Interview Answer:**

> A rest parameter uses `...` in a function's parameter list to collect all remaining arguments into a real array.
> Unlike the legacy `arguments` object it is a genuine array, works in arrow functions, and only includes the parameters not already named.
> It must be the last parameter, and it is not counted in `fn.length`.

| | Spread | Rest |
| --- | --- | --- |
| Direction | expands one into many | gathers many into one |
| Where | call site / literal | parameter list, destructuring target |
| Example | `f(...arr)` | `function f(...arr)` |

**Code:**

```js
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
console.log(sum(1, 2, 3)); // 6
console.log(sum());        // 0   empty array, not undefined
console.log(sum.length);   // 0   rest params are not counted

function logIt(first, ...rest) { console.log(first, rest); }
logIt("a", "b", "c");      // a [ 'b', 'c' ]

const { a, ...others } = { a: 1, b: 2, c: 3 };
console.log(others);       // { b: 2, c: 3 }  rest in destructuring
```

> [!TIP]
> Great one-liner for interviews: "Same three dots, opposite jobs — rest packs on the left, spread unpacks on the right."

### Q73. What is destructuring?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Destructuring matlab object ya array ke andar se values nikaal kar seedha variables me daal dena, bina `user.name` baar-baar likhe.
Array me **position** matter karti hai, object me **key ka naam** — isliye object destructuring me order koi maayne nahi rakhta.
Default value tabhi lagti hai jab value `undefined` ho; `null` par default nahi lagta — ye classic trap hai. Nesting, renaming aur function parameters me use — ye teen patterns roz kaam aate hain.

**Interview Answer:**

> Destructuring unpacks values from arrays or properties from objects into distinct variables using a pattern on the left side of an assignment.
> Arrays destructure by position, objects by key name, and both support renaming, defaults, and nesting.
> Defaults apply only when the value is strictly `undefined`, so a `null` value will not trigger the fallback.

**Code:**

```js
const user = { name: "Saurabh", address: { city: "Delhi" } };
const { name, role = "guest", address: { city } } = user;
console.log(name, role, city); // Saurabh guest Delhi

const [first, , third = 0] = [10, 20];
console.log(first, third);     // 10 0   hole skipped, default used

let x = 1, y = 2;
[x, y] = [y, x];               // swap without a temp variable
console.log(x, y);             // 2 1

const { missing } = {};
console.log(missing);          // undefined  safe on missing keys
// const { z } = null;
// TypeError: Cannot destructure property 'z' of 'null' as it is null.
```

> [!IMPORTANT]
> Destructuring `null` or `undefined` throws. Guard it with a default on the whole parameter: `function f({ a } = {}) {}` — this is exactly how React component props are usually written.

### Q74. What is optional chaining?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`?.` ka matlab hai "agar ye cheez `null` ya `undefined` hai to aage mat jaao, chup-chaap `undefined` de do".
Pehle log `user && user.profile && user.profile.city` likhte the — ES2020 ne isse ek chhote operator me badal diya.
Ye sirf `null`/`undefined` par short-circuit hota hai; `0`, `""`, `false` par normally aage badhta hai. Teen forms hain — `a?.b`, dynamic key ke liye `a?.[k]`, aur method ke liye `a?.()`.

**Interview Answer:**

> Optional chaining `?.` short-circuits and evaluates to `undefined` when the value before it is `null` or `undefined`, instead of throwing a TypeError.
> It works for property access, bracket access with `?.[]`, and function calls with `?.()`, which is useful for optional callbacks. It only guards against nullish values, so it is not a substitute for checking that a key actually exists.

**Diagram:**

```mermaid
flowchart TD
  A["evaluate user dot profile"] --> B{"is it null or undefined"}
  B -->|"yes"| C["stop and return undefined"]
  B -->|"no"| D["access dot city"]
  D --> E["actual value"]
```

**Code:**

```js
const user = { profile: null };
console.log(user.profile?.city);   // undefined  short-circuited
console.log(user.settings?.theme); // undefined
// user.settings.theme -> TypeError: Cannot read properties of undefined (reading 'theme')
console.log(user.save?.());        // undefined  method may not exist
const key = "profile";
console.log(user?.[key]);          // null       dynamic key access
console.log(user.profile?.city ?? "Unknown"); // "Unknown"  pairs well with ??
```

> [!WARNING]
> **Trap:** Do not use `?.` everywhere. If a value should always exist, silencing the error hides real bugs — you get a mysterious `undefined` far downstream instead of a clear crash at the source.

### Q75. What is nullish coalescing?

**Tags:** `Must Know` · `Tricky`

**Samjho (Hinglish):**

`??` ka matlab: "left side agar `null` ya `undefined` hai tabhi right side do, warna left hi rakho".
`||` isse zyada aggressive hai — wo har falsy value par fallback maar deta hai, matlab `0`, `""` aur `false` bhi replace ho jaate hain.
Real bug: `const count = userCount || 10` — user ne genuinely `0` rakha hai to code chup-chaap `10` dikha dega. "Missing hai" vs "zero/empty hai" ka farq rakhna ho to hamesha `??` (ES2020) use karo.

**Interview Answer:**

> The nullish coalescing operator `??` returns the right-hand operand only when the left side is `null` or `undefined`.
> This differs from `||`, which falls back on any falsy value including `0`, `""`, `NaN` and `false`, and that difference causes real defaults-related bugs.
> `??` cannot be mixed directly with `&&` or `||` without parentheses — doing so is a SyntaxError.

| Left value | `left \|\| "fb"` | `left ?? "fb"` |
| --- | --- | --- |
| `0` | `"fb"` | `0` |
| `""` | `"fb"` | `""` |
| `false` | `"fb"` | `false` |
| `null` | `"fb"` | `"fb"` |
| `undefined` | `"fb"` | `"fb"` |

**Code:**

```js
console.log(0 ?? 10);          // 0     zero is a valid value
console.log(0 || 10);          // 10    the bug
console.log("" ?? "N/A");      // ""    empty string preserved
console.log(null ?? "N/A");    // "N/A"
console.log((null || undefined) ?? "x"); // "x"  parentheses required
let cfg;
cfg ??= "default";             // logical nullish assignment, ES2021
console.log(cfg);              // "default"
```

> [!IMPORTANT]
> `null ?? undefined ?? "x"` is fine, but `a || b ?? c` throws a SyntaxError. Mixing `??` with `&&` or `||` always needs explicit parentheses.

### Q76. What are modules?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Modules code ko alag files me todte hain aur har file ka apna private scope hota hai — jo `export` na ho wo bahar dikhta hi nahi. Purane din me sab kuch global tha aur `<script>` ka order galat hua to app toot jaati thi; ES2015 modules ne isko fix kiya.
Module file automatically strict mode me chalti hai, `<script type="module">` by default `defer` jaisa behave karta hai, aur ek module chahe 10 files se import ho — evaluate sirf **ek baar** hota hai.

**Interview Answer:**

> Modules split code into files that each have their own scope, exposing only what they explicitly `export` and pulling in what they `import`.
> ES modules are static, so imports are hoisted and resolved before execution, which enables tree-shaking and circular-dependency detection. A module is evaluated only once no matter how many files import it, runs in strict mode, and in browsers `<script type="module">` is deferred by default.

**Diagram:**

```mermaid
flowchart LR
  A["math dot js exports add"] --> C["module graph"]
  B["api dot js exports fetchUser"] --> C
  C --> D["app dot js imports both"]
  D --> E["evaluated once each, cached"]
```

**Code:**

```js
// math.js
export const PI = 3.14159;
export function add(a, b) { return a + b; }
console.log("math.js evaluated once"); // logs once, however many files import it
// app.js
import { add, PI as pi } from "./math.js";
import * as math from "./math.js"; // namespace import, does NOT re-run the file
console.log(add(2, 3), pi);        // 5 3.14159
console.log(Object.keys(math));    // [ 'PI', 'add' ]
```

> [!NOTE]
> `import`/`export` (ESM) is the standard; `require`/`module.exports` (CommonJS) is Node's older system. In Node you opt into ESM with `"type": "module"` in `package.json` or an `.mjs` extension.

### Q77. Named export vs default export?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Named export = exact naam se lena padta hai, aur ek file me kitne bhi ho sakte hain. Default export = ek file me sirf ek, aur import karte waqt koi bhi naam de sakte ho.
Yahi flexibility default ki kamzori bhi hai: alag developers ek hi cheez ko alag naam se import kar lete hain aur codebase inconsistent ho jaata hai.
Named exports me autocomplete kaam karta hai, rename refactor safe hota hai, aur tree-shaking better hoti hai. Dono mila bhi sakte ho — ek default component plus kuch named helpers.

**Interview Answer:**

> A module can have many named exports, which must be imported using their exact names in braces, and at most one default export, which can be imported under any name without braces.
> Named exports give better autocomplete, safer renaming, and more reliable tree-shaking, so most style guides prefer them.
> Both can coexist in the same file: `import User, { ROLE } from "./user.js"`.

| | Named | Default |
| --- | --- | --- |
| Count per file | many | one |
| Import syntax | `import { x } from` | `import x from` |
| Rename | `{ x as y }` | free, any name |
| Typo behaviour | build/runtime error | silently imports the default |

**Code:**

```js
// user.js
export const ROLE = "admin";                    // named
export function isAdmin(u) { return u.role === ROLE; } // named
export default function User() {}               // default

// app.js
import User, { ROLE, isAdmin as check } from "./user.js";
import Anything from "./user.js"; // valid: default can be renamed at will
console.log(ROLE); // "admin"
```

> [!WARNING]
> **Trap:** With default exports a typo in the import name is not an error — you still get the default value under a misleading name. Named exports fail loudly, which is usually what you want.

### Q78. What is localStorage?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

`localStorage` browser ki ek chhoti si permanent diary hai — data tab band, browser band, ya machine restart ke baad bhi rehta hai.
Ye sirf **strings** store karta hai: object daalna hai to `JSON.stringify`, nikalte waqt `JSON.parse`. Number daaloge to string ban ke wapas aayega.
Per origin roughly 5MB limit hai aur ye **synchronous** hai. Sabse important — ye secure storage nahi hai, koi bhi JS (aur XSS) isko padh sakta hai, isliye tokens yahan mat rakho.

**Interview Answer:**

> `localStorage` is a browser Web Storage API that persists key-value string pairs per origin with no expiry, surviving page reloads and browser restarts.
> Everything is stored as a string, so objects must be serialised with `JSON.stringify` and parsed on read, and `getItem` returns `null` for a missing key. It is synchronous and readable by any script on the origin, so it should not hold sensitive data like auth tokens.

| | localStorage | sessionStorage | Cookie |
| --- | --- | --- | --- |
| Lifetime | until cleared | until tab closes | expiry date |
| Size | about 5MB | about 5MB | about 4KB |
| Sent to server | no | no | yes, every request |

**Code:**

```js
// browser only
localStorage.setItem("theme", "dark");
console.log(localStorage.getItem("theme")); // "dark"
console.log(localStorage.getItem("nope"));  // null  not undefined

localStorage.setItem("count", 5);
console.log(typeof localStorage.getItem("count")); // "string"  number was coerced

localStorage.setItem("user", JSON.stringify({ id: 1 }));
console.log(JSON.parse(localStorage.getItem("user")).id); // 1
localStorage.removeItem("theme");
localStorage.clear(); // wipes everything for this origin
```

> [!IMPORTANT]
> Two follow-ups to expect: "why not store JWTs here?" (XSS can read it — prefer an httpOnly cookie), and "what if storage is full or blocked in private mode?" (`setItem` throws a QuotaExceededError, so wrap it in `try...catch`).

### Q79. What are errors in JS?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Error ek object hai jo batata hai "yahan kuch galat hua". Har error ke paas `name`, `message` aur `stack` hote hain.
Do family hain: parse-time (SyntaxError — code chalne se pehle hi fail) aur runtime (TypeError, ReferenceError — chalte-chalte fail).
`try...catch` sirf **runtime** errors pakadta hai; usi file ka SyntaxError `try` me daal kar bhi nahi pakad sakte. Apna `class ValidationError extends Error` banana professional habit hai — caller `instanceof` se filter kar leta hai.

**Interview Answer:**

> An error is an object describing a failure, carrying `name`, `message` and `stack` properties, and all built-in types inherit from `Error`.
> SyntaxError happens at parse time and cannot be caught by a surrounding `try...catch` in the same script, while TypeError, ReferenceError and RangeError happen at runtime and can be. Extending `Error` with a custom class lets callers distinguish failure types with `instanceof`.

| Error | Typical cause |
| --- | --- |
| `SyntaxError` | invalid code, bad JSON in `JSON.parse` |
| `ReferenceError` | using an undeclared variable, or a TDZ access |
| `TypeError` | calling a non-function, reading a property of `null` |
| `RangeError` | invalid array length, deep recursion overflow |

**Code:**

```js
try { null.name; } catch (e) {
  console.log(e.name, "|", e.message); // TypeError | Cannot read properties of null (reading 'name')
  console.log(e instanceof Error);     // true
}
try { undeclaredVar; } catch (e) { console.log(e.name); }        // "ReferenceError"
try { JSON.parse("{oops}"); } catch (e) { console.log(e.name); } // "SyntaxError"

class ValidationError extends Error { constructor(m) { super(m); this.name = "ValidationError"; } }
try { throw new ValidationError("bad email"); }
catch (e) { console.log(e.name, e.message); } // ValidationError bad email
finally { console.log("finally always runs"); }
```

> [!TIP]
> Never write an empty `catch {}`. Either handle the error, log it with context, or rethrow — silently swallowing errors is the fastest way to make a bug unfindable.

### Q80. How do you debug JavaScript?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Debugging ka pehla rule: guess mat karo, **reproduce** karo. Jab tak error dobara nahi la sakte, fix sirf tukka hai.
`console.log` bura nahi hai, par behtar tools hain — `console.table` arrays of objects ke liye, `console.time` timing ke liye.
Asli power breakpoints me hai: DevTools Sources tab me line par click karo ya code me `debugger;` likh do — execution wahin rukta hai aur local variables live dikhte hain. Network tab "API toot gaya" vs "mera code toot gaya" ka farq turant clear kar deta hai.

**Interview Answer:**

> I start by reproducing the bug reliably and reducing it to the smallest failing case, then read the actual error message and stack trace instead of guessing.
> For inspection I use DevTools breakpoints or a `debugger` statement to pause and examine live scope, the Network tab to verify requests and responses, and console methods like `console.table` and `console.time`. Source maps let me debug the original source even when the code is bundled and minified.

**Diagram:**

```mermaid
flowchart TD
  A["reproduce reliably"] --> B["read error and stack trace"]
  B --> C["narrow to smallest failing case"]
  C --> D["breakpoint or debugger statement"]
  D --> E["inspect scope, then fix and add a regression test"]
```

**Code:**

```js
const items = [{ id: 1, price: 10 }, { id: 2, price: 20 }];
console.log({ items }); // { items: [ { id: 1, price: 10 }, { id: 2, price: 20 } ] }
console.table(items);   // renders a readable grid of rows and columns
console.time("calc");
const total = items.reduce((sum, i) => sum + i.price, 0);
console.timeEnd("calc"); // calc: 0.009ms
console.log(total);      // 30
// debugger;  <- drop this line anywhere to pause execution when DevTools is open
```

> [!TIP]
> `console.log({ user, cart })` instead of `console.log(user, cart)` is a small habit with a big payoff — the object shorthand prints the variable names alongside the values, so you never lose track of which log is which.

---

# Deep Practice Examples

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
