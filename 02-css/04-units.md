# 04. CSS Units

## 23. Difference between px, em, and rem?

| Unit | Relative to | Best use |
| --- | --- | --- |
| `px` | CSS pixel | Borders, exact icons, tiny details |
| `em` | Current element font size, or parent font size for `font-size` | Component-relative spacing |
| `rem` | Root element font size | Global spacing, font sizes |

```css
html {
  font-size: 16px;
}

.card {
  font-size: 1.25rem; /* 20px if root is 16px */
  padding: 1em;       /* 20px because current font-size is 20px */
  border: 1px solid black;
}
```

> [!WARNING]
> `em` can compound in nested elements. `rem` is more predictable for global sizing.

## 24. What is vw and vh?

`vw` and `vh` are viewport units.

| Unit | Meaning |
| --- | --- |
| `1vw` | 1% of viewport width |
| `1vh` | 1% of viewport height |

```css
.hero {
  min-height: 100vh;
  width: 100vw;
}
```

Use cases:

- full-screen sections
- responsive hero area
- viewport-relative typography with limits

```css
.title {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

## 25. When should rem be preferred over px?

Prefer `rem` when you want scalable, accessible, consistent sizing.

Good for:

- font sizes
- spacing system
- component padding
- layout gaps

```css
:root {
  font-size: 16px;
}

.stack {
  gap: 1rem;
  padding: 1.5rem;
}
```

> [!TIP]
> Use `rem` for design system scale, `px` for fine physical details like `1px` border.

## Practical Unit Strategy

| Need | Good unit |
| --- | --- |
| Border | `px` |
| Font size | `rem` |
| Button padding | `rem` or `em` |
| Icon size | `rem` or `px` |
| Full viewport section | `vh`, `svh`, `dvh` depending support/need |
| Responsive text | `clamp()` with `rem` and viewport unit |

## Visual: Unit Relationship

```mermaid
flowchart LR
  PX["px: fixed CSS pixel"] --> Detail["Best for fine details"]
  EM["em: current font size"] --> Component["Best for component-relative sizing"]
  REM["rem: root font size"] --> System["Best for global design scale"]
  VWVH["vw/vh: viewport"] --> Responsive["Best for viewport-based layout"]
```

## Verified Sources

- [MDN CSS values and units](https://developer.mozilla.org/docs/Web/CSS/CSS_Values_and_Units)
- [MDN CSS values and units learning guide](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units)

