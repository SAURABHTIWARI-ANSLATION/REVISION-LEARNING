# Top 20 Most Asked CSS Interview Questions

Use this file for final quick revision. Answers are short, practical, and interview-ready.

## 1. CSS Specificity

> [!TIP]
> Specificity is the weight browser uses to decide which matching CSS selector wins. ID selectors are stronger than classes, and classes are stronger than element selectors.

```css
#title {
  color: red;
}

.title {
  color: green;
}
```

ID wins.

## 2. Box Model

Every element is a box: content, padding, border, margin.

```text
Margin -> Border -> Padding -> Content
```

## 3. Margin vs Padding

Padding is inside the border and increases inner space. Margin is outside the border and separates elements.

## 4. Block vs Inline vs Inline-Block

Block starts new line and accepts width/height. Inline stays in text flow. Inline-block stays inline but accepts width/height.

## 5. Display None vs Visibility Hidden

`display: none` removes element from layout. `visibility: hidden` hides it but keeps layout space.

## 6. Relative vs Absolute

`relative` offsets element from its own position and keeps space. `absolute` removes element from flow and positions it relative to nearest positioned ancestor.

## 7. Fixed vs Sticky

`fixed` stays relative to viewport. `sticky` behaves normal until scroll threshold, then sticks.

## 8. z-index

`z-index` controls stacking order, but only inside the same stacking context.

> [!WARNING]
> z-index often fails because parent created a stacking context.

## 9. px vs em vs rem

`px` is fixed CSS pixel. `em` is relative to current/parent font size. `rem` is relative to root font size.

## 10. Flexbox

Flexbox is a one-dimensional layout model used to align and distribute items in a row or column.

```css
.row {
  display: flex;
  gap: 1rem;
}
```

## 11. justify-content vs align-items

`justify-content` works on main axis. `align-items` works on cross axis. Axis depends on `flex-direction`.

## 12. flex-grow / flex-shrink / flex-basis

`flex-basis` is starting size. `flex-grow` takes extra space. `flex-shrink` reduces size when space is limited.

```css
.card {
  flex: 1 1 240px;
}
```

## 13. CSS Grid

Grid is a two-dimensional layout system for rows and columns.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

## 14. Flexbox vs Grid

Flexbox is best for one axis. Grid is best for rows and columns together.

## 15. Media Queries

Media queries apply CSS based on viewport/device conditions.

```css
@media (min-width: 768px) {
  .cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

## 16. Mobile First Design

Write base CSS for mobile, then add larger-screen styles using `min-width`.

```css
.menu {
  display: none;
}

@media (min-width: 768px) {
  .menu {
    display: flex;
  }
}
```

## 17. Viewport Meta Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

It makes responsive layout work correctly on mobile.

## 18. Pseudo Classes vs Pseudo Elements

Pseudo class selects state, like `:hover`. Pseudo element selects/creates part, like `::before`.

## 19. CSS Variables

CSS variables store reusable values and work with cascade/inheritance.

```css
:root {
  --brand: #14532d;
}

.button {
  background: var(--brand);
}
```

## 20. BEM Methodology

BEM is a CSS naming convention: Block, Element, Modifier.

```css
.card {}
.card__title {}
.card--featured {}
```

## 30-Second Master Answer

> [!IMPORTANT]
> Good CSS is not random styling. It is predictable cascade, correct box model, responsive layout, reusable classes, and performance-conscious motion.

