# 07. HTML5 APIs

## What new features were introduced in HTML5?

HTML5 introduced modern semantic elements, form improvements, native media, graphics, and browser APIs.

Examples:

- Semantic tags: `header`, `footer`, `main`, `section`, `article`, `nav`
- Media: `audio`, `video`, `track`
- Graphics: `canvas`, inline `svg`
- Forms: new input types and validation attributes
- Storage: `localStorage`, `sessionStorage`
- APIs: Geolocation, History, Drag and Drop, Web Workers, File API, etc.

> [!IMPORTANT]
> Strictly speaking, many "HTML5 APIs" are Web APIs. Interview me ye bolna safe hai: HTML5 era brought many browser APIs along with HTML improvements.

## What is the Geolocation API?

Geolocation API asks user permission and returns approximate device location.

```js
navigator.geolocation.getCurrentPosition((position) => {
  console.log(position.coords.latitude, position.coords.longitude);
});
```

Use cases: maps, delivery, nearby stores.

> [!WARNING]
> Requires user permission and usually secure context, HTTPS.

## What is the Drag and Drop API?

Drag and Drop API lets users drag items and drop them into valid targets.

```html
<div draggable="true">Drag me</div>
```

```js
dropZone.addEventListener("dragover", (event) => {
  event.preventDefault();
});

dropZone.addEventListener("drop", (event) => {
  event.preventDefault();
  console.log("Dropped");
});
```

Use cases: file upload zones, kanban boards, sortable lists.

## What is the Web Storage API?

Web Storage stores key/value pairs in browser using `localStorage` and `sessionStorage`.

```js
localStorage.setItem("theme", "dark");
console.log(localStorage.getItem("theme"));
```

## What is the History API?

History API lets JavaScript update browser history and URL without full page reload.

```js
history.pushState({ page: "profile" }, "", "/profile");
```

Use cases: single-page apps, filters, route changes.

## What is the Clipboard API?

Clipboard API reads/writes clipboard data with permission/security rules.

```js
await navigator.clipboard.writeText("Copied text");
```

Use cases: copy buttons, share links, code snippets.

## What is the Fullscreen API?

Fullscreen API displays an element in fullscreen mode.

```js
await document.querySelector("video").requestFullscreen();
```

Use cases: video players, games, presentations.

## What is the Web Workers API?

Web Workers run JavaScript in a background thread so heavy tasks do not block the UI.

```js
const worker = new Worker("worker.js");
worker.postMessage({ action: "start" });
```

Use cases: calculations, parsing, image processing.

> [!TIP]
> Interview line: Web Workers help keep UI responsive by moving CPU-heavy work off the main thread.

## What is the File API?

File API lets web apps access file metadata/content selected by user, commonly through `input type="file"` or drag/drop.

```html
<input id="resume" type="file" />
```

```js
resume.addEventListener("change", () => {
  const file = resume.files[0];
  console.log(file.name, file.size, file.type);
});
```

## What is the Notification API?

Notification API can show system notifications after user permission.

```js
const permission = await Notification.requestPermission();

if (permission === "granted") {
  new Notification("Revision reminder", {
    body: "Practice top 20 HTML questions.",
  });
}
```

> [!WARNING]
> Notifications need permission and should be used respectfully. Spam UX ko damage karta hai.

## Verified Sources

- [MDN Web APIs index](https://developer.mozilla.org/en-US/docs/Web/API)
- [MDN Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [W3Schools HTML Web APIs](https://www.w3schools.com/html/html5_api_whatis.asp)

