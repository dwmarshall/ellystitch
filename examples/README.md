# Example patterns

`moonlight-mushroom.yaml` draws a raspberry toadstool with cream spots,
minty grass, and golden stars. It is a complete pattern with real colors;
no templates, settings, or submodule checkout are required.

From the repository root, render it with:

```sh
make mesh TEMPLATE=examples/moonlight-mushroom.yaml OUTPUT=mushroom.png
```

Install the renderer dependencies with `python3 -m pip install -r requirements.txt`
if needed. Change the quoted hex colors under `colors` to recolor the pattern.
Each path connects `start: [x, y]` to `end: [x, y]`; x increases to the right,
and y increases downward. Paths render in order, so the cream spots cover the cap.
