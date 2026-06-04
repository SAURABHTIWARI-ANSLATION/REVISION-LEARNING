# 10. CSS Visual Cheatsheets

This file is for quick graphical revision. Interview se pehle diagrams dekh lo; concepts instantly yaad aa jayenge.

## CSS Cascade

```mermaid
flowchart TD
  A["CSS declarations match element"] --> B["Importance and origin"]
  B --> C["Cascade layer"]
  C --> D["Specificity"]
  D --> E["Scoping proximity"]
  E --> F["Source order"]
  F --> G["Final computed value"]
```

## Specificity Weight

```mermaid
flowchart LR
  A["Inline style"] --> B["ID selectors"]
  B --> C["Classes, attributes, pseudo-classes"]
  C --> D["Elements, pseudo-elements"]
  D --> E["Source order if tie"]
```

Example:

```text
#app .card:hover h2
ID: 1
Class/attribute/pseudo-class: 2
Type/pseudo-element: 1
Score: 1-2-1
```

## Box Model

```mermaid
flowchart TD
  M["Margin: outside gap"] --> B["Border: visible boundary"]
  B --> P["Padding: inner gap"]
  P --> C["Content: actual text/media"]
```

Calculation:

```text
content-box visible width = width + padding left/right + border left/right
border-box visible width = declared width
margin is outside visible box
```

## Display Types

```mermaid
flowchart LR
  Block["block"] --> B1["new line"]
  Block --> B2["width/height works"]
  Inline["inline"] --> I1["same line"]
  Inline --> I2["content width"]
  InlineBlock["inline-block"] --> IB1["same line"]
  InlineBlock --> IB2["width/height works"]
```

## Positioning

```mermaid
flowchart TD
  Static["static: normal flow"] --> Relative["relative: keeps space, offset from self"]
  Relative --> Absolute["absolute child: nearest positioned ancestor"]
  Static --> Fixed["fixed: viewport"]
  Static --> Sticky["sticky: relative until threshold, then stuck"]
```

## z-index and Stacking Context

```mermaid
flowchart TD
  Root["Root stacking context"] --> P1["Parent A: z-index 1"]
  Root --> P2["Parent B: z-index 2"]
  P1 --> C1["Child A: z-index 999"]
  P2 --> C2["Child B: z-index 1"]
```

> [!IMPORTANT]
> Child A with `999` can still appear below Parent B because Child A is trapped inside Parent A's stacking context.

## Flexbox Axes

```mermaid
flowchart TD
  Flex["display: flex"] --> Row["flex-direction: row"]
  Flex --> Column["flex-direction: column"]
  Row --> RowMain["main axis: horizontal"]
  Row --> RowCross["cross axis: vertical"]
  Column --> ColMain["main axis: vertical"]
  Column --> ColCross["cross axis: horizontal"]
```

## Flex Properties

```mermaid
flowchart LR
  FlexItem["flex item"] --> Basis["flex-basis: starting size"]
  Basis --> Grow["flex-grow: takes extra space"]
  Basis --> Shrink["flex-shrink: gives up space"]
```

## CSS Grid

```mermaid
flowchart TD
  Grid["Grid container"] --> Columns["grid-template-columns"]
  Grid --> Rows["grid-template-rows"]
  Columns --> Tracks["Tracks"]
  Rows --> Tracks
  Tracks --> Cells["Cells"]
  Cells --> Areas["Grid areas"]
```

Responsive grid:

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
```

## Responsive Design

```mermaid
flowchart TD
  Mobile["Base CSS: mobile"] --> Tablet["@media min-width: 768px"]
  Tablet --> Desktop["@media min-width: 1024px"]
  Desktop --> Wide["@media min-width: 1280px"]
```

## Pseudo Selectors

```mermaid
flowchart LR
  Element["Element"] --> State["Pseudo class: :hover, :focus, :nth-child"]
  Element --> Part["Pseudo element: ::before, ::after, ::first-line"]
  State --> StateStyle["Style by state/condition"]
  Part --> PartStyle["Style generated/specific part"]
```

## Transform vs Position

```mermaid
flowchart LR
  Position["position/top/left"] --> Layout["Used for layout placement"]
  Transform["transform/translate"] --> Visual["Visual movement"]
  Visual --> Motion["Often better for animation"]
```

