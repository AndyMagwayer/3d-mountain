# 3d-mountain

## Test what happens when the viewport changes

The resize handler in [script.js](script.js) resizes the renderer, updates `camera.aspect` and then refreshes the projection matrix. A useful regression test is to resize from a wide canvas to a tall one without changing the orbit angle. If the viewport stretches without the expected framing change, check both the renderer size and camera aspect.
