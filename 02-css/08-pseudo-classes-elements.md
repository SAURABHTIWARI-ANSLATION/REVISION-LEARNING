# 08. Pseudo Classes and Pseudo Elements

## 46. Difference between Pseudo Class and Pseudo Element?

| Concept | Syntax | Meaning |
| --- | --- | --- |
| Pseudo class | `:hover` | Selects element in a state/condition |
| Pseudo element | `::before` | Styles a specific part or generated part of an element |

```css
a:hover {
  color: tomato;
}

p::first-line {
  font-weight: 700;
}
```

> [!TIP]
> Pseudo class = state. Pseudo element = part of element.

## 47. What is `:hover`?

`:hover` applies style when pointer is over an element.

```css
.button:hover {
  background: #14532d;
  color: white;
}
```

> [!IMPORTANT]
> Do not rely only on hover. Touch devices may not have hover. Add focus styles too.

```css
.button:hover,
.button:focus-visible {
  outline: 3px solid #f59e0b;
}
```

## 48. What is `:nth-child()`?

`:nth-child()` selects elements based on their position among siblings.

```css
li:nth-child(odd) {
  background: #f3f4f6;
}

li:nth-child(3) {
  font-weight: 700;
}

li:nth-child(3n) {
  color: teal;
}
```

Use cases:

- zebra striping
- selecting every third card
- styling first few items

## 49. Difference between `::before` and `::after`?

Both create pseudo-elements using CSS.

| Pseudo element | Position |
| --- | --- |
| `::before` | First child of selected element |
| `::after` | Last child of selected element |

```css
.required::after {
  content: " *";
  color: crimson;
}

.quote::before {
  content: open-quote;
}

.quote::after {
  content: close-quote;
}
```

> [!WARNING]
> `::before` and `::after` usually need the `content` property to render.

## 50. What are common use cases of pseudo-elements?

Common use cases:

- decorative icons
- badges
- required field asterisk
- custom underline
- quotes
- overlay layer
- clearfix in older layouts
- styling first line/first letter

```css
.card {
  position: relative;
}

.card::before {
  content: "";
  position: absolute;
  inset: 0;
  border: 2px solid #22c55e;
  pointer-events: none;
}
```

## Visual: Pseudo Selector Model

```mermaid
flowchart LR
  Element[".button"] --> State[":hover, :focus-visible"]
  Element --> Part["::before, ::after"]
  State --> StyleState["Style element in state"]
  Part --> StylePart["Style generated/specific part"]
```

## Verified Sources

- [MDN Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes)
- [MDN Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-elements)

