# 08. LocalStorage vs SessionStorage vs Cookies

## What is LocalStorage?

`localStorage` stores key/value string data in browser for an origin. Data persists even after browser close and reopen.

```js
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
localStorage.removeItem("theme");
```

> [!TIP]
> Use localStorage for non-sensitive user preferences like theme, layout choice, or draft UI settings.

## What is SessionStorage?

`sessionStorage` stores key/value string data for one browser tab/session. Closing tab clears it.

```js
sessionStorage.setItem("currentStep", "2");
```

Use cases: multi-step forms, temporary tab-specific state.

## What are Cookies?

Cookies are small pieces of data stored by browser and sent with HTTP requests to matching server/domain.

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

Client-side JavaScript can read non-HttpOnly cookies through `document.cookie`, but authentication cookies should usually be `HttpOnly`.

## Difference between LocalStorage and SessionStorage?

| Feature | localStorage | sessionStorage |
| --- | --- | --- |
| Lifetime | Persists after browser restart | Clears when tab closes |
| Scope | Same origin | Same origin + tab/session |
| API | Storage API | Storage API |
| Sent to server automatically | No | No |

## Difference between LocalStorage and Cookies?

| Feature | localStorage | Cookies |
| --- | --- | --- |
| Sent with every request | No | Yes, for matching domain/path |
| Size | Usually larger, browser dependent | Small, commonly around 4KB per cookie |
| JS access | Yes | Only if not `HttpOnly` |
| Best use | Client-only preferences/cache | Server sessions, auth identifiers, tracking consent |

> [!IMPORTANT]
> Cookies are HTTP-aware. localStorage is only browser-side storage.

## Which storage survives browser restart?

- `localStorage`: yes, normally survives.
- `sessionStorage`: no, tab/session close par clear.
- Persistent cookies: yes until expiry.
- Session cookies: until browser session ends.

## Storage size limits of Cookies vs LocalStorage?

Approximate practical answer:

- Cookies: small, commonly around 4KB per cookie, browser implementation dependent.
- localStorage/sessionStorage: usually several MB per origin, browser dependent.

> [!WARNING]
> Exact quotas vary by browser, device, private mode, and storage pressure. Interview me "browser dependent" zaroor bolna.

## When should Cookies be used?

Use cookies when server needs data on each request.

Common use cases:

- server session ID
- authentication refresh/session cookie
- consent preferences
- A/B test bucket

Secure cookie example:

```http
Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

## When should LocalStorage be avoided?

Avoid localStorage for:

- access tokens
- passwords
- secret user data
- large datasets
- highly dynamic data that affects performance

Reason: any JavaScript running on the page can access localStorage. XSS vulnerability ho to token/data leak ho sakta hai.

## Are LocalStorage values secure?

No. localStorage is not secure storage for secrets. It is origin-scoped, but readable by JavaScript on that origin.

> [!TIP]
> Interview answer: localStorage is convenient but not secure for sensitive data. For auth sessions, prefer secure, `HttpOnly`, `Secure`, `SameSite` cookies plus server-side protections.

## Example: storing non-sensitive preference

```html
<button id="darkMode">Dark mode</button>
```

```js
const button = document.querySelector("#darkMode");

button.addEventListener("click", () => {
  localStorage.setItem("theme", "dark");
  document.documentElement.dataset.theme = "dark";
});
```

## Verified Sources

- [MDN Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [MDN document.cookie](https://developer.mozilla.org/en-US/docs/Web/API/Document/cookie)
- [MDN Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- [W3Schools Web Storage](https://www.w3schools.com/html/html5_webstorage.asp)
- [W3Schools Cookies](https://www.w3schools.com/js/js_cookies.asp)

