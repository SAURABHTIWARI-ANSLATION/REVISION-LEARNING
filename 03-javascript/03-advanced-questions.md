# JavaScript Advanced Questions - Q161 to Q230

> Focus: Senior frontend depth. Yahan interviewer sirf syntax nahi, runtime behavior, performance, security, and trade-offs check karta hai.

## Advanced Question Bank

| No | Question | Interview Answer | Example / Remember |
| --- | --- | --- | --- |
| 161 | What happens inside a JS engine? | Engine parses code, creates internal representation, compiles/optimizes, executes, and manages memory. | V8, SpiderMonkey, JavaScriptCore. |
| 162 | What is V8? | V8 is Google's JavaScript engine used in Chrome and Node.js. | Browser and Node runtime behavior still differs by APIs. |
| 163 | What is JIT compilation? | Just-In-Time compilation optimizes code during runtime based on execution patterns. | Hot code paths may get optimized. |
| 164 | What is garbage collection? | Garbage collection automatically frees memory that is no longer reachable. | JS memory is managed, not manually freed. |
| 165 | What is mark-and-sweep? | GC marks reachable objects from roots, then sweeps unreachable objects. | Unreachable means no active reference path. |
| 166 | Browser event loop vs Node event loop? | Both schedule async work, but browser focuses on tasks, microtasks, rendering. Node has phases like timers, poll, check. | Node has `process.nextTick`. |
| 167 | What is `process.nextTick`? | Node-specific queue that runs before promise microtasks in many Node scheduling cases. | Do not confuse with browser microtasks. |
| 168 | What is a promise job queue? | Promise reactions are scheduled as microtasks/jobs after current call stack finishes. | `.then` runs after sync code. |
| 169 | Can microtasks block rendering? | Yes. Too many microtasks can delay next task and rendering. | Avoid infinite promise chains. |
| 170 | What is task starvation? | Starvation happens when one queue keeps running so other work gets delayed. | Endless microtasks can starve UI updates. |
| 171 | What are `this` binding rules? | `this` depends on call-site: new binding, explicit binding, implicit method binding, default binding, arrow lexical binding. | Call-site matters more than definition site, except arrows. |
| 172 | What is `new` binding? | With `new`, JS creates a new object, links prototype, binds `this`, and returns object unless constructor returns another object. | `new User("A")` |
| 173 | How does class inheritance work internally? | JS classes use prototype-based inheritance behind syntax. Methods live on prototypes. | `class` is not classical inheritance like Java. |
| 174 | `prototype` vs `__proto__`? | `prototype` is property on functions used for instances. `__proto__` is legacy accessor to an object's prototype. | Prefer `Object.getPrototypeOf`. |
| 175 | What is `Object.create`? | It creates a new object with a specified prototype. | `const obj = Object.create(parent)` |
| 176 | What are mixins? | Mixins copy or compose behavior into objects/classes without strict inheritance hierarchy. | Useful for reusable capabilities. |
| 177 | Composition vs inheritance? | Composition builds behavior by combining smaller functions/objects. Inheritance builds an is-a relationship. | Prefer composition when hierarchy is weak. |
| 178 | What is currying? | Currying transforms a function with multiple arguments into nested single-argument functions. | `sum(1)(2)(3)` |
| 179 | What is partial application? | Partial application pre-fills some arguments and returns a function for remaining arguments. | `const add10 = add.bind(null, 10)` |
| 180 | What is memoization? | Memoization caches function results for same inputs to avoid repeated work. | Good for expensive pure functions. |
| 181 | What is recursion? | Recursion is when a function calls itself until a base condition is reached. | Tree traversal, factorial. |
| 182 | What is tail call optimization? | Tail call optimization can reuse stack frame for tail-position calls, but broad engine support is limited. | Do not rely on it in normal frontend code. |
| 183 | Closure issue in loops? | Using `var` in loops can share one binding. `let` creates a new binding per iteration. | Classic `setTimeout` loop question. |
| 184 | What are module live bindings? | Imported bindings are live views of exported values, not copied snapshots. | If export changes, importer observes update. |
| 185 | What is dynamic import? | `import()` loads a module asynchronously and returns a promise. | Useful for code splitting. |
| 186 | What is top-level await? | Top-level await allows `await` directly in modules, pausing module evaluation. | Can affect dependency loading order. |
| 187 | What are import maps? | Import maps let browsers map module specifiers to URLs. | Useful for bare import names in browser. |
| 188 | What are async iterators? | Async iterators produce values over time using promises. | Used with `for await...of`. |
| 189 | What is `for await...of`? | It loops over async iterable values sequentially. | Streams and paginated APIs. |
| 190 | What are streams? | Streams process data chunk-by-chunk instead of loading everything at once. | Fetch response body can be a stream. |
| 191 | What are service workers? | Service workers run in background and can intercept network requests for caching/offline behavior. | Basis of PWAs. |
| 192 | What are Web Components? | Web Components are browser-native custom elements with encapsulated behavior and optional shadow DOM. | `customElements.define`. |
| 193 | What is Shadow DOM? | Shadow DOM provides encapsulated DOM and styles for components. | Events can cross boundary with rules. |
| 194 | Why is event delegation performant? | It reduces number of listeners and handles dynamic children through bubbling. | Good for large lists. |
| 195 | What is Virtual DOM? | Virtual DOM is an in-memory UI representation used by libraries to calculate efficient DOM updates. | React concept, not browser API. |
| 196 | What is hydration? | Hydration attaches client-side JS behavior to server-rendered HTML. | Used in SSR frameworks. |
| 197 | CSR vs SSR vs SPA? | CSR renders mostly in browser, SSR renders HTML on server, SPA updates views without full reload. | Each has SEO and performance trade-offs. |
| 198 | What is XSS? | Cross-Site Scripting injects malicious script into pages. | Avoid unsafe `innerHTML` with user data. |
| 199 | CSRF and fetch credentials? | CSRF tricks authenticated users into unwanted requests. `fetch` credentials controls cookie sending. | SameSite cookies help reduce risk. |
| 200 | What is prototype pollution? | Prototype pollution modifies shared prototypes through unsafe object merging or key handling. | Dangerous keys: `__proto__`, `constructor`. |
| 201 | Why is `eval` risky? | `eval` executes strings as code, causing security and performance problems. | Avoid for user input. |
| 202 | What is JSON injection risk? | Unsafe JSON/string insertion into HTML or scripts can allow parsing or script injection issues. | Escape data and use safe transport. |
| 203 | What is CSP? | Content Security Policy restricts which scripts/resources can run or load. | Helps reduce XSS impact. |
| 204 | What is sanitization? | Sanitization removes or neutralizes unsafe HTML/script content. | Use trusted libraries for rich HTML. |
| 205 | What are secure cookie flags? | `HttpOnly`, `Secure`, and `SameSite` reduce script access, plaintext transport, and CSRF risk. | Set from server side. |
| 206 | How do you measure JS performance? | Use browser Performance panel, Performance API, Lighthouse, and real user metrics. | Measure before optimizing. |
| 207 | What is Performance API? | It provides timing and measurement APIs in browser. | `performance.mark`, `performance.measure`. |
| 208 | What is `requestAnimationFrame`? | It schedules visual updates before next browser repaint. | Use for animations. |
| 209 | What is `requestIdleCallback`? | It schedules low-priority work when browser is idle, where supported. | Avoid critical logic dependency. |
| 210 | What are long tasks? | Long tasks block main thread for noticeable time and hurt responsiveness. | Split work into chunks or worker. |
| 211 | How do you find memory leaks? | Use DevTools memory snapshots, allocation timelines, and check detached DOM/listeners/timers. | Reproduce, snapshot, compare. |
| 212 | WeakRef and FinalizationRegistry? | They allow weak references and cleanup callbacks, but should be used rarely and carefully. | GC timing is not deterministic. |
| 213 | What is Intl API? | Intl provides locale-aware formatting for dates, numbers, lists, and plural rules. | `new Intl.NumberFormat("en-IN")` |
| 214 | Date API limitations? | Date is mutable, timezone handling is tricky, and parsing can be inconsistent. Use libraries or newer platform APIs carefully. | Store timestamps/ISO when possible. |
| 215 | BigInt precision use case? | BigInt handles huge integers exactly, unlike Number beyond safe integer range. | Do not mix BigInt and Number directly. |
| 216 | Symbols for metaprogramming? | Symbols can define special behavior like iteration using well-known symbols. | `Symbol.iterator` |
| 217 | What is Proxy? | Proxy wraps an object and intercepts operations like get, set, delete, and function apply. | Used in reactivity systems. |
| 218 | What is Reflect? | Reflect provides methods matching internal object operations, often used with Proxy traps. | `Reflect.get(target, key)` |
| 219 | What are decorators? | Decorators are a TC39 feature for modifying classes and class elements. Use only if toolchain supports the relevant proposal/version. | Common in frameworks, but check support. |
| 220 | What are circular module dependencies? | Two modules import each other. ESM can handle some cycles through live bindings, but initialization order can be tricky. | Avoid cycles in architecture. |
| 221 | What are async race conditions? | Race conditions happen when async operations complete in unexpected order and overwrite newer state. | Search request stale result issue. |
| 222 | How do you cancel async work? | Use AbortController for supported APIs, ignore stale results, or design cleanup flows. | Abort fetch on input change. |
| 223 | What is concurrency limiting? | It limits number of async operations running at same time to protect browser/server. | Run 5 uploads at once, not 500. |
| 224 | How to avoid blocking main thread? | Split work, use Web Workers, reduce sync loops, and avoid heavy DOM operations. | Keep UI responsive. |
| 225 | What is WebAssembly interop? | JS can load and call WebAssembly modules for performance-sensitive code. | Useful for codecs, games, heavy compute. |
| 226 | What is WebSocket? | WebSocket provides persistent two-way communication between browser and server. | Chat, live dashboards. |
| 227 | What is BroadcastChannel? | BroadcastChannel lets same-origin tabs/windows communicate. | Sync logout across tabs. |
| 228 | What is IndexedDB? | IndexedDB is browser database for large structured client-side data. | Offline apps, caches, drafts. |
| 229 | What is structured clone algorithm? | Browser algorithm copies complex data for APIs like postMessage, IndexedDB, and structuredClone. | Functions and DOM nodes are not generally cloneable. |
| 230 | What are common JS design patterns? | Module, factory, observer, pub-sub, strategy, and adapter patterns help organize code. | Use patterns to solve real complexity, not for decoration. |

## Deep Example 1 - Event Loop Order

```js
console.log("A");

setTimeout(() => {
  console.log("B - task");
}, 0);

Promise.resolve().then(() => {
  console.log("C - microtask");
});

console.log("D");

// Output:
// A
// D
// C - microtask
// B - task
```

> [!IMPORTANT]
> Current call stack complete hota hai, then microtasks run hoti hain, then next task. Promise callback timer se pehle run karega.

## Deep Example 2 - Avoid Async Race Condition

```js
let latestRequestId = 0;

async function searchUsers(query) {
  const requestId = latestRequestId + 1;
  latestRequestId = requestId;

  const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
  const users = await response.json();

  if (requestId !== latestRequestId) {
    return;
  }

  renderUsers(users);
}
```

> [!TIP]
> Agar user fast typing kare, old request baad me complete ho sakti hai. Request id check stale response ko UI overwrite karne se rokta hai.

## Deep Example 3 - Proxy And Reflect

```js
const state = { count: 0 };

const reactiveState = new Proxy(state, {
  get(target, key, receiver) {
    console.log("read", key);
    return Reflect.get(target, key, receiver);
  },
  set(target, key, value, receiver) {
    console.log("write", key, value);
    return Reflect.set(target, key, value, receiver);
  },
});

reactiveState.count += 1;
```

> [!IMPORTANT]
> Proxy object operations intercept karta hai. Modern reactivity systems similar idea use kar sakte hain, though production frameworks ka implementation much deeper hota hai.

## Deep Example 4 - Safer DOM Output

```js
const comment = document.querySelector("#comment");
const userInput = "<img src=x onerror=alert(1)>";

comment.textContent = userInput; // safe as text
// comment.innerHTML = userInput; // risky with untrusted content
```

> [!WARNING]
> User-provided content ko `innerHTML` me directly mat daalo. XSS frontend security ka top interview topic hai.

## Deep Example 5 - Performance Marks

```js
performance.mark("render-start");

renderDashboard();

performance.mark("render-end");
performance.measure("dashboard-render", "render-start", "render-end");

console.log(performance.getEntriesByName("dashboard-render"));
```

> [!TIP]
> Performance optimize karne se pehle measure karo. Guess-based optimization kabhi-kabhi wrong bottleneck solve karti hai.
