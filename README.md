# PixelAnimate

> A browser studio for UV-mapped pixel art animation: swap skins, equipment and effects without redrawing every frame.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[Live demo](https://siddhu-123.github.io/pixelanimate/) · [Quick start](#quick-start) · [Known limitations](#known-limitations)

![PixelAnimate 3-panel inspector](docs/screenshots/inspector.png)

> **Unofficial fan project.** It is not affiliated with or endorsed by aarthificial or Astortion. The technique comes from the Astortion devlog; the code and pixel data here were written for this project.

| Skin Painter | Asset Importer & Baker | Engine Exporters |
|---|---|---|
| ![Skin painter](docs/screenshots/skin-painter.png) | ![Importer](docs/screenshots/importer.png) | ![Exporters](docs/screenshots/exporters.png) |

## At a glance

| | |
|---|---|
| **What** | Studio that separates pixel-art appearance from motion using UV maps and a lookup texture |
| **Stack** | React 19, TypeScript, Vite, Tailwind CSS 4, WebGL with Canvas 2D fallback |
| **Status** | Complete |
| **Run it** | `npm install && npm run dev` |

## How it works

Traditional pixel art needs every cel redrawn to change clothing, equipment or lighting. This project separates the **mesh/appearance** from the **bones/motion**, as 3D animation does:

1. **Source animation**: each pixel stores UV coordinates instead of colour — red = U, green = V, alpha = visibility.
2. **Lookup texture (skin)**: a small unwrapped texture (for example 32 × 32) holding hair, face, eyes, arms, device, torso, legs and boots.
3. **Shader**: samples the UV from the source frame, then samples the lookup texture at that UV to produce the final colour.
4. **Intermediate map**: because raw UV values look like dark pixels, animators draw with a high-contrast striped map; the importer bakes mapped frames into UV source textures.

## Features

- **3-panel synchronized inspector**: source UV frames, live result, and the lookup texture side by side.
- **UV inspection tools**: brightness boost for dark 0–31 values, and channel isolation for U, V or both.
- **Bidirectional cross-highlighting**: hover a sprite pixel to see its lookup coordinate, or hover the lookup to see every pixel that uses it.
- **Playback controls**: play, pause, step, 1–60 FPS, loop, flip, 1×–24× zoom, pixel grid and five viewport backgrounds.
- **Runtime effects**: AST-1 arm device toggle, angle-dependent accessories, mud accumulation and washing, and face/neck shadows.
- **Skin painter**: pencil, eraser, flood fill, eyedropper, line, rectangle and shading brushes with undo/redo and preset palettes.
- **Asset importer and UV baker**: correlates mapped cels against the map template with colour tolerance, reports unmatched pixels, and exports baked spritesheets.
- **Engine exporters**: Unity HLSL shader and C# postprocessor, Godot 4 shader, GameMaker shader and GML draw script.
- **CLI tools**: `scripts/bake_uv.py` and `scripts/generate_map.py` for headless baking and map generation.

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

```bash
git clone https://github.com/Siddhu-123/pixelanimate.git
cd pixelanimate
npm install
npm run dev
```

Open `http://localhost:5173`.

Build for production:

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

## Project structure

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

## Tech stack

- React 19 + TypeScript + Vite
- Tailwind CSS 4 with PostCSS
- lucide-react icons
- Canvas-based rendering and shader sampling in `src/engine` (WebGL with Canvas 2D fallback)
- Standalone Python tools with Pillow
- Deployed as static files to GitHub Pages

## Known limitations

- U/V values are stored in 8 bits, so lookup textures larger than 256 px wrap or clip (affects both `UVCompiler.ts` and `scripts/bake_uv.py`).
- `scripts/generate_map.py` builds its striped palette in HSV while the web app uses HSL, so maps from the two paths differ.
- The runtime-effects bar recreates its timers on every tick (performance only).

## Credits

- Original concept and devlog: **aarthificial** ([YouTube](https://youtu.be/HsOKwUwL1bE))
- Featured game: **Astortion**

## License

[MIT](LICENSE) © 2026 B S Siddhartha
