# 3d-mountain

Open [index.html](index.html) to inspect this browser exercise.

## Keep OrbitControls updates inside the frame loop

[script.js](script.js) enables damping and automatic rotation on `OrbitControls`, then calls `controls.update()` inside `animationLoop` before rendering. If refactoring toward on-demand rendering, do not assume that pointer events alone will keep these effects moving. Damping and auto-rotation depend on repeated updates; use a static render strategy only when those continuous behaviors are intentionally disabled.
