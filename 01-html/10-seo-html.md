# 10. SEO Related HTML Questions

## What is SEO?

SEO, Search Engine Optimization, is the practice of making pages easier for search engines and users to discover, understand, and use.

> [!TIP]
> HTML SEO ka foundation hai because search engines page title, headings, links, structured data, canonical tags, robots tags, images, and semantic structure read karte hain.

## How does HTML impact SEO?

HTML impacts SEO through:

- meaningful title
- meta description
- heading hierarchy
- semantic tags
- anchor text
- image alt text
- canonical URL
- structured data
- robots meta tags
- fast, accessible media markup

## Why is the `<title>` tag important?

`title` is one of the most important page metadata elements. It appears in browser tab and can influence search result title links.

```html
<title>HTML Interview Questions and Answers</title>
```

Good title:

- unique
- descriptive
- matches page intent
- not keyword-stuffed

## What are Meta Description tags?

Meta description gives a short summary of page content. Search engines may use it as snippet.

```html
<meta
  name="description"
  content="Learn HTML interview questions with clear answers, examples, accessibility, SEO, forms, and APIs."
/>
```

> [!NOTE]
> Google may choose a different snippet depending on query, but good description still helps.

## What are Open Graph tags?

Open Graph tags control how a page preview appears when shared on platforms like Facebook, LinkedIn, Slack, etc.

```html
<meta property="og:title" content="HTML Interview Notes" />
<meta property="og:description" content="Frontend interview preparation notes." />
<meta property="og:image" content="https://example.com/cover.png" />
<meta property="og:url" content="https://example.com/html-notes" />
```

## Why is heading hierarchy important?

Headings create content structure for users, assistive tech, and search engines.

```html
<h1>HTML Interview Notes</h1>
<h2>Forms</h2>
<h3>GET vs POST</h3>
```

## Difference between H1, H2, H3?

| Heading | Meaning |
| --- | --- |
| `h1` | Main page/topic heading |
| `h2` | Major section |
| `h3` | Subsection under `h2` |

## Why should a page have only one H1?

Modern HTML can technically contain multiple `h1` elements in separate sections, but one clear primary `h1` is a strong practical convention.

> [!TIP]
> Interview answer: Prefer one primary visible `h1` per page for clarity, accessibility, and SEO consistency.

## How do semantic tags help SEO?

Semantic tags help search engines and tools understand page regions:

- `main`: primary content
- `nav`: navigation
- `article`: independent content
- `section`: thematic grouping
- `footer`: footer/meta links

This improves content clarity, though semantic tags alone do not guarantee ranking.

## Why are image alt tags important?

Alt text helps accessibility and image understanding. Search engines use it as a signal for image context.

```html
<img src="html-form.png" alt="Accessible HTML signup form example" />
```

## What is structured data?

Structured data is machine-readable metadata, often JSON-LD using Schema.org vocabulary, that helps search engines understand entities and content.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "HTML Interview Questions",
  "author": {
    "@type": "Person",
    "name": "Saurabh Tiwari"
  }
}
</script>
```

## What are canonical tags?

Canonical tag tells search engines the preferred URL when duplicate or similar pages exist.

```html
<link rel="canonical" href="https://example.com/html-interview-questions" />
```

Use case: same content accessible with tracking params or multiple URLs.

## What is schema markup?

Schema markup is structured data vocabulary from Schema.org. It describes content types like Article, FAQPage, Product, Recipe, BreadcrumbList, etc.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": []
}
</script>
```

## How do search engines use meta tags?

Search engines may use meta tags to understand description, robots directives, page language hints, verification, and preview behavior.

Common examples:

```html
<meta name="description" content="..." />
<meta name="robots" content="index, follow" />
<meta name="googlebot" content="noindex" />
```

## What are robots meta tags?

Robots meta tags tell crawlers how to crawl/index/show snippets.

```html
<meta name="robots" content="noindex, nofollow" />
```

Common directives:

- `index`
- `noindex`
- `follow`
- `nofollow`
- `nosnippet`
- `max-snippet`

> [!WARNING]
> Wrong `noindex` can remove important pages from search results. Production me carefully use karo.

## SEO HTML Checklist

- One clear `title`.
- Useful meta description.
- One primary `h1`.
- Logical `h2`/`h3`.
- Descriptive links.
- Useful alt text.
- Canonical URL when needed.
- Structured data for eligible content.
- Semantic layout.
- No accidental `noindex`.

## Verified Sources

- [Google Search Central meta tags](https://developers.google.com/search/docs/crawling-indexing/special-tags)
- [Google Search Central robots meta tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)
- [Google Search Central structured data intro](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Google Search Central canonicalization](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [W3Schools HTML Meta Tags](https://www.w3schools.com/tags/tag_meta.asp)

