# 01. CSS Basics, Cascade, and Selectors

## 1. What is CSS?

> [!TIP]
> CSS, Cascading Style Sheets, is the language used to style HTML. It controls colors, fonts, spacing, layout, responsiveness, and visual states.

HTML gives structure. CSS gives presentation.

```html
<h1 class="title">CSS Interview Notes</h1>
```

```css
.title {
  color: #14532d;
  font-size: 2rem;
  margin-bottom: 1rem;
}
```

## 2. What are the different ways to apply CSS?

There are three common ways:

1. Inline CSS
2. Internal CSS
3. External CSS

```html
<!-- Inline -->
<h1 style="color: blue;">Hello</h1>

<!-- Internal -->
<style>
  h1 {
    color: blue;
  }
</style>

<!-- External -->
<link rel="stylesheet" href="styles.css" />
```

## 3. Difference between Inline, Internal, and External CSS?

| Type | Where written | Best for | Avoid when |
| --- | --- | --- | --- |
| Inline | `style` attribute | Quick one-off testing | Real maintainable UI |
| Internal | `style` tag in `head` | Small single page demos | Large projects |
| External | `.css` file linked with `link` | Production projects | Tiny throwaway examples |

> [!IMPORTANT]
> External CSS is best for maintainability, caching, and reuse.

## 4. What is CSS Specificity?

Specificity is the weight browser uses to decide which CSS rule wins when multiple rules target the same element and same property.

```css
p {
  color: black;
}

.note {
  color: green;
}

#intro {
  color: red;
}
```

```html
<p id="intro" class="note">Hello</p>
```

The text becomes red because ID selector has higher specificity.

## 5. How is CSS Specificity calculated?

Specificity is commonly visualized as:

```text
inline style | ID | class/attribute/pseudo-class | element/pseudo-element
```

MDN explains selector specificity using three selector columns:

```text
ID - CLASS - TYPE
```

Examples:

| Selector | Score |
| --- | --- |
| `p` | `0-0-1` |
| `.card` | `0-1-0` |
| `[type="email"]` | `0-1-0` |
| `.card:hover` | `0-2-0` |
| `#header` | `1-0-0` |
| `#header .nav a` | `1-1-1` |

> [!WARNING]
> Specificity is not normal decimal math. `0-10-0` does not become `1-0-0`.

## 6. What is the CSS Cascade?

Cascade is the full decision system browser uses to choose final CSS values.

Simplified order:

1. Importance and origin
2. Cascade layers
3. Specificity
4. Scoping proximity
5. Source order

```css
.button {
  color: blue;
}

.button {
  color: green;
}
```

Same specificity, later rule wins. Button becomes green.

> [!TIP]
> Specificity is only one part of cascade. `!important`, origin, layers, and source order can also decide.

## 7. What is Inheritance in CSS?

Inheritance means some CSS properties automatically pass from parent to child.

```css
body {
  color: #111827;
  font-family: Arial, sans-serif;
}
```

Text inside body inherits color and font unless overridden.

Common inherited properties:

- `color`
- `font-family`
- `font-size`
- `line-height`
- `visibility`

Common non-inherited properties:

- `margin`
- `padding`
- `border`
- `width`
- `height`
- `display`

## 8. What is the `!important` rule?

`!important` increases priority of a declaration in the cascade.

```css
.button {
  color: green !important;
}

#saveButton {
  color: red;
}
```

The button becomes green because important declaration wins over normal declaration.

> [!WARNING]
> Avoid overusing `!important`. It makes CSS harder to override and debug. Use it mostly for utility overrides or emergency fixes.

## 9. Difference between ID and Class selectors?

| Selector | Syntax | Reuse | Specificity | Best use |
| --- | --- | --- | --- | --- |
| ID | `#header` | Should be unique | Higher | Anchors, JS hooks, one unique element |
| Class | `.card` | Reusable | Lower | Styling components and utilities |

```css
#mainTitle {
  font-size: 2rem;
}

.title {
  font-weight: 700;
}
```

> [!TIP]
> For CSS styling, classes are usually better because they are reusable and easier to override.

## 10. What are Attribute Selectors?

Attribute selectors target elements based on attributes or attribute values.

```css
input[type="email"] {
  border-color: green;
}

a[target="_blank"] {
  text-decoration-style: dotted;
}

button[data-variant="danger"] {
  background: crimson;
}
```

Common patterns:

| Selector | Meaning |
| --- | --- |
| `[disabled]` | Has disabled attribute |
| `[type="email"]` | Exact match |
| `[href^="https"]` | Starts with |
| `[href$=".pdf"]` | Ends with |
| `[class*="btn"]` | Contains substring |

## Visual: Cascade Decision Flow

```mermaid
flowchart TD
  A["Multiple CSS rules match one element"] --> B["Compare importance and origin"]
  B --> C["Compare cascade layer"]
  C --> D["Compare specificity"]
  D --> E["If same, compare source order"]
  E --> F["Final computed style"]
```

## Verified Sources

- [MDN Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/Syntax)
- [MDN Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity)
- [MDN Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Introduction)
- [MDN Selectors and combinators](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Selectors_and_combinators)
- [MDN Inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance)

