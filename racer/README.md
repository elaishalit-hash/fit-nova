# Cinder Coast

An original 3D arcade street racer in one file. Open `index.html` through any local web server
(for example `python3 -m http.server`) and play. It loads three.js r128 from cdnjs and two Google Fonts.

- Nine events on three courses: circuit races, time trials with a ghost, and warden getaways
- Four cars, paint and upgrades, bought with prize money; progress is kept in `localStorage`
- Keyboard, gamepad and touch

| Action | Keys |
| --- | --- |
| Drive | Arrows or WASD |
| Drift | Hold Space in a turn |
| Nitro | Shift or N |
| Look back / camera / reset | B / C / R |
| Pause / music | Esc or P / M |

Cars, courses, events and prices are the tables at the top of the script (`CARS`, `COURSES`, `EVENTS`).

## Graphics

WebGL 2 browsers get an HDR pipeline; others fall back to plain forward rendering. All of it is in the `gfx` section of the script.

| Feature | How |
| --- | --- |
| Normal and roughness maps | Tiling fractal noise generated at load, sampled in world space |
| Directional shadows | Two texel-snapped cascades, cross-faded, aligned with the visible sun |
| Ambient occlusion | Half-resolution, from depth, edge-aware blur |
| Car paint | Metallic flake under a clear coat, on smooth lofted bodies |
| Planar reflection | Mirrored camera about the road under the player, masked by puddles |
| Volumetric fog | Ray march that samples both shadow cascades, plus headlight beams at night |
| Motion blur | Per-pixel velocity from the camera and from each nearby car |
| Bloom and tone mapping | Six-level pyramid, then an ACES filmic curve |

The Graphics panel has presets and a switch for each effect. Auto lowers detail if the game runs slowly.
