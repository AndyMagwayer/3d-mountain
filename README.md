# 3d-mountain

Open [index.html](index.html) to inspect the browser exercise.

## Know which world dimension controls height

The terrain starts as a 6×4 `PlaneGeometry` in [script.js](script.js). It receives its displacement in local Z, then `terrain.rotation.x = -Math.PI / 2` maps that local height direction to world Y. In a derivative with a vertical exaggeration control, scale or alter the local height field instead of scaling the whole ground-plane footprint. Inspect a side view after enabling the scene module; the 6×4 horizontal extent should stay unchanged.
