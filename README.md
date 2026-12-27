# 3d-mountain

Open [index.html](index.html) to inspect the browser exercise.

## Keep terrain framing separate from scene scale

[script.js](script.js) creates a perspective camera with a 30-degree field of view and places it at `(0, 4, 4)`. The 6-by-4 plane is rotated into a horizontal terrain separately. For a tighter view in a derivative, compare the same terrain with a smaller camera FOV and update the projection matrix; avoid changing plane dimensions just to zoom in, because they also change the geometry sampled by simplex noise. This is a source-level check, not a rendered test of the current entry page.
