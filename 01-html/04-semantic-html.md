# 04. Semantic HTML

## What is Semantic HTML?

Semantic HTML means using elements according to their meaning, not just their default look.

```html
<nav>
  <a href="/">Home</a>
  <a href="/notes">Notes</a>
</nav>
```

This is more meaningful than:

```html
<div class="nav">
  <a href="/">Home</a>
  <a href="/notes">Notes</a>
</div>
```

> [!TIP]
> Interview answer: Semantic HTML gives meaning to page structure, making it easier for browsers, screen readers, search engines, and developers to understand content.

## Why should Semantic HTML be used?

- Accessibility: screen readers understand landmarks and structure.
- SEO: search engines understand important page areas better.
- Maintainability: developers can read layout faster.
- Consistency: browser default behavior and semantics already exist.

> [!IMPORTANT]
> Semantic HTML is not about visual design. `header` can be styled any way, but its meaning stays introductory content.

## Difference between semantic and non-semantic tags?

| Type | Examples | Meaning |
| --- | --- | --- |
| Semantic | `header`, `nav`, `main`, `article`, `section`, `footer` | Describes content purpose |
| Non-semantic | `div`, `span` | Generic containers |

## What is the purpose of `<header>`?

`header` represents introductory content for a page or section. It often contains logo, heading, search, or navigation aids.

```html
<header>
  <h1>Revision Learning</h1>
  <nav>...</nav>
</header>
```

## What is the purpose of `<footer>`?

`footer` represents footer content for the nearest section or page. It may include copyright, author info, related links, or contact links.

```html
<footer>
  <p>Copyright 2026 Revision Learning</p>
</footer>
```

## What is the purpose of `<main>`?

`main` contains the dominant content of the document. Page ka primary content yahin hota hai.

```html
<main>
  <h1>HTML Interview Questions</h1>
  <article>...</article>
</main>
```

> [!WARNING]
> Usually keep one visible `main` per page. It should not be nested inside `article`, `aside`, `header`, `footer`, or `nav`.

## What is the purpose of `<section>`?

`section` is a thematic standalone section of content. Use it when content has a clear heading and topic.

```html
<section>
  <h2>Forms</h2>
  <p>Forms collect user input.</p>
</section>
```

> [!TIP]
> If you cannot give it a heading, maybe `section` is not needed. Use `div` for pure styling wrappers.

## Difference between `<section>` and `<article>`?

| Element | Meaning | Example |
| --- | --- | --- |
| `section` | Thematic part of a page | "Features", "Pricing", "FAQ" |
| `article` | Self-contained reusable content | Blog post, news item, forum post, product card |

```html
<section>
  <h2>Latest Articles</h2>
  <article>
    <h3>How HTML Forms Work</h3>
    <p>...</p>
  </article>
</section>
```

## Difference between `<article>` and `<aside>`?

`article` is independent main-ish content. `aside` is indirectly related content, like sidebar, ad, related links, author bio, glossary note.

```html
<article>
  <h2>Semantic HTML</h2>
  <p>Semantic tags improve accessibility.</p>
</article>

<aside>
  <h2>Related Topics</h2>
  <a href="/accessibility">Accessibility</a>
</aside>
```

## What is the purpose of `<nav>`?

`nav` represents a section containing major navigation links.

```html
<nav aria-label="Primary">
  <a href="/">Home</a>
  <a href="/html">HTML</a>
  <a href="/css">CSS</a>
</nav>
```

> [!NOTE]
> Not every group of links needs `nav`. Use it for important navigation areas.

## Semantic Page Example

```html
<body>
  <header>
    <h1>Revision Learning</h1>
    <nav aria-label="Primary navigation">
      <a href="/html">HTML</a>
      <a href="/css">CSS</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>HTML Notes</h2>
      <article>
        <h3>Semantic HTML</h3>
        <p>Use meaningful tags for structure.</p>
      </article>
    </section>

    <aside>
      <h2>Quick Links</h2>
      <a href="/top-20">Top 20 Questions</a>
    </aside>
  </main>

  <footer>
    <p>Built for interview revision.</p>
  </footer>
</body>
```

## Verified Sources

- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [MDN ARIA and semantic HTML guidance](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
- [W3Schools HTML Semantic Elements](https://www.w3schools.com/html/html5_semantic_elements.asp)

