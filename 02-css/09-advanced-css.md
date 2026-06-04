# 09. Advanced CSS Questions

## 51. What are CSS Variables, Custom Properties?

CSS variables, also called custom properties, store reusable values in CSS.

```css
:root {
  --color-brand: #14532d;
  --space-4: 1rem;
}

.button {
  background: var(--color-brand);
  padding: var(--space-4);
}
```

> [!TIP]
> CSS variables participate in cascade and inheritance, so they can change by theme, component, or media query.

## 52. How do CSS Variables differ from Sass Variables?

| Feature | CSS variables | Sass variables |
| --- | --- | --- |
| Runtime/browser | Yes | No, compiled before browser |
| Cascade/inheritance | Yes | No |
| Can change with JS | Yes | No directly |
| Use in media query condition | No | Sass variables can generate media query values at compile time |
| Syntax | `--color`, `var(--color)` | `$color` |

```scss
$brand: #14532d; // Sass compile-time
```

```css
:root {
  --brand: #14532d; /* CSS runtime */
}
```

## 53. What is BEM Methodology?

BEM stands for Block, Element, Modifier. It is a naming method for maintainable CSS classes.

```text
block
block__element
block--modifier
```

```html
<article class="card card--featured">
  <h2 class="card__title">CSS Notes</h2>
  <p class="card__text">Interview prep</p>
</article>
```

```css
.card {
  padding: 1rem;
}

.card__title {
  font-size: 1.25rem;
}

.card--featured {
  border-color: gold;
}
```

> [!IMPORTANT]
> BEM helps avoid high specificity and naming conflicts in large projects.

## 54. What is the difference between Relative, Absolute, Fixed, and Sticky?

| Position | Flow behavior | Positioned relative to | Example use |
| --- | --- | --- | --- |
| `relative` | Keeps original space | Its own normal position | Small visual offset |
| `absolute` | Removed from flow | Nearest positioned ancestor | Badge inside card |
| `fixed` | Removed from flow | Viewport | Chat button, fixed header |
| `sticky` | Stays in flow until threshold | Nearest scrolling ancestor/container | Sticky table/header section |

```css
.card {
  position: relative;
}

.badge {
  position: absolute;
  top: 0.5rem;
  right: 0.5rem;
}

.help {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
}

.sectionTitle {
  position: sticky;
  top: 0;
}
```

> [!TIP]
> Detailed visual explanation is also in [03-display-positioning-zindex.md](/Users/saurabhtiwari/Desktop/REVISION-LEARNING/02-css/03-display-positioning-zindex.md).

## 55. What is a Stacking Context?

A stacking context is a self-contained z-axis layer system. Child `z-index` values are compared inside their own parent context, not globally.

Common stacking-context creators:

- root `html`
- positioned element with `z-index` not `auto`
- `position: fixed`
- `position: sticky`
- `opacity < 1`
- `transform` not `none`
- `filter`, `perspective`, `clip-path`, `isolation: isolate`
- flex/grid item with z-index not auto

```css
.parent {
  position: relative;
  z-index: 1;
}

.child {
  position: absolute;
  z-index: 999;
}
```

The child is high only within `.parent`.

## 56. What is the difference between Transform and Position?

| Concept | Affects layout flow? | Best for |
| --- | --- | --- |
| `position` with offsets | Can affect positioning model; relative keeps original space, absolute/fixed removed | Layout placement |
| `transform` | Does not affect surrounding layout flow | Visual movement, animation, scale, rotate |

```css
.move-layout {
  position: relative;
  left: 20px;
}

.move-visual {
  transform: translateX(20px);
}
```

> [!TIP]
> For animations, `transform` and `opacity` are often better because they avoid expensive layout recalculation in many cases.

## 57. What are CSS Transitions?

Transitions animate changes between two states.

```css
.button {
  background: #e5e7eb;
  transform: translateY(0);
  transition: background 200ms ease, transform 200ms ease;
}

.button:hover {
  background: #22c55e;
  transform: translateY(-2px);
}
```

Use transitions for hover, focus, open/close, theme switch, small UI state changes.

## 58. What are CSS Animations?

CSS animations use `@keyframes` and animation properties to define a sequence.

```css
.loader {
  width: 2rem;
  height: 2rem;
  border: 4px solid #e5e7eb;
  border-top-color: #14532d;
  border-radius: 50%;
  animation: spin 800ms linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

## 59. Difference between Transition and Animation?

| Feature | Transition | Animation |
| --- | --- | --- |
| Trigger | Needs state change | Can run automatically |
| Steps | Start to end | Multiple keyframes |
| Loop | Not naturally | Built-in iteration |
| Best for | Hover/focus/simple state | Loaders, complex motion |

## 60. How do you optimize CSS for performance?

Important practices:

- Remove unused CSS.
- Minify CSS in production.
- Avoid overly complex selectors.
- Avoid layout-heavy animations like `top`, `left`, `width`, `height`.
- Prefer `transform` and `opacity` for motion.
- Use `content-visibility` for large offscreen sections when suitable.
- Use `contain` where component boundaries are clear.
- Load critical CSS early; avoid too many blocking stylesheets.
- Use `will-change` carefully and only for real performance issues.
- Respect `prefers-reduced-motion`.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

> [!WARNING]
> `will-change` is not a magic performance fix. Overuse can waste memory.

## Visual: Transition vs Animation

```mermaid
flowchart LR
  T["Transition"] --> TS["State change: hover/focus/class"]
  TS --> TE["Browser interpolates start to end"]
  A["Animation"] --> AK["@keyframes"]
  AK --> AS["Can run, loop, pause, alternate"]
```

## Verified Sources

- [MDN CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
- [MDN Stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context)
- [MDN CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Transitions/Using)
- [MDN CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Animations/Using)
- [MDN CSS performance optimization](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/CSS)
- [BEM official naming guide](https://getbem.com/naming/)
