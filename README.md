# 3d-mountain

Open [index.html](index.html) to inspect this browser exercise.

## Separate display resolution from terrain mesh resolution

[script.js](script.js) calls `renderer.setSize(innerWidth, innerHeight)` at initialization and resize but never chooses a renderer pixel ratio. Once the standalone module is actually wired into the HTML, compare the canvas backing-pixel dimensions with its CSS dimensions on a high-DPI screen. Raising pixel ratio can sharpen the rendered contour texture without increasing geometry subdivisions, but it also increases pixel shading cost; cap the ratio deliberately in a derivative.
