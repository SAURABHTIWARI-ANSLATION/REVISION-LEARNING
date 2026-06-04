# 06. Accessibility and ARIA

## What is Accessibility, A11Y?

Accessibility means building websites that people with different abilities can use, including users with screen readers, keyboard-only navigation, low vision, motor limitations, cognitive differences, or temporary limitations.

> [!TIP]
> A11Y = Accessibility. There are 11 letters between A and Y.

## Why is accessibility important?

- It makes products usable for more people.
- It improves keyboard navigation and form clarity.
- It often improves SEO and HTML quality.
- It reduces legal and business risk.
- It is simply good engineering.

## What are ARIA attributes?

ARIA, Accessible Rich Internet Applications, adds accessibility semantics when native HTML cannot express a custom UI.

Examples:

- `aria-label`
- `aria-labelledby`
- `aria-describedby`
- `aria-expanded`
- `aria-hidden`
- `aria-invalid`

> [!IMPORTANT]
> First rule: use native semantic HTML when possible. `button` is better than `div role="button"` because native button already has keyboard behavior.

## What is `aria-label`?

`aria-label` provides an accessible name directly as text when no visible label exists.

```html
<button aria-label="Close dialog">X</button>
```

Use it for icon-only buttons or controls jahan visible text nahi hai.

## What is `aria-labelledby`?

`aria-labelledby` points to existing visible text that labels the element.

```html
<h2 id="billing-title">Billing address</h2>
<section aria-labelledby="billing-title">
  ...
</section>
```

> [!TIP]
> Prefer `aria-labelledby` when good visible text already exists. Isse label duplicated nahi hota.

## What is `aria-describedby`?

`aria-describedby` points to extra descriptive/help/error text.

```html
<label for="password">Password</label>
<input id="password" aria-describedby="password-help" />
<p id="password-help">Use at least 8 characters.</p>
```

`aria-label` names the control. `aria-describedby` gives additional details.

## What is the `role` attribute?

`role` tells assistive technologies what an element represents when native HTML does not provide that meaning.

```html
<div role="alert">Payment failed. Try again.</div>
```

> [!WARNING]
> Role sirf meaning add karta hai. Behavior automatically add nahi hota. `div role="button"` ko keyboard support manually chahiye.

## What is screen reader accessibility?

Screen reader accessibility means content has correct names, roles, states, order, and relationships so screen reader users can understand and operate the page.

Good examples:

- Proper headings
- `label` connected to input
- Useful `alt`
- Landmarks like `main`, `nav`, `header`
- Keyboard focus visible

## Why is the `alt` attribute important?

`alt` provides text alternative for images.

```html
<img src="chart.png" alt="Sales increased by 24 percent in Q2" />
```

If image is decorative:

```html
<img src="divider.png" alt="" />
```

> [!IMPORTANT]
> Bad alt: `image` or `photo`. Good alt describes purpose/context.

## How do semantic tags improve accessibility?

Semantic tags create meaningful landmarks and structure. Screen reader users can jump to `main`, `nav`, headings, and sections.

```html
<main>
  <h1>Dashboard</h1>
  <section>
    <h2>Orders</h2>
  </section>
</main>
```

## Difference between ARIA and Semantic HTML?

| Semantic HTML | ARIA |
| --- | --- |
| Native meaning and behavior | Adds accessibility info |
| Better default support | Useful for custom widgets |
| Example: `button`, `nav`, `main` | Example: `aria-expanded`, `role="tab"` |

> [!TIP]
> Best answer: Semantic HTML first, ARIA only when native HTML is not enough.

## What are landmarks in HTML?

Landmarks are major page regions that help assistive tech navigate.

Common landmarks:

- `header`
- `nav`
- `main`
- `aside`
- `footer`
- `form` with accessible name
- `section` with accessible name may become a region

```html
<nav aria-label="Primary navigation">...</nav>
<main>...</main>
<aside>...</aside>
```

## How do you make forms accessible?

- Use `label` for every input.
- Connect `label for` to input `id`.
- Use `fieldset` and `legend` for grouped controls.
- Use clear error messages.
- Connect help/error text with `aria-describedby`.
- Do not rely only on placeholder.

```html
<label for="email">Email</label>
<input id="email" type="email" aria-describedby="email-error" />
<p id="email-error">Enter a valid email address.</p>
```

## How do you improve keyboard navigation?

- Use native interactive elements: `button`, `a href`, `input`, `select`.
- Keep logical DOM order.
- Show visible focus styles.
- Avoid keyboard traps.
- Use `tabindex` carefully.

## What is `tabindex`?

`tabindex` controls whether and how an element participates in keyboard tab order.

| Value | Meaning |
| --- | --- |
| `0` | Element is focusable in natural order |
| `-1` | Programmatically focusable, skipped by Tab |
| Positive number | Custom tab order, usually avoid |

```html
<div tabindex="0">Focusable custom region</div>
<div tabindex="-1" id="error-summary">Error summary</div>
```

> [!WARNING]
> Avoid positive tabindex. It creates confusing tab order and maintenance issues.

## Verified Sources

- [MDN ARIA overview](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
- [MDN WAI-ARIA roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles)
- [MDN WAI-ARIA basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/WAI-ARIA_basics)
- [W3C Using ARIA](https://www.w3.org/TR/using-aria/)
- [W3Schools Accessibility Tutorial](https://www.w3schools.com/accessibility/)

