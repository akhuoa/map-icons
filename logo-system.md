# ABI logo system

## Rules
- Colour: #8300bf only, plus white/black/gray or tints and shades of #8300bf. Tints used: #e3c7f2, #bf85dd (on the tile), #ad4fd9, #5c0086 (mark).
- Style: one very simple glyph made from basic shapes on a 64×64 grid, kept inside roughly 11–53 px. Glyphs should feel balanced.
- Reference images the user shares are inspiration only: take the idea from them, don't copy them literally.
- When a glyph needs iteration, show a few variants side by side (full size + 16px) and let the user pick.
- Tile: #8300bf rounded square (rx 14) with a white glyph. Mark: purple glyph on a transparent background.

## Per-app output (one folder per repo slug)
logo.svg, favicon.svg, logo-mark.svg, favicon.ico (16/32/48), apple-touch-icon.png (180, full-bleed), icon-192.png, icon-512.png, icon-maskable-512.png (full-bleed, glyph scaled to 0.78), manifest.webmanifest, head-snippet.html

## Glyphs (Dec 2026)
| Repo | Glyph |
|---|---|
| flatmapvuer | folded map, three panels with the middle one tinted |
| map-sidebar | window with a solid left sidebar |
| map-utilities | 2×2 set of shapes: square, circle, triangle, square |
| mapcore-gallery | picture frame with a mountain and sun cut out |
| mapintegratedvuer | hub node linked to four satellite nodes |
| plotvuer | 3×3 heatmap grid of rounded cells in white and two purple tints. Replaced the rising bars (plotvuer shows CSV data as Plotly line/scatter charts and heatmaps, not bars). The user picked this over line, two-line and scatter charts on axes. |
| scaffoldvuer | isometric cube with three shaded faces |
| simulationvuer | smooth sine wave under a hump-shaped envelope, with the small end lobes trimmed off (two big swings each way). The user picked this over a play button, a figure-eight attractor, zigzag traces and an ECG-style spike, though they also liked the ECG spike. |
| svg-sprite | stacked layers |

Generator: claude/make_icons.py (rsvg-convert + Pillow). To add an app, add a GLYPHS entry and re-run it.
