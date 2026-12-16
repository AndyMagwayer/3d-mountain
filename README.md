# 3d-mountain

## Terrain and contour lines

[script.js](script.js) displaces a plane with simplex noise. The canvas texture is a white stripe on blue, and the script writes terrain height into the texture’s V coordinate. The stripe repeat controls line spacing; the noise amplitude changes the terrain itself. These are independent edits to the scene module, not to the HTML import map.
