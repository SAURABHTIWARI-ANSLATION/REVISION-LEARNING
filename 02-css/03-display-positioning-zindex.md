# 03. Display, Positioning, and z-index

## 16. Difference between Block, Inline, and Inline-Block elements?

| Display type | New line | Width/height | Example use |
| --- | --- | --- | --- |
| `block` | Starts new line | Respects width/height | Sections, cards, paragraphs |
| `inline` | Stays in text flow | Width/height mostly ignored | Text links, spans |
| `inline-block` | Stays inline | Respects width/height | Badges, buttons, nav items |

```css
.badge {
  display: inline-block;
  width: 80px;
  padding: 4px 8px;
}
```

## 17. Difference between `display: none` and `visibility: hidden`?

| Property | Visible? | Space reserved? | Accessibility tree? |
| --- | --- | --- | --- |
| `display: none` | No | No | Usually removed |
| `visibility: hidden` | No | Yes | Hidden from visual display; space remains |

```css
.removed {
  display: none;
}

.invisible {
  visibility: hidden;
}
```

> [!TIP]
> Use `display: none` when layout should collapse. Use `visibility: hidden` when element space should remain.

## 18. What is the Position property in CSS?

`position` controls how an element is placed in the document.

Values:

- `static`
- `relative`
- `absolute`
- `fixed`
- `sticky`

```css
.box {
  position: relative;
  top: 10px;
  left: 20px;
}
```

## 19. Difference between Relative and Absolute positioning?

| Position | Flow | Offset relative to | Space kept? |
| --- | --- | --- | --- |
| `relative` | Stays in normal flow | Its own normal position | Yes |
| `absolute` | Removed from normal flow | Nearest positioned ancestor | No |

```css
.card {
  position: relative;
}

.badge {
  position: absolute;
  top: 8px;
  right: 8px;
}
```

> [!IMPORTANT]
> For absolute child, set parent `position: relative` when you want child positioned inside parent.

## 20. Difference between Fixed and Sticky positioning?

| Position | Behavior | Common use |
| --- | --- | --- |
| `fixed` | Stays fixed relative to viewport | Floating chat button, fixed header |
| `sticky` | Acts relative until scroll threshold, then sticks | Sticky section header, table header |

```css
.fixedHelp {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
}

.stickyHeader {
  position: sticky;
  top: 0;
}
```

> [!WARNING]
> `sticky` needs an offset like `top: 0`. It can fail if parent/ancestor overflow behavior creates an unexpected scroll container.

## 21. What is z-index?

`z-index` controls stacking order on the z-axis for positioned elements and items in certain layout contexts.

```css
.modal {
  position: fixed;
  z-index: 1000;
}
```

Higher `z-index` often appears above lower `z-index`, but only within the same stacking context.

## 22. Why does z-index sometimes not work?

Common reasons:

- Element is not positioned where required.
- Parent creates a stacking context.
- You are comparing elements in different stacking contexts.
- Parent has lower stacking order than sibling parent.
- `opacity`, `transform`, `filter`, `isolation`, `contain`, `position: fixed`, or `position: sticky` created a new stacking context.

```css
.parent {
  transform: translateZ(0);
}

.child {
  position: absolute;
  z-index: 9999;
}
```

Even with `9999`, child cannot escape parent stacking context.

## 54. Relative, Absolute, Fixed, and Sticky with examples

```css
.relative {
  position: relative;
  top: 10px;
}

.absolute {
  position: absolute;
  top: 0;
  right: 0;
}

.fixed {
  position: fixed;
  bottom: 16px;
  right: 16px;
}

.sticky {
  position: sticky;
  top: 0;
}
```

Mental model:

- `relative`: move from original place, space remains.
- `absolute`: place inside nearest positioned ancestor, space removed.
- `fixed`: place on viewport, space removed.
- `sticky`: normal flow until threshold, then sticks.

## Visual: Positioning Mental Model

```mermaid
flowchart TD
  S["static: normal flow"] --> R["relative: offset from own place"]
  R --> A["absolute: nearest positioned ancestor"]
  A --> F["fixed: viewport"]
  R --> T["sticky: relative then fixed-like inside scroll area"]
```

## Verified Sources

- [MDN display](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/display)
- [MDN position](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position)
- [MDN stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context)
- [MDN CSS flow layout](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Flow_layout)

