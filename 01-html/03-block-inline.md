# 03. Block vs Inline Elements

## What are block-level elements?

Block-level elements normally start on a new line and take the full available width of their parent.

Examples:

- `div`
- `p`
- `h1` to `h6`
- `section`
- `article`
- `header`
- `footer`
- `ul`, `ol`, `li`

```html
<p>First paragraph</p>
<p>Second paragraph</p>
```

Both paragraphs appear one below another.

## What are inline elements?

Inline elements flow inside text and take only the space needed by their content.

Examples:

- `span`
- `a`
- `strong`
- `em`
- `img`
- `label`
- `code`

```html
<p>Read <a href="/html">HTML notes</a> today.</p>
```

The link stays within the same line.

## Difference between block and inline elements?

| Feature | Block | Inline |
| --- | --- | --- |
| New line | Usually starts new line | Does not start new line |
| Width | Takes full available width | Takes content width |
| Typical use | Layout/content sections | Text-level meaning |
| Examples | `div`, `p`, `section` | `span`, `a`, `strong` |

> [!TIP]
> Interview answer: Block elements structure larger page areas; inline elements mark smaller pieces inside text flow.

## Can a block element contain an inline element?

Yes. This is very common.

```html
<p>This is <strong>important</strong> text.</p>
```

`p` is block-like, `strong` is inline.

## Can an inline element contain a block element?

Usually no for traditional inline content model. Inline elements should contain text or other phrasing/inline content.

```html
<!-- Avoid this -->
<span>
  <div>Wrong structure</div>
</span>
```

> [!IMPORTANT]
> CSS `display: block` can change visual layout, but it does not change the element's HTML content model. Meaning alag hai, styling alag hai.

## Difference between `<div>` and `<span>`?

| Tag | Default behavior | Meaning |
| --- | --- | --- |
| `div` | Block container | Generic flow container |
| `span` | Inline container | Generic phrasing/text container |

```html
<div class="card">
  <h2>Profile</h2>
  <p>Name: <span class="highlight">Aman</span></p>
</div>
```

## Why is `<div>` called a generic container?

`div` has no semantic meaning by itself. It is used only to group content for styling, layout, or scripting.

> [!WARNING]
> Do not use `div` everywhere when semantic tags fit. For navigation use `nav`; for main content use `main`; for article-like independent content use `article`.

## What is an inline-block element?

`inline-block` is a CSS display behavior: element stays inline with surrounding content but can accept width/height like a block.

```html
<span class="badge">HTML</span>
<span class="badge">CSS</span>
```

```css
.badge {
  display: inline-block;
  width: 80px;
  padding: 4px 8px;
}
```

Use case: badges, buttons, small chips, nav items.

## How does CSS affect block and inline behavior?

CSS `display` can visually change layout:

```css
a {
  display: block;
}

li {
  display: inline-block;
}
```

But semantic meaning remains based on HTML tag.

## Common examples of block and inline elements

| Block-style elements | Inline-style elements |
| --- | --- |
| `address` | `a` |
| `article` | `abbr` |
| `aside` | `b` |
| `blockquote` | `br` |
| `div` | `code` |
| `footer` | `em` |
| `form` | `img` |
| `h1` to `h6` | `label` |
| `header` | `span` |
| `main` | `strong` |
| `nav` | `time` |
| `p` |  |
| `section` |  |

## Verified Sources

- [MDN CSS flow layout](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Flow_layout)
- [MDN inline elements](https://mdn2.netlify.app/en-us/docs/web/html/inline_elements/)
- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [W3Schools HTML Block and Inline](https://www.w3schools.com/html/html_blocks.asp)

