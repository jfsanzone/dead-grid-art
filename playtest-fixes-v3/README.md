# Dead Freight - playtest fixes v3: zombies (2026-12-01)

**Preview only. Nothing is published.** v3 replaces the anim-v1 and v1 zombie sheets; v2 was not shipped. `playtest-fixes-v1/` and `playtest-fixes-v2/` are untouched. The spec is **`playtest-fixes-v3.json`**, in the same format as v2: drop-in anim-v1-style `sheets` entries plus per-type `types` data.

## What v3 does
- **Scale:** re-rendered through the original anim-v1 rig, not upscaled. **Drifter 1.30x, Howler 1.30x, Bulwark 1.35x, Sprinter 1.45x** of anim-v1.
- **Value:** about halfway between v1 and v2, carried mostly by the **skin**.
  - The skin is region-grown from the grey-green pixels into their olive shadow tones, then lifted and set to a clearly grey-green hue.
  - The clothing hues stay saturated and close to the originals (rust jacket, mid-blue denim, red vest, blue dress, red gingham) and are lifted only slightly.
  - A local-contrast term keeps the deep cel shadow steps.
  - Per-type parameters are in `types.<t>.relight`.
- **Separation:**
  - the #2A1A10 outline is kept, with +1 px @2x outside it (about 1.5 px at 1x), as in v2;
  - the cool grey rim (206,228,236) is kept, upper-right;
  - new: a faint darker contact ellipse under the feet, baked into the shadow sheets. Draw shadows exactly as before.
- **Checks:** no gore and no cyan. The automated pass confirmed there is no cyan.
- **Unchanged from anim-v1:** the 8x8 layout (down, up, left, right, downleft, downright, upleft, upright), foot-point pivot, mirrored rows, hitFrames, shadow pivot (cx,40) and draw order.

## Heights vs Jess (154.8 px above the foot point @2x), hit radius, HP bar (world px)
| type | factor | height @2x | **v3 vs Jess** | v1 vs Jess | hit radius | HP-bar offset from the foot |
|---|---|---|---|---|---|---|
| Drifter | 1.3 | 147.1 | **0.95x** | 0.91x | 17.6 | (0,-88.5) |
| Sprinter | 1.45 | 138.6 | **0.9x** | 0.77x | 19.7 | (0,-84.0) |
| Howler | 1.3 | 152.8 | **0.99x** | 0.94x | 13.8 | (0,-91.5) |
| Bulwark | 1.35 | 162.6 | **1.05x** | 0.97x | 23.9 | (0,-96.5) |

Hit radius and HP bar are estimated from the sprites. If you already have anim-v1 values, multiplying them by the type's factor gives the same intent.

## Cells, pivots, timing, reach (@2x; 1x is exactly half)
| sheet | cell | pivot | shadow cell / pivot | worldPxPerCycle -> fps | reach up / side | side standoff |
|---|---|---|---|---|---|---|
| drifter-walk | 120x188 | (60,173) | 190x80 / (60,40) | 23.3 -> 7.68 |  |  |
| drifter-attack | 200x196 | (100,187) | 272x82 / (100,40) |  | 82.8 / 46.6 | 76.6 |
| sprinter-walk | 144x188 | (72,165) | 214x80 / (72,40) | 52.8 -> 9.66 |  |  |
| sprinter-attack | 224x224 | (112,215) | 306x86 / (112,40) |  | 94.1 / 51.2 | 81.2 |
| howler-walk | 120x196 | (60,181) | 192x82 / (60,40) | 22.4 -> 7.68 |  |  |
| howler-attack | 192x200 | (96,192) | 266x82 / (96,40) |  | 85.1 / 44.0 | 74.0 |
| bulwark-walk | 200x208 | (100,193) | 276x84 / (100,40) | 28.7 -> 6.68 |  |  |
| bulwark-attack | 288x244 | (144,238) | 376x88 / (144,40) |  | 98.9 / 54.7 | 84.7 |

- **Walk timing:** gameplay speed is unchanged. Use `fps = speed * 8 / worldPxPerCycle` (no foot sliding).
- **Attack:** 8 frames at 10 fps, hitFrames as in anim-v1. Full per-direction reach is in the JSON.
- **Standoff:**
  - Side rows: reach + 38 - 8 (barricade l1).
  - Up/down/diagonal: the stop distance is in each attack entry's `standoffNote`.

## Luminance vs the road (Rec.601 luma 0-255)
- **Body** = sprite pixels without the outline (alpha > 128, eroded 3 px), averaged over all 64 walk frames, back views included.
- **Skin** = the grey-green skin pixels only.
- **Road** = map-v12 road band: 129.9 by day, 74.8 at dusk (dusk = multiply 0.55/0.58/0.75 on both).

| type | anim-v1 body | v1 body | **v3 body day (vs road)** | **v3 body dusk (vs road)** | v3 skin day (vs road) | skin share of body |
|---|---|---|---|---|---|---|
| Drifter | 61.2 | 83.7 | **109.4 (-20)** | **64.7 (-10)** | 150.0 (+20) | 19% |
| Sprinter | 89.1 | 116.2 | **139.2 (+9)** | **81.3 (+6)** | 165.6 (+36) | 56% |
| Howler | 86.7 | 113.2 | **132.7 (+3)** | **78.1 (+3)** | 154.7 (+25) | 50% |
| Bulwark | 55.1 | 74.6 | **104.3 (-26)** | **60.6 (-14)** | 127.9 (-2) | 16% |

**The target is only partly met.**
- **Sprinter:** body +9 by day and +6.5 at dusk, so it is close.
- **Howler:** about level with the road (+3).
- **Drifter and Bulwark:** the body stays below the road (-20 / -26 by day).
- **Why:** their skin is only 16-19% of the body. The rest is denim, a rust jacket, plaid and dark pants, and saturated mid-blue or rust has a luma of only about 90-110. That ceiling is why v2 had to go pastel to pass.
- **What does pass:** the skin itself is above the road for the Drifter (+20), Sprinter (+36) and Howler (+25) by day. The Bulwark's skin is the exception at -2: its skin is a darker olive to begin with.
- **The read in practice:** separation comes from the skin, the heavier outline, the rim and the contact shadow rather than from overall body brightness. See the contact sheets.

## Contact sheets
- `contact-zombies-v3-animv1-v1-v3.png`: anim-v1 | v1 | v3, next to Jess on the map-v12 road, day + dusk, facing down + left, @2x.
- `contact-zombies-v3-ingame-scale.png`: anim-v1 | v1 | v3 pasted onto playtest screenshots 05 (day) and 10 (dusk grade), at desktop 1920 scale (1.33 px per world px, 1:1) and phone 844x390 scale (0.59 px per world px, shown 2x).
- `contact-zombies-v3-sheets.png`: all 8 sheets.

## Files
- `zombies/<type>-<walk|attack>@2x.png` and `zombies/1x/`
- `zombies/shadows/<type>-<kind>-shadow@2x.png` and `zombies/shadows/1x/`

32 PNGs in total. Automated QC: sheet size = 8 x cell, nothing touching any cell edge (no clipping), no empty cells, no stray alpha below 3, no RGB under alpha 0, no cyan, no magenta.

Scripts are in `work/`: `zbuild3.py` (rig build), `relight4.py`, `zparams.json`, `measure.py`, `make_json.py`, `make_readme.py`, `sheet_v2.py` / `sheet_ingame.py` (they draw the v3 sheets), `clean_png.py` and `qc_png.py`.
