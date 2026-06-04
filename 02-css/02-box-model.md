# 02. CSS Box Model

## 11. What is the CSS Box Model?

CSS box model describes how every element's rectangular box is built.

Layers from inside to outside:

1. Content
2. Padding
3. Border
4. Margin

```text
Margin
  Border
    Padding
      Content
```

```css
.card {
  width: 300px;
  padding: 24px;
  border: 2px solid #1f2937;
  margin: 16px;
}
```

> [!TIP]
> Interview answer: Box model explains element size and spacing. Most layout bugs come from misunderstanding padding, border, margin, and box-sizing.

## Visual: Box Model

```mermaid
flowchart TD
  M["Margin: outside spacing"] --> B["Border: visible edge"]
  B --> P["Padding: inner spacing"]
  P --> C["Content: text/image/input area"]
```

## 12. Difference between Margin and Padding?

| Property | Location | Affects background? | Use case |
| --- | --- | --- | --- |
| Padding | Inside border | Yes | Space between content and border |
| Margin | Outside border | No | Space between elements |

```css
.button {
  padding: 0.75rem 1rem;
  margin-bottom: 1rem;
}
```

> [!IMPORTANT]
> Padding increases clickable/visual area. Margin separates element from other elements.

## 13. Difference between Content-box and Border-box?

| Box sizing | `width` means | Total visible width |
| --- | --- | --- |
| `content-box` | Content width only | width + padding + border |
| `border-box` | Content + padding + border | exactly declared width |

```css
.contentBox {
  box-sizing: content-box;
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}

.borderBox {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}
```

`contentBox` visible width = `300 + 20 + 20 + 5 + 5 = 350px`.

`borderBox` visible width = `300px`.

## 14. What is `box-sizing: border-box`?

`box-sizing: border-box` makes `width` and `height` include content, padding, and border.

```css
html {
  box-sizing: border-box;
}

*,
*::before,
*::after {
  box-sizing: inherit;
}
```

> [!TIP]
> This is common in real projects because layout math becomes predictable.

## 15. How is the total width/height of an element calculated?

For `content-box`:

```text
visible width = width + left padding + right padding + left border + right border
space occupied = visible width + left margin + right margin
```

Example:

```css
.box {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

```text
visible width = 200 + 20 + 20 + 5 + 5 = 250px
space occupied = 250 + 10 + 10 = 270px
```

For `border-box`:

```text
visible width = declared width
content width = width - padding - border
space occupied = width + margin
```

## Common Box Model Bugs

- Setting `width: 100%` plus padding in `content-box` can overflow parent.
- Margins collapse vertically between block elements.
- Padding affects background area; margin does not.
- `box-sizing` does not include margin.

## Verified Sources

- [MDN Box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)
- [MDN box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)

