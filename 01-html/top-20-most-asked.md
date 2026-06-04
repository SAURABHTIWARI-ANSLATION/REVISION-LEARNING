# Top 20 Most Asked HTML Interview Questions

Use this file for last-day quick revision. Answers are intentionally short and interview-ready.

## 1. Semantic HTML

> [!TIP]
> Semantic HTML uses meaningful tags like `header`, `nav`, `main`, `article`, and `footer` instead of generic `div` everywhere. It improves accessibility, SEO, and maintainability.

Example:

```html
<main>
  <article>
    <h1>HTML Notes</h1>
  </article>
</main>
```

## 2. Difference between `<div>` and `<span>`

`div` is a generic block container. `span` is a generic inline container.

```html
<div class="card">Name: <span>Aman</span></div>
```

## 3. Block vs Inline Elements

Block elements usually start on a new line and take full width. Inline elements stay in text flow and take only content width.

## 4. GET vs POST

`GET` sends data in URL and is best for search/filter/read operations. `POST` sends data in request body and is best for login, signup, create/update, and file upload.

## 5. Forms and Validation

Forms collect user input. HTML validation uses attributes like `required`, `type`, `pattern`, `min`, `max`, and `maxlength`, but server-side validation is still required.

## 6. HTML5 Features

HTML5 added semantic tags, native `audio`/`video`, `canvas`, better forms, local/session storage, and many modern Web APIs.

## 7. LocalStorage vs SessionStorage vs Cookies

`localStorage` persists after browser restart. `sessionStorage` clears when tab closes. Cookies are sent with HTTP requests and are useful for server sessions.

## 8. Canvas vs SVG

Canvas draws pixels with JavaScript and is good for games or heavy animations. SVG is vector/DOM-based and is good for icons, diagrams, maps, and scalable graphics.

## 9. Accessibility, ARIA

Accessibility means making UI usable for everyone. ARIA adds accessibility semantics when native HTML is not enough, but semantic HTML should come first.

## 10. SEO Meta Tags

Important SEO tags include `title`, meta description, canonical link, robots meta, Open Graph tags, and structured data scripts.

```html
<title>HTML Interview Questions</title>
<meta name="description" content="HTML notes with interview answers." />
```

## 11. HTML Document Structure

Basic structure:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Page</title>
  </head>
  <body></body>
</html>
```

## 12. Semantic Tags: `header`, `footer`, `nav`, `main`

`header` is intro content, `footer` is footer info, `nav` is major navigation, and `main` is dominant page content.

## 13. Difference between `id` and `class`

`id` should be unique and identifies one element. `class` can be reused for styling or grouping many elements.

```html
<section id="pricing" class="section highlighted"></section>
```

## 14. Difference between `id` and `name`

`id` is for DOM identity, labels, CSS, and JS. `name` is the key submitted in form data.

```html
<input id="user-email" name="email" />
```

## 15. HTML5 Input Types

Common types: `email`, `number`, `date`, `time`, `url`, `tel`, `search`, `range`, `color`, `file`, `checkbox`, `radio`.

## 16. Meta Viewport Tag

Viewport tag makes responsive layout work correctly on mobile.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

## 17. `defer` vs `async`

`defer` downloads script while parsing and executes after parsing in order. `async` downloads while parsing and executes as soon as ready, without order guarantee.

## 18. Responsive Images: `srcset`, `picture`

Use `srcset` and `sizes` for different image resolutions. Use `picture` for art direction, different crops, or formats.

## 19. File Upload Forms

Use `input type="file"` and `enctype="multipart/form-data"`.

```html
<form method="post" enctype="multipart/form-data">
  <input type="file" name="resume" />
</form>
```

## 20. Accessibility Best Practices

Use semantic HTML, labels for forms, meaningful alt text, keyboard-accessible controls, visible focus, proper headings, and ARIA only when needed.

## 30-Second Master Answer

> [!IMPORTANT]
> HTML is not just tags. Good HTML gives structure, meaning, accessibility, SEO clarity, and reliable browser behavior. In interviews, always connect a tag to its real purpose.

