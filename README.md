<a id="readme-top"></a>

<div align="center">

<h1>PixelAnimate</h1>

<p><b>A browser studio for UV-mapped pixel art animation: swap skins, equipment and effects without redrawing every frame.</b><br/>
It separates appearance from motion using a UV source frame and a small lookup texture, as 3D animation does.</p>

<p>
  <a href="https://siddhu-123.github.io/pixelanimate/"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#known-limitations">Known limitations</a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&amp;logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&amp;logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/status-complete-brightgreen" alt="Status: complete" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" />
</p>

</div>

<p align="center"><img src="docs/screenshots/inspector.png" alt="PixelAnimate three-panel inspector" width="900" /></p>

**Unofficial fan project.** It is not affiliated with or endorsed by aarthificial or Astortion. The technique comes from the Astortion devlog; the code and pixel data here were written for this project.

## Highlights

- **Appearance separated from motion.** Each source pixel stores UV coordinates — red = U, green = V, alpha = visibility — and a shader looks up its colour in a small unwrapped skin texture.
- **Hardware-accelerated preview.** A WebGL shader in `ShaderEngine` renders the result with a Canvas 2D fallback when WebGL is unavailable.
- **Bidirectional cross-highlighting.** Hover a sprite pixel to see its lookup coordinate, or hover the lookup to see every pixel that uses it.
- **Real import diagnostics.** `UVCompiler` matches mapped cels to a striped template with a configurable colour tolerance and reports unmatched pixels before baking UV spritesheets.
- **Ships engine-ready output.** Unity HLSL plus a C# postprocessor, a Godot 4 canvas-item shader, and a GameMaker shader with a GML draw script, plus headless Python tools.

## Features

### Inspect and play

- **3-panel synchronized inspector**: source UV frames, live result, and the lookup texture side by side.
- **UV inspection tools**: brightness boost for dark 0–31 values, and channel isolation for U, V or both.
- **Bidirectional cross-highlighting**: hover a sprite pixel to see its lookup coordinate, or hover the lookup to see every pixel that uses it.
- **Playback controls**: play, pause, step, 1–60 FPS, loop, flip, 1×–24× zoom, pixel grid and five viewport backgrounds.
- **Runtime effects**: AST-1 arm device toggle, angle-dependent accessories, mud accumulation and washing, and face/neck shadows.

### Author and import

- **Skin painter**: pencil, eraser, flood fill, eyedropper, line, rectangle and shading brushes with undo/redo and preset palettes.
- **Asset importer and UV baker**: correlates mapped cels against the map template with colour tolerance, reports unmatched pixels, and exports baked spritesheets.
- **Intermediate map workflow**: animators draw with a high-contrast striped map because raw UV values look like dark pixels; the importer bakes mapped frames into UV source textures.

### Export

- **Engine exporters**: Unity HLSL shader and C# postprocessor, Godot 4 shader, GameMaker shader and GML draw script.
- **CLI tools**: `scripts/bake_uv.py` and `scripts/generate_map.py` for headless baking and map generation.

<table>
  <tr>
    <td align="center"><b>Skin painter</b><br/><img src="docs/screenshots/skin-painter.png" alt="PixelAnimate skin painter" width="420" /></td>
    <td align="center"><b>Asset importer &amp; baker</b><br/><img src="docs/screenshots/importer.png" alt="PixelAnimate asset importer and baker" width="420" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Engine exporters</b><br/><img src="docs/screenshots/exporters.png" alt="PixelAnimate engine exporters" width="620" /></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
  A["Mapped animation cels"] --> B["UVCompiler with colour tolerance"]
  B --> C["Baked UV source spritesheet"]
  C --> D["WebGL shader with Canvas 2D fallback"]
  E["Lookup skin texture"] --> D
  D --> F["Rendered animation"]
  B --> G["Unmatched pixel diagnostics"]
  F --> H["Unity, Godot and GameMaker exporters"]
```

Traditional pixel art needs every cel redrawn to change clothing, equipment or lighting. Each source pixel carries UV coordinates instead of colour. The importer correlates mapped cels against the striped map template, bakes them into UV source textures and reports pixels it could not match. The shader samples UV from the source frame, then samples the lookup texture at that UV to produce the final colour. A small unwrapped texture — for example 32 × 32 — holds hair, face, eyes, arms, device, torso, legs and boots.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| 3-panel inspector | ✅ Done | Source, result and lookup panels |
| UV cross-highlighting | ✅ Done | Both directions with coordinate readout |
| Playback and viewport controls | ✅ Done | FPS, zoom, grid, backgrounds |
| Runtime effects | ✅ Done | Device, accessories, mud, water, shadows |
| Skin painter | ✅ Done | Brushes, palettes, undo/redo |
| Asset importer and UV baker | ✅ Done | Tolerance matching and diagnostics |
| Unity exporter | ✅ Done | Shader plus C# postprocessor |
| Godot 4 exporter | ✅ Done | CanvasItem shader |
| GameMaker exporter | ✅ Done | Fragment shader plus GML script |
| Python CLI tools | ✅ Done | Bake and map generation |
| Keyboard shortcuts and help | ✅ Done | See the table below |

## Quick start

Requires Node.js 22+.

1. Clone and run the dev server:

```bash
git clone https://github.com/Siddhu-123/pixelanimate.git
cd pixelanimate
npm install
npm run dev
```

2. Open `http://localhost:5173`.

3. Build for production:

```bash
npm run build
```

To deploy under a sub-path (as GitHub Pages does), set `BASE_PATH`, for example `BASE_PATH=/pixelanimate/ npm run build`. The workflow in `.github/workflows/pages.yml` does this on every push to `main`.

### Command line tools

Requires Python 3 with Pillow.

```bash
# Bake an animation into UV coordinates
python3 scripts/bake_uv.py --map map_template.png --input mapped_spritesheet.png --output baked_uv.png --tolerance 5

# Generate a new striped reference map
python3 scripts/generate_map.py --width 32 --height 32 --output my_map.png
```

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause animation |
| `←` / `→` | Step backward / forward by cel |
| `1` | Switch to 3-panel inspector |
| `2` | Switch to skin painter studio |
| `3` | Switch to asset importer and baker |
| `4` | Switch to engine exporters |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo in skin painter |

<details>
<summary><b>Project structure</b></summary>

```
src/
  App.tsx                  tab shell and keyboard shortcuts
  components/              inspector, skin painter, importer, exporters, effects bar
  engine/                  UV compiler, shader engine, effects, map generator
  data/                    default Alice frames and palettes
  utils/                   spritesheet and engine template export
engines/                   Unity, Godot and GameMaker shaders and scripts
scripts/                   Python bake/map tools and screenshot capture
docs/screenshots/          README images
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, Vite 8 |
| Styling | Tailwind CSS 4 with PostCSS, lucide-react icons |
| Rendering | Canvas-based rendering and shader sampling in `src/engine` (WebGL with Canvas 2D fallback) |
| CLI | Standalone Python tools with Pillow |
| Hosting | Static files deployed to GitHub Pages |

## Known limitations

- U/V values are stored in 8 bits, so lookup textures larger than 256 px wrap or clip (affects both `UVCompiler.ts` and `scripts/bake_uv.py`).
- `scripts/generate_map.py` builds its striped palette in HSV while the web app uses HSL, so maps from the two paths differ.
- The runtime-effects bar recreates its timers on every tick (performance only).

## Credits

- Original concept and devlog: **aarthificial** ([YouTube](https://youtu.be/HsOKwUwL1bE))
- Featured game: **Astortion**

## License

[MIT](LICENSE) © 2026 B S Siddhartha

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
