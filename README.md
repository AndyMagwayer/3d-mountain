# 3d-mountain

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Recalculate terrain normals after changing the geometry

[script.js](script.js) offsets each plane vertex along local Z, then calls `geometry.computeVertexNormals()` before rotating the mesh into place. If moving the displacement into a runtime control, recompute the normals after the position updates so the directional light reflects the new slopes; use a fixed camera angle to compare.
