# JavaScript Visual Cheatsheets

> Use this file when concept samajh aa raha hai but picture clear nahi ho rahi. Diagrams interview me explanation ko simple bana dete hain.

## 1. Execution Context And Call Stack

```mermaid
graph TD
  A["Global Execution Context"] --> B["sayHello() called"]
  B --> C["Function Execution Context"]
  C --> D["Return value"]
  D --> E["Function context popped"]
  E --> F["Back to global context"]

  style A fill:#d8f5d0,stroke:#2d6a4f
  style C fill:#d7e8ff,stroke:#1d4ed8
  style E fill:#fff3bf,stroke:#b7791f
```

```js
function sayHello(name) {
  return `Hello ${name}`;
}

const message = sayHello("Saurabh");
console.log(message);
```

Interview line:

> Function call hota hai to call stack me push hota hai. Function return hota hai to stack se pop hota hai.

## 2. Scope And Closure

```mermaid
graph LR
  A["createCounter() scope"] --> B["count = 0"]
  A --> C["increment() function"]
  C --> D["Closure remembers count"]
  D --> E["counter() updates same count"]

  style A fill:#d8f5d0,stroke:#2d6a4f
  style D fill:#fff3bf,stroke:#b7791f
```

```js
function createCounter() {
  let count = 0;

  return function increment() {
    count += 1;
    return count;
  };
}

const counter = createCounter();
counter(); // 1
counter(); // 2
```

Interview line:

> Closure inner function ko outer variables ka memory access deta hai, even after outer function finished.

## 3. Event Loop: Task Vs Microtask

```mermaid
flowchart TD
  A["Call Stack runs sync code"] --> B["Stack empty"]
  B --> C["Run all Microtasks"]
  C --> D["Render update if needed"]
  D --> E["Run next Task"]
  E --> A

  M["Microtask Queue: Promise.then, queueMicrotask"] --> C
  T["Task Queue: setTimeout, click, network events"] --> E

  style A fill:#d7e8ff,stroke:#1d4ed8
  style C fill:#fff3bf,stroke:#b7791f
  style E fill:#ffd6d6,stroke:#b91c1c
```

```js
console.log("sync 1");

setTimeout(() => console.log("task"), 0);
Promise.resolve().then(() => console.log("microtask"));

console.log("sync 2");

// sync 1
// sync 2
// microtask
// task
```

Interview line:

> Promise microtasks current stack ke baad and timer task se pehle run hoti hain.

## 4. Prototype Chain

```mermaid
graph TD
  A["user object"] --> B["User.prototype"]
  B --> C["Object.prototype"]
  C --> D["null"]

  A -. "name found here" .-> A
  A -. "sayHi not found, search prototype" .-> B

  style A fill:#d8f5d0,stroke:#2d6a4f
  style B fill:#d7e8ff,stroke:#1d4ed8
  style C fill:#fff3bf,stroke:#b7791f
```

```js
function User(name) {
  this.name = name;
}

User.prototype.sayHi = function () {
  return `Hi ${this.name}`;
};

const user = new User("Saurabh");
console.log(user.sayHi());
```

Interview line:

> Property object par nahi milti to JS prototype chain me search karta hai.

## 5. `this` Binding Decision

```mermaid
flowchart TD
  A["Function called?"] --> B{"Called with new?"}
  B -->|Yes| C["this = new object"]
  B -->|No| D{"call/apply/bind used?"}
  D -->|Yes| E["this = explicitly provided object"]
  D -->|No| F{"Called as obj.method()?"}
  F -->|Yes| G["this = object before dot"]
  F -->|No| H{"Arrow function?"}
  H -->|Yes| I["this = outer lexical this"]
  H -->|No| J["default binding: strict undefined, otherwise global object"]

  style C fill:#d8f5d0,stroke:#2d6a4f
  style E fill:#d7e8ff,stroke:#1d4ed8
  style G fill:#fff3bf,stroke:#b7791f
  style I fill:#ffd6d6,stroke:#b91c1c
```

```js
const user = {
  name: "Saurabh",
  greet() {
    return this.name;
  },
};

console.log(user.greet()); // this = user
```

Interview line:

> `this` ko function kaha define hua hai se zyada, function kaise call hua hai decide karta hai. Arrow function exception hai.

## 6. Promise Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Fulfilled: resolve(value)
  Pending --> Rejected: reject(error)
  Fulfilled --> Settled
  Rejected --> Settled
  Settled --> [*]
```

```js
const promise = new Promise((resolve, reject) => {
  const ok = true;
  if (ok) resolve("Done");
  else reject(new Error("Failed"));
});

promise
  .then((value) => console.log(value))
  .catch((error) => console.error(error.message));
```

Interview line:

> Promise once settled ho jaye to fulfilled/rejected state change nahi hoti.

## 7. Memory And Garbage Collection

```mermaid
graph TD
  A["Roots: global variables, stack variables"] --> B["Reachable object"]
  B --> C["Nested reachable object"]
  D["Unreachable object"] --> E["Eligible for garbage collection"]

  style A fill:#d8f5d0,stroke:#2d6a4f
  style D fill:#ffd6d6,stroke:#b91c1c
  style E fill:#fff3bf,stroke:#b7791f
```

```js
let user = { name: "Saurabh" };
user = null; // old object can be collected if no other references exist
```

Interview line:

> JS garbage collector reachable objects ko keep karta hai. Jo object roots se reachable nahi hai, wo collect ho sakta hai.

## 8. DOM Event Flow

```mermaid
sequenceDiagram
  participant Window
  participant Document
  participant Parent
  participant Button

  Window->>Document: Capturing phase
  Document->>Parent: Capturing phase
  Parent->>Button: Target reached
  Button->>Parent: Bubbling phase
  Parent->>Document: Bubbling phase
  Document->>Window: Bubbling phase
```

```js
document.querySelector("#parent").addEventListener("click", (event) => {
  if (event.target.matches("button")) {
    console.log("button clicked");
  }
});
```

Interview line:

> Event delegation bubbling ka practical use hai. Parent listener child clicks handle karta hai.

## 9. Async Fetch With Cancellation

```mermaid
flowchart TD
  A["User types search"] --> B["Create AbortController"]
  B --> C["Start fetch with signal"]
  A --> D["User types again"]
  D --> E["Abort old request"]
  E --> F["Start latest request"]
  F --> G["Render latest result"]

  style E fill:#ffd6d6,stroke:#b91c1c
  style G fill:#d8f5d0,stroke:#2d6a4f
```

```js
let controller;

async function search(query) {
  controller?.abort();
  controller = new AbortController();

  const response = await fetch(`/api/search?q=${query}`, {
    signal: controller.signal,
  });

  return response.json();
}
```

Interview line:

> Search/autocomplete me old request cancel karna stale UI and wasted network dono reduce karta hai.

## 10. Module Loading

```mermaid
graph TD
  A["main.js"] --> B["user.js"]
  A --> C["api.js"]
  C --> D["config.js"]
  B --> D

  style A fill:#d8f5d0,stroke:#2d6a4f
  style D fill:#fff3bf,stroke:#b7791f
```

```js
// api.js
export async function getUsers() {
  const response = await fetch("/api/users");
  return response.json();
}

// main.js
import { getUsers } from "./api.js";
```

Interview line:

> ES modules static structure dete hain, isliye bundlers tree shaking and dependency analysis kar sakte hain.

## 11. Rendering Performance

```mermaid
flowchart LR
  A["JS changes DOM"] --> B["Style calculation"]
  B --> C["Layout"]
  C --> D["Paint"]
  D --> E["Composite"]

  style C fill:#fff3bf,stroke:#b7791f
  style D fill:#d7e8ff,stroke:#1d4ed8
```

```js
const fragment = document.createDocumentFragment();

for (const item of items) {
  const li = document.createElement("li");
  li.textContent = item.name;
  fragment.append(li);
}

list.append(fragment);
```

Interview line:

> Repeated DOM writes expensive ho sakte hain. Batch updates layout/repaint cost reduce karte hain.

## 12. Array Transformation Flow

```mermaid
graph LR
  A["Raw users"] --> B["filter active"]
  B --> C["map names"]
  C --> D["sort names"]
  D --> E["render list"]

  style A fill:#d7e8ff,stroke:#1d4ed8
  style E fill:#d8f5d0,stroke:#2d6a4f
```

```js
const names = users
  .filter((user) => user.active)
  .map((user) => user.name)
  .sort();
```

Interview line:

> `filter`, `map`, `reduce` declarative array methods hain. Inka use tab karo jab transformation clear ho.
