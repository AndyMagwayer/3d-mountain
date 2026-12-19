# 3d-mountain

## Why the light follows a camera move

The animation in [script.js](script.js) copies the camera position to a light before rendering. If rotating the scene shifts the highlights, this is expected even with unchanged terrain geometry. To evaluate terrain materials in a derivative, compare the same camera angle before and after editing.
