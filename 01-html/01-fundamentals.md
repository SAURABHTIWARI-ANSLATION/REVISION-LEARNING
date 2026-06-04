# 01. HTML Fundamentals

## What is HTML?

> [!TIP]
> HTML, HyperText Markup Language, is the standard markup language used to structure content on the web. Ye browser ko batata hai ki content ka meaning kya hai: heading, paragraph, link, image, form, table, etc.

HTML programming language nahi hai because it does not contain logic like conditions or loops. It is a markup language. CSS handles presentation, JavaScript handles behavior.

```html
<h1>Frontend Interview Notes</h1>
<p>HTML gives structure to web content.</p>
<a href="/01-html">Read HTML notes</a>
```

## What is the difference between HTML and HTML5?

HTML is the language. HTML5 is the modern major version/evolution that added better semantic elements, native media, form input types, storage APIs, canvas, and many web platform improvements.

| HTML older style | HTML5 style |
| --- | --- |
| More generic `div` layout | Semantic tags like `header`, `main`, `section`, `article` |
| Plugins often needed for media | Native `audio` and `video` |
| Limited form types | `email`, `date`, `number`, `url`, `range`, etc. |
| No native canvas | `canvas` for script-based drawing |

> [!IMPORTANT]
> Interview me bolna: HTML5 is not only new tags; it also improved semantics, forms, media, offline/storage capabilities, and APIs.

## What is the purpose of the DOCTYPE declaration?

`<!DOCTYPE html>` tells the browser to render the page in standards mode. Standards mode means browser modern web standards follow karega.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Document</title>
  </head>
  <body></body>
</html>
```

> [!WARNING]
> Missing or old/incorrect doctype can trigger quirks mode, jisme browser old compatibility behavior use kar sakta hai.

## What are HTML elements and tags?

A tag is the markup syntax, like `<p>` or `</p>`. An element is the complete thing: opening tag, content, closing tag, and attributes.

```html
<p class="note">HTML is easy to read.</p>
```

Here:

- Opening tag: `<p class="note">`
- Content: `HTML is easy to read.`
- Closing tag: `</p>`
- Element: full line

## What are HTML attributes?

Attributes give extra information or configuration to an element. They are written inside the opening tag.

```html
<img src="profile.png" alt="Profile photo" width="200" />
<a href="https://developer.mozilla.org">MDN</a>
```

`src`, `alt`, `width`, and `href` are attributes.

## What is the difference between an element and an attribute?

| Concept | Meaning | Example |
| --- | --- | --- |
| Element | Complete HTML unit | `<a href="/home">Home</a>` |
| Attribute | Extra setting on element | `href="/home"` |

> [!TIP]
> Element content define karta hai; attribute behavior/configuration define karta hai.

## What is the basic structure of an HTML document?

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Page</title>
  </head>
  <body>
    <h1>Hello</h1>
  </body>
</html>
```

`head` me metadata hota hai. `body` me visible content hota hai.

## What are HTML entities?

HTML entities are special codes used to display reserved characters or symbols.

| Entity | Output | Use |
| --- | --- | --- |
| `&lt;` | less-than sign | Show `<` as text |
| `&gt;` | greater-than sign | Show `>` as text |
| `&amp;` | ampersand | Show `&` |
| `&nbsp;` | non-breaking space | Prevent line break |

```html
<p>Use &lt;h1&gt; for main heading.</p>
```

## What is the difference between XHTML and HTML?

XHTML is HTML written with XML-style strict syntax. HTML is more forgiving.

| HTML | XHTML |
| --- | --- |
| Case-insensitive tag names | Lowercase recommended/required in XML style |
| Some closing tags can be omitted | Tags must be properly closed |
| Boolean attributes can be short | Attributes usually need explicit values |
| Browser is forgiving | Parser is stricter |

Example XHTML-style:

```html
<input type="text" disabled="disabled" />
```

## What are empty or void elements?

Void elements do not have closing tags and cannot contain child content.

Common examples:

- `br`
- `hr`
- `img`
- `input`
- `meta`
- `link`
- `source`

```html
<img src="logo.png" alt="Company logo" />
<input type="email" name="email" />
<br />
```

> [!WARNING]
> Do not write content inside void elements. `<input>hello</input>` is wrong.

## Mini Revision

- HTML = structure and meaning.
- Tags are syntax; elements are complete units.
- Attributes configure elements.
- `DOCTYPE` keeps browser in standards mode.
- Void elements do not wrap content.

## Verified Sources

- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [MDN HTML attribute reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes)
- [W3Schools HTML Introduction](https://www.w3schools.com/html/html_intro.asp)

