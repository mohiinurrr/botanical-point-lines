# Botanical Point-Lines Studio

An interactive WebGL piece that renders flowers entirely as glowing point clouds and fine line work. Every petal, stem, leaf and stamen is generated procedurally in JavaScript, with no models, textures, images or libraries. Switch between seven bouquets and watch each one unfurl from a single bud.

Single file. Zero dependencies. Just open `index.html`.

## Features

- **Seven scenes:** Lily, Rose, Spider Lily, Sunflower, Lavender, Hydrangea and a Mixed Bouquet combining all six species.
- **Fully procedural geometry:** petals are parametric surfaces sampled into tens of thousands of colored points, shaded with a simple diffuse light.
- **Three layers of line work:**
  - fine cilia and hairs on petal edges
  - continuous stamen filaments
  - faint gossamer connection lines drawn behind the flowers
- **Bloom transitions:** the current flower folds closed, the next one is generated, then it spirals open with a staggered ease-out-back unfurl.
- **Living motion:** a layered flow-noise field in the vertex shader keeps every point gently drifting.
- **Deterministic output:** a seeded random number generator (`20261110`) means every flower looks the same on every load.
- **Touch friendly:** drag to orbit, pinch to zoom, and a scrollable pill selector for phones.

## Quick start

No build step is required.

```bash
git clone https://github.com/<your-username>/botanical-point-lines.git
cd botanical-point-lines
```

Then either open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

> If you keep the file under a different name, such as `botanical-point-lines.html`, adjust the paths above.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Switch flower | Pill buttons, ← → ↑ ↓, or keys `1`–`7` | Tap a pill |
| Orbit / tilt | Move the mouse, or click and drag | Drag |
| Zoom | Mouse wheel | Pinch |
| Pause animation | `Space` | n/a |

Number keys map to: `1` Lily, `2` Rose, `3` Spider Lily, `4` Sunflower, `5` Lavender, `6` Hydrangea, `7` Mixed Bouquet.

## How it works

The code is organized into sections inside one HTML file:

1. **WebGL context and math utilities:** seeded RNG, vector helpers and a local coordinate `frame()` used to place every part of every flower.
2. **Shared helpers:** `addStem`, `addLeaf`, `addConnections` and `petalSurface`.
3. **Species builders:** one function group per flower, each followed by a `build…Scene()` that composes the arrangement.
4. **Shaders and render loop:** a vertex shader handles the bloom unfurl, drift noise, hair motion and perspective, and the loop draws in three passes.

### Petal model

`petalSurface(o)` builds a petal from a handful of parameters: length, width, cup angle (`phi0`, `a1`, `a2`), side curl (`k`), ruffle amplitude and frequency (`ruf`, `fr`), twist, bend and a central keel. Species differ mostly by the parameters they pass in:

- **Lily:** six reflexed, spotted tepals with stamens and a pistil.
- **Rose:** 20–24 petals placed at the golden angle, cupped tighter toward the center.
- **Spider lily:** narrow, heavily ruffled tepals with long curved filaments.
- **Sunflower:** a Fibonacci-spiral disc with two layers of ray petals.
- **Lavender:** whorled floret spikes along curved stalks.
- **Hydrangea:** domed heads of four-sepal florets.

### Data layout

Geometry is accumulated into four flat arrays, uploaded as `Float32Array` buffers with 11 floats per vertex:

```
position (3) | color (3) | hair vector (3) | seed (1) | tip flag (1)
```

### Render passes

1. **Opaque points:** depth-tested point cloud for all surfaces.
2. **Blended lines:** gossamer connections, stamen filaments and cilia, drawn with depth writes off.

## Customization

- **Change the look of a flower:** edit the palette objects (`C`, `pal`, `palettes`) inside each `add…` function.
- **Change density:** point counts such as `nPts`, `nDiscPts` and the `n` option on `addLily` trade detail for load time and frame rate.
- **Reshape petals:** tweak the parameters in each species' `o = { ... }` object.
- **Change the framing:** adjust `camW`, `camY`, `spanX` and `spanY` in `FLOWER_META`.
- **Change the layout:** edit the `build…Scene()` functions to move, add or remove blooms.
- **Get different random variation:** change the seed passed to `seedRng(...)` in `applyFlowerGeometry`.
- **Add a new flower:**
  1. Write an `addMyFlower()` function and a `buildMyFlowerScene()` function.
  2. Add an entry to `FLOWER_META`.
  3. Add a matching `<button class="pill" data-flower="myflower">` in the HTML.

## Performance notes

- The device pixel ratio is capped at 2.
- The heaviest scenes (Spider Lily, Mixed Bouquet) generate the most points, so the first build can take a moment on slower devices.
- If frame rate is low, reduce the point counts listed above.

## Browser support

Requires WebGL 1.0, available in all current versions of Chrome, Edge, Firefox and Safari, including iOS and Android browsers.

## License

Add your preferred license here, for example MIT.
