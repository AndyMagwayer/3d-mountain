# 3d-mountain

## Isolate canvas initialization

[script.js](script.js) creates a `THREE.WebGLRenderer`, inserts its canvas into the body and attaches `OrbitControls` to that canvas. If imports resolve but the scene is blank, check for a renderer error and confirm the canvas appears before adjusting terrain data or input settings.
