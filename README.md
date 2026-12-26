# 3d-mountain

Open [index.html](index.html) to inspect this browser exercise.

## Estimate terrain complexity before increasing resolution

In [script.js](script.js), `PlaneGeometry(6, 4, 150, 100)` creates 15,251 shared vertices and 30,000 triangles. Doubling both subdivisions produces 60,501 vertices and 120,000 triangles, before calculating normals or rendering. Use a frame-rate comparison at the same camera position when evaluating that change; the 6-by-4 world dimensions need not change to make the terrain denser.
