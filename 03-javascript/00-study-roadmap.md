# JavaScript Study Roadmap

## Phase 1 - Basics Clear Karo

**Target:** Syntax, values, variables, functions, arrays, objects, DOM basics.

Read:

- [01-basic-questions.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/03-javascript/01-basic-questions.md)
- [04-visual-cheatsheets.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/03-javascript/04-visual-cheatsheets.md#1-execution-context-and-call-stack)

Practice:

```js
const user = { name: "Saurabh", skills: ["HTML", "CSS", "JS"] };

const result = user.skills
  .map((skill) => skill.toLowerCase())
  .filter((skill) => skill !== "css");

console.log(result);
```

Interview line:

> JavaScript is a high-level, single-threaded language used to make web pages interactive. Modern JS also runs on servers through runtimes like Node.js.

## Phase 2 - Intermediate Concepts

**Target:** Closures, this, prototypes, promises, event loop, modules, DOM events.

Read:

- [02-intermediate-questions.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/03-javascript/02-intermediate-questions.md)
- [04-visual-cheatsheets.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/03-javascript/04-visual-cheatsheets.md#3-event-loop-task-vs-microtask)

Practice:

```js
function createCounter() {
  let count = 0;

  return function increment() {
    count += 1;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

Interview line:

> Closure means inner function apne outer lexical scope ke variables ko remember karta hai, even after outer function has finished.

## Phase 3 - Advanced Depth

**Target:** Engine model, garbage collection, async queues, security, performance, advanced objects, browser APIs.

Read:

- [03-advanced-questions.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/03-javascript/03-advanced-questions.md)
- [04-visual-cheatsheets.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/03-javascript/04-visual-cheatsheets.md#7-memory-and-garbage-collection)

Practice:

```js
const cache = new Map();

function memoize(fn) {
  return function memoized(value) {
    if (cache.has(value)) return cache.get(value);

    const result = fn(value);
    cache.set(value, result);
    return result;
  };
}

const square = memoize((n) => n * n);
console.log(square(8)); // calculated
console.log(square(8)); // cached
```

Interview line:

> JavaScript performance mostly depends on reducing unnecessary DOM work, avoiding long main-thread tasks, controlling memory references, and using async APIs correctly.

## 7-Day Revision Plan

| Day | Focus | Output |
| --- | --- | --- |
| Day 1 | Variables, types, operators | Explain `let`, `const`, `typeof`, coercion |
| Day 2 | Functions, scope, hoisting | Explain closure with example |
| Day 3 | Arrays, objects, copy | Explain shallow vs deep copy |
| Day 4 | DOM and events | Build small form interaction |
| Day 5 | Promises and async/await | Explain event loop |
| Day 6 | Prototypes, classes, modules | Explain prototype chain |
| Day 7 | Advanced + top-50 | Mock interview answers |
