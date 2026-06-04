# 05. Flexbox

## 26. What is Flexbox?

Flexbox is a one-dimensional CSS layout model. It lays out items in one direction at a time: row or column.

```css
.nav {
  display: flex;
  gap: 1rem;
  align-items: center;
  justify-content: space-between;
}
```

> [!TIP]
> Interview answer: Flexbox is best for distributing and aligning items along one axis, like navbars, rows, centered cards, and flexible component layouts.

## 27. Difference between Main Axis and Cross Axis?

Main axis is the direction flex items flow. Cross axis is perpendicular to main axis.

```css
.row {
  display: flex;
  flex-direction: row; /* main axis = horizontal */
}

.column {
  display: flex;
  flex-direction: column; /* main axis = vertical */
}
```

```mermaid
flowchart LR
  A["flex-direction: row"] --> B["main axis: left to right"]
  A --> C["cross axis: top to bottom"]
  D["flex-direction: column"] --> E["main axis: top to bottom"]
  D --> F["cross axis: left to right"]
```

## 28. What is `justify-content`?

`justify-content` aligns/distributes items along the main axis.

```css
.toolbar {
  display: flex;
  justify-content: space-between;
}
```

Common values:

- `flex-start`
- `center`
- `flex-end`
- `space-between`
- `space-around`
- `space-evenly`

## 29. What is `align-items`?

`align-items` aligns items along the cross axis.

```css
.toolbar {
  display: flex;
  align-items: center;
}
```

Common values:

- `stretch`
- `flex-start`
- `center`
- `flex-end`
- `baseline`

## 30. Difference between `justify-content` and `align-items`?

| Property | Axis | Think |
| --- | --- | --- |
| `justify-content` | Main axis | left/right in row |
| `align-items` | Cross axis | top/bottom in row |

For `flex-direction: row`:

```css
.center {
  display: flex;
  justify-content: center; /* horizontal */
  align-items: center;     /* vertical */
}
```

For `flex-direction: column`, axes swap.

> [!IMPORTANT]
> Axis depends on `flex-direction`; do not memorize only horizontal/vertical.

## 31. What is `flex-grow`?

`flex-grow` decides how flex item consumes extra available space.

```css
.item {
  flex-grow: 1;
}

.featured {
  flex-grow: 2;
}
```

If available space exists, item with `2` grows twice the share of item with `1`.

## 32. What is `flex-shrink`?

`flex-shrink` decides how item shrinks when there is not enough space.

```css
.item {
  flex-shrink: 1;
}

.logo {
  flex-shrink: 0;
}
```

Use `flex-shrink: 0` when item should not compress, like logo or fixed button.

## 33. What is `flex-basis`?

`flex-basis` is the starting size of a flex item before grow/shrink happens.

```css
.card {
  flex: 1 1 240px;
}
```

This means:

```text
flex-grow: 1
flex-shrink: 1
flex-basis: 240px
```

## 34. What is `flex-wrap`?

`flex-wrap` controls whether items stay in one line or wrap onto multiple lines.

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.card {
  flex: 1 1 240px;
}
```

## Practical Flexbox Examples

### Center a card

```css
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### Responsive card row

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.cards > * {
  flex: 1 1 18rem;
}
```

## Visual: Flex Axes

```mermaid
flowchart TD
  C["Flex container"] --> D["display: flex"]
  D --> R["row: main axis horizontal"]
  D --> Col["column: main axis vertical"]
  R --> JC["justify-content moves along row"]
  R --> AI["align-items moves across row"]
  Col --> JC2["justify-content moves vertical"]
  Col --> AI2["align-items moves horizontal"]
```

## Verified Sources

- [MDN Basic concepts of flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts)
- [MDN Flexbox learning guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox)

