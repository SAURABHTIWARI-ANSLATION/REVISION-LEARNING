# 02. HTML Document Structure

## What is the purpose of the `<html>` tag?

`html` is the root element of an HTML document. Iske andar usually `head` and `body` aate hain.

```html
<html lang="en">
  ...
</html>
```

`lang` attribute accessibility and SEO dono ke liye helpful hota hai because screen readers pronunciation choose karte hain.

## What is the difference between `<head>` and `<body>`?

| Tag | Purpose | Visible on page? |
| --- | --- | --- |
| `head` | Metadata, title, links, scripts, SEO tags | Mostly no |
| `body` | Actual page content | Yes |

```html
<head>
  <title>HTML Notes</title>
  <meta name="description" content="Interview notes for HTML" />
</head>
<body>
  <h1>HTML Notes</h1>
</body>
```

## What is the purpose of the `<title>` tag?

`title` defines the document title shown in browser tab and often used by search engines as a title signal.

> [!TIP]
> Interview answer: `title` is metadata in `head`; it improves user orientation, browser tab naming, bookmarking, and SEO.

```html
<title>HTML Interview Preparation</title>
```

## What are meta tags?

Meta tags provide machine-readable metadata about the page. They live inside `head`.

```html
<meta charset="UTF-8" />
<meta name="description" content="HTML interview questions with answers" />
<meta name="robots" content="index, follow" />
```

> [!NOTE]
> Meta tags are not visible content. Ye browser, search engines, social platforms, and other clients ke liye information dete hain.

## What is the viewport meta tag?

Viewport meta tag makes responsive pages behave correctly on mobile.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

`width=device-width` means page layout device ki actual CSS viewport width ke according render ho. Without it, mobile browser page ko desktop-width assume karke zoom out kar sakta hai.

## Why is UTF-8 character encoding important?

UTF-8 supports a wide range of characters and symbols across languages. Isse text correctly render hota hai, especially non-English content, symbols, and special characters.

```html
<meta charset="UTF-8" />
```

> [!IMPORTANT]
> Put charset early in `head` so browser encoding jaldi detect kar sake.

## What is the purpose of the `<base>` tag?

`base` sets the base URL for relative URLs in a document.

```html
<head>
  <base href="https://example.com/docs/" target="_blank" />
</head>
<body>
  <a href="html">HTML</a>
</body>
```

The link resolves to `https://example.com/docs/html`.

> [!WARNING]
> Use `base` carefully. Ek baar set kar diya to page ke relative links/images/scripts sab par impact aa sakta hai.

## What are favicons and how are they added?

Favicon is the small site icon shown in browser tab, bookmarks, and search/browser UI.

```html
<link rel="icon" href="/favicon.ico" />
<link rel="icon" type="image/png" href="/favicon.png" />
```

## What is the difference between `<script>` in `<head>` and `<body>`?

Normal script without `defer` or `async` can block HTML parsing when browser reaches it. If script is in `head`, DOM may not be ready yet. If script is near end of `body`, most DOM already parsed hota hai.

```html
<!-- Safer modern pattern -->
<head>
  <script src="/app.js" defer></script>
</head>
```

> [!TIP]
> Modern answer: put script in `head` with `defer` when it depends on DOM and order matters.

## What is the purpose of `defer` and `async`?

Both allow script download without blocking HTML parsing during fetch. Difference execution timing me hai.

| Attribute | Execution | Order guaranteed? | Best for |
| --- | --- | --- | --- |
| `defer` | After document is parsed, before `DOMContentLoaded` | Yes | App scripts that depend on DOM |
| `async` | As soon as download completes | No | Independent scripts like analytics |

```html
<script src="/main.js" defer></script>
<script src="https://analytics.example/script.js" async></script>
```

> [!WARNING]
> If script depends on another script or DOM order, avoid `async`; use `defer`.

## Complete Boilerplate

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="HTML interview preparation notes" />
    <link rel="icon" href="/favicon.ico" />
    <title>HTML Interview Notes</title>
    <script src="/app.js" defer></script>
  </head>
  <body>
    <main>
      <h1>HTML Interview Notes</h1>
    </main>
  </body>
</html>
```

## Verified Sources

- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [MDN script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script)
- [MDN responsive images guide, viewport note](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
- [Google Search Central meta tags](https://developers.google.com/search/docs/crawling-indexing/special-tags)
- [W3Schools HTML Head](https://www.w3schools.com/html/html_head.asp)

