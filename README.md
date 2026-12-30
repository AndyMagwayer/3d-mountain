# 3d-mountain

Source: [index.html](index.html).

## Keep material sidedness intentional when viewing from below

The terrain in [script.js](script.js) uses `THREE.DoubleSide` on its physical material. The displaced plane is rotated by -π/2 and has no solid underside geometry. In a derivative wired to the entry page, orbit below the plane and compare the result with `THREE.FrontSide`: a visible textured underside in the existing material is not terrain thickness. Choose sidedness based on whether viewing the scene from below is intended.
