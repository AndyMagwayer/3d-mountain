# 3d-mountain

Open [index.html](index.html) to inspect the browser exercise.

## Make terrain comparisons reproducible

[script.js](script.js) constructs `new SimplexNoise()` without passing an explicit random source, then samples it for every vertex. There is no seed control in [index.html](index.html). For a derivative that compares lighting or resolution across repeat loads, introduce a controlled random source and use the same generated terrain in each comparison; otherwise terrain variation can obscure the change under evaluation. The current source provides no reproducibility control.
