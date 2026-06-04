# 11. Media and Graphics

## How do you embed video in HTML?

Use the `video` element with `controls`. Multiple `source` elements can provide formats.

```html
<video controls width="640" poster="/poster.jpg">
  <source src="/intro.webm" type="video/webm" />
  <source src="/intro.mp4" type="video/mp4" />
  Sorry, your browser does not support embedded videos.
</video>
```

> [!TIP]
> Add captions/subtitles with `track` for accessibility.

```html
<track kind="captions" src="/captions.vtt" srclang="en" label="English" />
```

## How do you embed audio in HTML?

```html
<audio controls>
  <source src="/lesson.mp3" type="audio/mpeg" />
  <source src="/lesson.ogg" type="audio/ogg" />
  Your browser does not support audio.
</audio>
```

## What is the `<picture>` element?

`picture` lets browser choose different image sources for art direction or format support. It wraps `source` elements and a required fallback `img`.

```html
<picture>
  <source media="(max-width: 700px)" srcset="/hero-mobile.jpg" />
  <source media="(min-width: 701px)" srcset="/hero-desktop.jpg" />
  <img src="/hero-desktop.jpg" alt="Student revising frontend notes" />
</picture>
```

## What is responsive image loading?

Responsive image loading means browser chooses the most suitable image based on viewport, pixel density, layout size, and network conditions.

```html
<img
  src="/card-800.jpg"
  srcset="/card-400.jpg 400w, /card-800.jpg 800w, /card-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, 400px"
  alt="HTML notes card"
/>
```

## Difference between `<img>` and `<picture>`?

| Element | Best for |
| --- | --- |
| `img` with `srcset`/`sizes` | Same image, different resolutions/sizes |
| `picture` | Different crop, format, or art direction |

> [!IMPORTANT]
> `picture` still needs an `img` inside. Without `img`, no image renders.

## What is lazy loading?

Lazy loading delays loading offscreen resources until they are near needed.

## What is `loading="lazy"`?

`loading="lazy"` is a browser hint to lazy-load images/iframes.

```html
<img src="/below-fold.png" alt="Example diagram" loading="lazy" />
```

> [!WARNING]
> Do not lazy-load the main hero/LCP image. It can make important first content slower.

## What is the `srcset` attribute?

`srcset` lists candidate images and descriptors so browser can choose best resource.

```html
<img
  src="/logo-1x.png"
  srcset="/logo-1x.png 1x, /logo-2x.png 2x"
  alt="Revision Learning"
/>
```

Width descriptor example:

```html
<img
  src="/photo-800.jpg"
  srcset="/photo-400.jpg 400w, /photo-800.jpg 800w"
  sizes="(max-width: 600px) 100vw, 600px"
  alt="Notebook on desk"
/>
```

## What is the `<canvas>` element?

`canvas` is a scriptable drawing surface for graphics, animations, games, charts, image manipulation, and video processing.

```html
<canvas id="chart" width="300" height="150"></canvas>
```

```js
const ctx = document.querySelector("#chart").getContext("2d");
ctx.fillRect(10, 10, 100, 50);
```

## What is SVG?

SVG is vector markup for scalable graphics. It can be inline in HTML.

```html
<svg viewBox="0 0 100 100" width="100" height="100" role="img">
  <circle cx="50" cy="50" r="40" fill="tomato" />
</svg>
```

## Practical Media Checklist

- Always write meaningful `alt`.
- Use `width` and `height` to reduce layout shift.
- Use `srcset` for responsive images.
- Use `picture` for different crops/formats.
- Add captions for videos when possible.
- Avoid autoplay with sound.
- Lazy-load below-fold images only.

## Verified Sources

- [MDN responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
- [MDN img element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
- [MDN HTML elements reference, media](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [MDN SVG](https://developer.mozilla.org/en-US/docs/Web/SVG)
- [W3Schools HTML Media](https://www.w3schools.com/html/html_media.asp)

