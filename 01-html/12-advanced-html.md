# 12. Advanced HTML Questions

## What are custom data attributes, `data-*`?

`data-*` attributes store custom data on HTML elements. JavaScript can access them through `dataset`.

```html
<button data-user-id="42" data-action="delete">Delete user</button>
```

```js
const button = document.querySelector("button");
console.log(button.dataset.userId);
console.log(button.dataset.action);
```

> [!TIP]
> Use `data-*` for small non-sensitive metadata needed by JS/CSS. Sensitive data mat rakho.

## What is Shadow DOM?

Shadow DOM provides encapsulated DOM and styles for a component. It keeps internal markup/style separate from the main document.

```js
const host = document.querySelector("#profile-card");
const shadow = host.attachShadow({ mode: "open" });

shadow.innerHTML = `
  <style>
    p { color: teal; }
  </style>
  <p>Inside shadow DOM</p>
`;
```

Use case: Web Components with isolated UI.

## What are Web Components?

Web Components are browser-native component technologies:

- Custom Elements
- Shadow DOM
- HTML Templates

```js
class UserBadge extends HTMLElement {
  connectedCallback() {
    this.textContent = "Frontend Learner";
  }
}

customElements.define("user-badge", UserBadge);
```

```html
<user-badge></user-badge>
```

## What are iframes?

`iframe` embeds another HTML page inside the current page.

```html
<iframe
  src="https://example.com"
  title="Example website preview"
  width="600"
  height="400"
></iframe>
```

Use cases:

- embedded maps
- payment widgets
- videos
- third-party dashboards

## What are the disadvantages of iframes?

- Performance overhead.
- SEO/content isolation issues.
- Accessibility needs `title`.
- Security risks if permissions are too broad.
- Styling/control is limited across origins.
- Responsive sizing can be tricky.

> [!IMPORTANT]
> Always add `title` to iframe and use `sandbox`/permission attributes when embedding untrusted content.

## Difference between `iframe` and `embed`?

| Element | Purpose |
| --- | --- |
| `iframe` | Embeds another browsing context/page |
| `embed` | Embeds external content/plugin-like resource |

```html
<iframe src="/preview.html" title="Preview"></iframe>
<embed src="/resume.pdf" type="application/pdf" />
```

## What is `contenteditable`?

`contenteditable` makes an element editable by user.

```html
<div contenteditable="true">
  Edit this note...
</div>
```

Use cases: rich text editor, inline editing, notes.

> [!WARNING]
> User-edited HTML must be sanitized before saving/rendering to avoid XSS.

## What is the `download` attribute?

`download` suggests that clicking a link should download the target instead of navigating.

```html
<a href="/files/html-notes.pdf" download>Download HTML Notes</a>
```

You can suggest filename:

```html
<a href="/files/html-notes.pdf" download="html-interview-notes.pdf">
  Download
</a>
```

## What is the `sandbox` attribute in iframes?

`sandbox` applies restrictions to iframe content. You can selectively allow capabilities.

```html
<iframe
  src="https://example.com/widget"
  title="Widget"
  sandbox="allow-scripts allow-forms"
></iframe>
```

Without allow flags, sandbox is very restrictive.

> [!WARNING]
> Be careful with `allow-scripts` plus `allow-same-origin`; together they can weaken sandbox isolation for same-origin content.

## What is progressive enhancement?

Progressive enhancement means start with basic working HTML, then enhance with CSS and JavaScript. Agar JS fail ho jaye tab bhi core content/action usable rehna chahiye.

Example:

```html
<form action="/subscribe" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required />
  <button type="submit">Subscribe</button>
</form>
```

Then JavaScript can enhance with AJAX submission, but form still works without JS.

> [!TIP]
> Interview answer: Progressive enhancement improves resilience, accessibility, SEO, and user reach.

## Verified Sources

- [MDN data attributes](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Solve_HTML_problems/Use_data_attributes)
- [MDN Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)
- [MDN iframe element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)
- [MDN contenteditable](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/contenteditable)
- [MDN HTML attribute reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes)
- [W3Schools HTML Iframes](https://www.w3schools.com/html/html_iframe.asp)

