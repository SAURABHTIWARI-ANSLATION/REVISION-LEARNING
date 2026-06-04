# 07. Responsive Design

## 41. What is Responsive Web Design?

Responsive Web Design means UI adapts to different screen sizes, devices, input types, and orientations.

It uses:

- fluid layouts
- flexible images
- media queries
- relative units
- mobile-first thinking

> [!TIP]
> Interview answer: Responsive design makes one website usable across mobile, tablet, laptop, and desktop without separate codebases.

## 42. What are Media Queries?

Media queries conditionally apply CSS based on viewport/device features.

```css
.cards {
  display: grid;
  grid-template-columns: 1fr;
}

@media (min-width: 768px) {
  .cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

## 43. Difference between Mobile First and Desktop First Design?

| Approach | Base CSS | Media query direction | Best for |
| --- | --- | --- | --- |
| Mobile first | Small screens first | `min-width` | Modern responsive apps |
| Desktop first | Large screens first | `max-width` | Legacy desktop-heavy sites |

Mobile first:

```css
.sidebar {
  display: none;
}

@media (min-width: 900px) {
  .sidebar {
    display: block;
  }
}
```

Desktop first:

```css
.sidebar {
  display: block;
}

@media (max-width: 899px) {
  .sidebar {
    display: none;
  }
}
```

## 44. What is the Viewport Meta Tag?

Viewport meta tag tells mobile browser to use actual device width for layout.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

Without it, mobile browsers may render page using a wider virtual viewport and scale it down.

## 45. How do you make a website mobile responsive?

Use this checklist:

- Add viewport meta tag.
- Use fluid layout: `%`, `fr`, `minmax()`, `flex`, `grid`.
- Use relative units like `rem`.
- Use media queries.
- Make images flexible with `max-width: 100%`.
- Avoid fixed widths that overflow.
- Test real mobile widths.
- Ensure tap targets and text size are usable.

```css
img {
  max-width: 100%;
  height: auto;
}

.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}
```

## Visual: Mobile First Flow

```mermaid
flowchart TD
  A["Base CSS: mobile"] --> B["@media min-width: 640px"]
  B --> C["@media min-width: 768px"]
  C --> D["@media min-width: 1024px"]
  D --> E["Desktop enhancements"]
```

## Practical Responsive Card Grid

```html
<section class="cards">
  <article>HTML</article>
  <article>CSS</article>
  <article>JavaScript</article>
</section>
```

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
```

## Verified Sources

- [MDN Media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries)
- [MDN Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [MDN Responsive images viewport note](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)

