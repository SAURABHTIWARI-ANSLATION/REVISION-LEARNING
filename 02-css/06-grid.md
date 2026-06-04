# 06. CSS Grid

## 35. What is CSS Grid?

CSS Grid is a two-dimensional layout system. It controls rows and columns together.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

> [!TIP]
> Interview answer: Use Grid for page layouts and card grids where both rows and columns matter.

## 36. Difference between Flexbox and Grid?

| Feature | Flexbox | Grid |
| --- | --- | --- |
| Dimension | One-dimensional | Two-dimensional |
| Best for | Row OR column alignment | Rows AND columns layout |
| Content/layout | Content-driven | Layout-driven |
| Examples | Navbar, button group | Dashboard, gallery, page shell |

```css
/* Flex: one row */
.nav {
  display: flex;
  justify-content: space-between;
}

/* Grid: page layout */
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
}
```

## 37. What is `grid-template-columns`?

`grid-template-columns` defines the columns of a grid and their track sizes.

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
}
```

This creates:

- first column: `240px`
- second column: remaining space

## 38. What is the `fr` unit?

`fr` means a fraction of remaining available space in a grid container.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
}
```

Total = 3 fractions. First column gets 1 part, second gets 2 parts.

## 39. What are `auto-fit` and `auto-fill`?

Both are used with `repeat()` to create responsive grids.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1rem;
}
```

| Keyword | Behavior |
| --- | --- |
| `auto-fit` | Collapses empty tracks and stretches items |
| `auto-fill` | Keeps empty tracks/slots if space exists |

> [!TIP]
> For most responsive card grids, `auto-fit` with `minmax()` is the practical choice.

## 40. When should Grid be used instead of Flexbox?

Use Grid when:

- layout needs rows and columns
- items should align in a grid
- page shell has sidebar/header/content/footer
- you need precise track sizing
- card grid should auto-fit responsively

Use Flexbox when:

- only one axis matters
- distributing nav items
- centering one component
- button group/toolbar alignment

## Practical Grid Examples

### Responsive Cards

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
```

### Dashboard Shell

```css
.dashboard {
  min-height: 100vh;
  display: grid;
  grid-template:
    "sidebar header" auto
    "sidebar main" 1fr
    / 16rem 1fr;
}

.sidebar {
  grid-area: sidebar;
}

.header {
  grid-area: header;
}

.main {
  grid-area: main;
}
```

## Visual: Grid Mental Model

```mermaid
flowchart TD
  Grid["Grid container"] --> Columns["Columns: grid-template-columns"]
  Grid --> Rows["Rows: grid-template-rows"]
  Columns --> Tracks["Tracks"]
  Rows --> Tracks
  Tracks --> Cells["Cells"]
  Cells --> Areas["Grid areas"]
```

## Verified Sources

- [MDN CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN grid-template-columns](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/grid-template-columns)
- [MDN Basic concepts of grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Basic_concepts)

