# 09. Canvas vs SVG

## What is Canvas?

`canvas` is an HTML element used with JavaScript to draw graphics pixel by pixel.

```html
<canvas id="board" width="300" height="150"></canvas>
```

```js
const canvas = document.querySelector("#board");
const ctx = canvas.getContext("2d");

ctx.fillStyle = "green";
ctx.fillRect(20, 20, 120, 60);
```

> [!TIP]
> Canvas is like a drawing surface. Once you draw, individual shapes are not DOM elements.

## What is SVG?

SVG, Scalable Vector Graphics, is XML-based vector markup for 2D graphics. SVG elements exist in DOM and scale cleanly.

```html
<svg width="200" height="120" viewBox="0 0 200 120">
  <rect x="20" y="20" width="120" height="60" fill="green" />
</svg>
```

## Difference between Canvas and SVG?

| Feature | Canvas | SVG |
| --- | --- | --- |
| Type | Pixel/raster drawing surface | Vector markup |
| DOM nodes for shapes | No | Yes |
| Scaling | Can blur if not handled | Scales cleanly |
| Best for | Games, real-time graphics, image processing | Icons, charts, diagrams, maps |
| Event handling | Manual hit detection | Direct events on elements |
| Performance | Good for many fast redraws | Good for fewer interactive vector elements |

## When should Canvas be used?

Use Canvas when:

- many objects redraw frequently
- game or animation loop
- image editing/photo processing
- particles/visualizations
- real-time video frame processing

```js
function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.fillRect(Math.random() * 300, Math.random() * 150, 5, 5);
  requestAnimationFrame(draw);
}
draw();
```

## When should SVG be used?

Use SVG when:

- graphic must scale sharply
- elements need CSS styling
- elements need click/hover/focus individually
- icons, logos, diagrams, charts, maps
- accessibility labels matter per shape

```html
<svg role="img" aria-labelledby="chart-title" viewBox="0 0 100 50">
  <title id="chart-title">Simple bar chart</title>
  <rect x="10" y="10" width="20" height="30" />
  <rect x="40" y="20" width="20" height="20" />
</svg>
```

## Which performs better for animations?

It depends:

- Canvas often performs better for thousands of moving objects because it redraws pixels.
- SVG is great for moderate number of elements with CSS/DOM interactions.

> [!IMPORTANT]
> Best interview answer: performance depends on number of objects, animation frequency, interactivity, and browser/device.

## Which scales better on different screen sizes?

SVG scales better by default because it is vector-based. Canvas needs manual handling for resolution and device pixel ratio to avoid blur.

## Can JavaScript manipulate SVG?

Yes. SVG elements are DOM nodes.

```js
const rect = document.querySelector("rect");
rect.setAttribute("fill", "blue");
rect.addEventListener("click", () => {
  rect.setAttribute("width", "80");
});
```

## Can Canvas elements be individually selected?

No. Shapes drawn on canvas are pixels, not DOM elements. You need to store object data yourself and implement hit detection manually.

## Real-world use cases of Canvas and SVG

| Use case | Better choice | Why |
| --- | --- | --- |
| Game with many moving sprites | Canvas | Fast redraw loop |
| Logo/icon | SVG | Sharp scaling |
| Interactive map regions | SVG | Individual elements/events |
| Photo filters | Canvas | Pixel manipulation |
| Data chart with tooltips | SVG or Canvas | SVG for normal charts, Canvas for huge datasets |
| Whiteboard app | Canvas | Free drawing and strokes |

## Verified Sources

- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [MDN SVG](https://developer.mozilla.org/en-US/docs/Web/SVG)
- [MDN HTML elements reference, canvas/svg](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [W3Schools HTML Canvas](https://www.w3schools.com/html/html5_canvas.asp)
- [W3Schools SVG Tutorial](https://www.w3schools.com/graphics/svg_intro.asp)

