# Answer Style Guide (internal)

Ye file batati hai ki repo ke saare detailed answers kis format me likhe jaate hain.
Har contributor (ya AI helper) isko follow kare taki poore repo ka tone consistent rahe.

## Language Rule

- Explanation = Hinglish (Roman script). Simple, baat-cheet wali Hindi.
- Interview Answer = pure professional English. Ye wahi line hai jo interview me bolni hai.
- Code comments = English.
- Never mix: explanation block me English-only paragraph mat likho, interview block me Hinglish mat likho.

## Per-Question Template

Har question exactly is shape me likha jaata hai:

````markdown
### Q7. What is the difference between `async` and `defer`?

**Tags:** `Must Know` · `Practical`

**Samjho (Hinglish):**

Normal `<script>` HTML parsing ko rok deta hai...
(3-6 lines. Ek real-life analogy ya "kyun banaya gaya" wali baat zaroor ho.)

**Interview Answer:**

> `defer` downloads the script in parallel and executes it after HTML parsing completes,
> in document order. `async` also downloads in parallel but executes as soon as the
> download finishes, which can interrupt parsing and run out of order.

**Diagram:**

```mermaid
flowchart LR
  A["HTML parse start"] --> B["script found"]
```

**Code:**

```js
// output comment har important line pe
console.log(1); // 1
```

> [!WARNING]
> **Trap:** Interviewer poochta hai "dono me se kaunsa default hai?" — neither.
> Plain `<script>` is blocking.
````

## Section Rules

| Section | Required? | Rule |
| --- | --- | --- |
| `### Qn. Question` | Always | Number never repeats, never skips |
| `**Tags:**` | Always | Pick from tag list below |
| `**Samjho (Hinglish):**` | Always | 3-6 lines, conversational |
| `**Interview Answer:**` | Always | Blockquote, 2-4 sentences, speakable |
| `**Diagram:**` | When it helps | Flow, hierarchy, timeline, comparison → yes. Simple definition → skip |
| `**Code:**` | Almost always | Runnable, with `// output` comments |
| Callout (`NOTE`/`TIP`/`IMPORTANT`/`WARNING`) | Always | Close with a trap, follow-up, or must-remember |

## Tags

| Tag | Meaning |
| --- | --- |
| `Must Know` | Har interview me chance high hai |
| `Practical` | Daily coding me direct use hota hai |
| `Tricky` | Interviewer trap question puchh sakta hai |
| `Advanced` | Senior / deep-dive rounds ke liye |

## Diagram Rules

Mermaid GitHub par render hota hai, isliye default yahi hai.

1. Har node label ko double quotes me rakho: `A["Call Stack"]`.
   Bina quotes ke `()`, `[]`, `{}`, `:` ya `-` label todh dete hain.
2. Allowed diagram types: `flowchart`, `sequenceDiagram`, `graph TD/LR`, `stateDiagram-v2`, `classDiagram`.
3. Diagram chhota rakho — 4 to 9 nodes. 15-node diagram revision me kaam nahi aata.
4. Diagram ke baad ek line likho jo diagram ko padhna sikhaye (agar obvious na ho).
5. Jahan diagram fit nahi baithta wahan comparison table use karo, diagram forcefully mat daalo.

Correct:

```mermaid
flowchart TD
  A["Call Stack"] --> B["Web API"]
  B --> C["Callback Queue"]
  C --> D["Event Loop"]
  D --> A
```

Wrong (breaks on GitHub):

```
flowchart TD
  A[Call Stack (main thread)] --> B[Web API]
```

## Callout Meanings

> [!NOTE]
> Core concept / foundation point.

> [!TIP]
> Ye line interview me bolne layak hai.

> [!IMPORTANT]
> Must remember. Follow-up question yahin se aata hai.

> [!WARNING]
> Common mistake ya trap.

## Length Target

- Basic question: 25-40 lines
- Intermediate question: 35-55 lines
- Advanced question: 40-70 lines

Zyada lamba likhne se revision slow hota hai. Har line ka kaam hona chahiye.

## Accuracy Policy

- Behavior claims MDN / ECMAScript spec / WHATWG / React docs se match karni chahiye.
- Output comments (`// 1`, `// undefined`) actually correct hone chahiye — guess mat karo.
- Version-specific baat ho to version likho (e.g. "React 18+", "ES2020").
