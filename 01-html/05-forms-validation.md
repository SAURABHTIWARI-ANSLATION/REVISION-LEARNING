# 05. HTML Forms and Validation

## What is the purpose of forms in HTML?

Forms collect user input and submit it to a server or handle it with JavaScript.

```html
<form action="/signup" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required />
  <button type="submit">Create account</button>
</form>
```

> [!TIP]
> Interview answer: Forms create an accessible, structured way to collect and submit user data.

## Difference between GET and POST?

| Method | Data location | Idempotent-ish use | Best for |
| --- | --- | --- | --- |
| `GET` | URL query string | Reading/fetching data | Search, filters |
| `POST` | Request body | Creating/sending data | Login, signup, payment, file upload |

```html
<form action="/search" method="get">
  <input name="q" />
</form>

<form action="/login" method="post">
  <input name="email" type="email" />
</form>
```

## When should GET be used?

Use `GET` when action retrieves data and can be bookmarked or shared.

Example: `/products?category=shoes&sort=price`

## When should POST be used?

Use `POST` when action sends sensitive or changing data to server.

Examples:

- login
- signup
- create order
- upload file
- submit contact form

> [!WARNING]
> POST hides data from URL but does not automatically make it secure. Use HTTPS.

## Difference between `id` and `name`?

| Attribute | Use |
| --- | --- |
| `id` | Unique identifier in DOM; connects label and JS/CSS selector |
| `name` | Key used when form data is submitted |

```html
<label for="user-email">Email</label>
<input id="user-email" name="email" type="email" />
```

Submitted payload contains `email=value`, not `user-email=value`.

## What is the purpose of `<label>`?

`label` gives a form control an accessible name. Clicking label can focus/toggle the related control.

```html
<label for="password">Password</label>
<input id="password" name="password" type="password" />
```

> [!IMPORTANT]
> Placeholder is not a replacement for label. Label stable rehta hai; placeholder input ke andar disappear ho sakta hai.

## What is form validation?

Form validation checks whether user input is correct before processing.

Types:

- Client-side validation: browser/JavaScript checks before sending.
- Server-side validation: backend validates after receiving.

## What is client-side validation?

Client-side validation happens in browser using HTML attributes or JavaScript. It gives quick feedback.

```html
<input type="email" required maxlength="80" />
```

> [!WARNING]
> Client-side validation can be bypassed. Always validate on server too.

## What is server-side validation?

Server-side validation happens on backend. It is the final security and data integrity check.

Example: confirm email format, password policy, file type, permissions, duplicate account.

## What does the `required` attribute do?

`required` means the field must have a value before form can submit.

```html
<input name="email" type="email" required />
```

It is a boolean attribute. Presence means true.

## What is the `pattern` attribute?

`pattern` defines a regular expression that the input value must match.

```html
<label for="pin">PIN</label>
<input id="pin" name="pin" pattern="[0-9]{4}" title="Enter a 4 digit PIN" />
```

> [!TIP]
> Add `title` or helper text so user ko pata chale expected format kya hai.

## What are `min` and `max` attributes?

`min` and `max` define allowed numeric/date range.

```html
<input type="number" name="age" min="18" max="60" />
<input type="date" name="joiningDate" min="2026-01-01" />
```

## What is `maxlength`?

`maxlength` limits maximum character length for text-like input.

```html
<input type="text" name="username" maxlength="20" />
```

Related: `minlength` sets minimum length.

## What is `autocomplete`?

`autocomplete` controls whether browser may suggest or fill saved values.

```html
<input name="email" type="email" autocomplete="email" />
<input name="current-password" type="password" autocomplete="current-password" />
```

> [!IMPORTANT]
> Use correct autocomplete tokens for better UX and accessibility.

## What is `placeholder`?

Placeholder is temporary hint text shown inside empty input.

```html
<input type="search" placeholder="Search notes" />
```

## Difference between `placeholder` and `value`?

| Attribute | Meaning |
| --- | --- |
| `placeholder` | Hint shown only when input is empty |
| `value` | Actual current/default value of input |

```html
<input placeholder="Enter city" />
<input value="Delhi" />
```

## What are `fieldset` and `legend`?

`fieldset` groups related form controls. `legend` gives group caption.

```html
<fieldset>
  <legend>Choose plan</legend>

  <label>
    <input type="radio" name="plan" value="basic" />
    Basic
  </label>

  <label>
    <input type="radio" name="plan" value="pro" />
    Pro
  </label>
</fieldset>
```

Great for radio groups and accessibility.

## What are HTML5 input types?

Common input types:

- `text`
- `email`
- `password`
- `number`
- `tel`
- `url`
- `search`
- `date`
- `time`
- `datetime-local`
- `month`
- `week`
- `range`
- `color`
- `file`
- `checkbox`
- `radio`

## Difference between radio and checkbox?

| Control | Selection | Name usage |
| --- | --- | --- |
| Radio | One option from a group | Same `name` for group |
| Checkbox | Multiple independent options | Same or different names depending data model |

```html
<input type="radio" name="size" value="s" />
<input type="radio" name="size" value="m" />

<input type="checkbox" name="skills" value="html" />
<input type="checkbox" name="skills" value="css" />
```

## How do file uploads work in forms?

Use `input type="file"` and set form `enctype="multipart/form-data"` for actual file upload.

```html
<form action="/upload" method="post" enctype="multipart/form-data">
  <label for="resume">Resume</label>
  <input id="resume" name="resume" type="file" accept=".pdf,.doc,.docx" />
  <button type="submit">Upload</button>
</form>
```

> [!WARNING]
> `accept` is only a hint to browser. Server must verify file type, size, and content.

## Verified Sources

- [MDN HTML forms and constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Constraint_validation)
- [MDN input element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input)
- [MDN HTML elements reference, forms](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [W3Schools HTML Forms](https://www.w3schools.com/html/html_forms.asp)
- [W3Schools HTML Input Types](https://www.w3schools.com/html/html_form_input_types.asp)

