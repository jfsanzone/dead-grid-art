# Dead Freight - playtest fixes v1 (2026-12-01)

**Preview only. Nothing is published.** These are art fixes from the 2026-12-01 playtest (screenshots in `../../playtest-2026-12-01/`, especially 07, 08, 10, 11 and 14). All the specs are machine-readable in **`playtest-fixes-v1.json`**. Its entries are drop-in copies of the anim-v1, towers-aim-v1 and drone-strike-v2 entries, with only the changed values edited. File paths in it are relative to this folder.

- **Style:** cel-shaded, #2A1A10 outlines, grey-green zombies with no gore, and cyan only on powered gear (drone, bomb arming band, DRONE STRIKE word, Coupler's existing lights).
- **Scale:** world sprites are @2x (2 px per world px) with 1x copies. HUD and UI art is screen space at @1x/@2x/@3x, where @1x = CSS px. Anchors are px from the cell top-left. Offsets are px from the anchor, with y pointing down.

## Contact sheets
| item | sheet |
|---|---|
| 1 zombies | `contact-1-zombies-before-after.png` (old vs new next to Jess on the map-v12 road, day + dusk, down + left), `contact-1-zombies-sheets.png` (all 8 new sheets) |
| 2 drone | `contact-2-drone-compare.png` (v2 vs 1.4x next to Jess), `contact-2-drone-headings.png` (16 headings x 3 rotor frames + shadows) |
| 3 sentry | `contact-3-sentry-heads.png` (old vs new, 8 dirs, L1-L3, on their bases; orange label = changed) |
| 4 text/HUD | `contact-4-combat-text-hud.png` (words, numbers, atlases, skull states, ring sweep, phone 844x390 mock, readability spec) |
| 5 UI | `contact-5-ui.png` (build-spot loop on the map, button states, 5 portraits x 3 states, tray mock on screenshot 14) |

## Draw order (whole game)
1. ground: map, build-spot marker, scorch, unit shadows, drone shadow, bomb shadow
1. units y-sorted (zombies, heroes, towers base+head)
1. bomb
1. fx (explosion)
1. drone
1. floating combat text
1. HUD (skull timer badge with glow under it, panels, tray portraits, NEXT WAVE NOW)

---
## 1. Zombie readability - `zombies/` (replaces anim-v1 drifter/sprinter/howler/bulwark walk + attack)

**What I did:** I re-rendered the zombies through the original anim-v1 rig, not by upscaling, at a **uniform 1.25x of anim-v1**. I also relit them:
- the mids are lifted (gamma 0.84, +28%), while outlines and near-blacks are untouched;
- a subtle cool rim (206,228,236) sits 2-5 px inside the upper-right silhouette edge. It is a pale cool grey, not cyan.

**Height vs heroes:** heroes average 157 px above the foot point @2x. At 1.25x the Drifter is **0.90x** hero height, the Howler 0.94x and the Bulwark 0.96x. The Sprinter is 0.76x because it is a crouched runner; it would be about 0.9x standing.

**Unchanged from anim-v1:**
- 8 rows (down, up, left, right, downleft, downright, upleft, upright) x 8 frames;
- pivot = foot point, bottom-centre;
- mirrored rows, fps, hitFrames;
- shadow pivot (cx, 40), and shadows drawn under all sprites.

**Files:** `zombies/<type>-<walk|attack>@2x.png`, `zombies/1x/<type>-<kind>.png`, and `zombies/shadows/(1x/)<type>-<kind>-shadow(@2x).png`.

| sheet | before cell / pivot @2x | **after cell / pivot @2x** | shadow cell / pivot @2x | worldPxPerCycle |
|---|---|---|---|---|
| drifter-walk | 88x144 / (44,133) | **112x180 / (56,166)** | 180x80 / (56,40) | 22.4 |
| drifter-attack | 152x148 / (76,144) | **192x188 / (96,180)** | 262x80 / (96,40) | - |
| sprinter-walk | 96x128 / (48,114) | **128x160 / (64,142)** | 190x76 / (64,40) | 45.5 |
| sprinter-attack | 152x152 / (76,148) | **192x192 / (96,185)** | 264x80 / (96,40) | - |
| howler-walk | 88x148 / (44,139) | **112x188 / (56,174)** | 182x80 / (56,40) | 21.5 |
| howler-attack | 144x152 / (72,148) | **184x192 / (92,185)** | 256x80 / (92,40) | - |
| bulwark-walk | 144x152 / (72,143) | **184x192 / (92,179)** | 256x80 / (92,40) | 26.6 |
| bulwark-attack | 208x180 / (104,176) | **264x228 / (132,220)** | 346x86 / (132,40) | - |

1x values are exactly half. Nothing is clipped in any cell.

**Code changes Builder needs:**
- The stride is 1.25x longer. Gameplay speed stays the same, so use `fps = speed * 8 / worldPxPerCycle` with the new values (the walk plays slower, and the feet don't slide).
- Scale the hit/selection radius and the HP-bar offset by 1.25.
- Attack reach and standoff were re-measured (world px):
- drifter-attack: reach {'down': 0.0, 'up': 79.7, 'left': 44.9, 'right': 44.9, 'downleft': 7.1, 'downright': 7.1, 'upleft': 68.3, 'upright': 68.3} ; standoff L/R {'left': 74.9, 'right': 74.9}
- sprinter-attack: reach {'down': 0.0, 'up': 80.9, 'left': 44.1, 'right': 44.1, 'downleft': 8.7, 'downright': 8.7, 'upleft': 78.9, 'upright': 78.9} ; standoff L/R {'left': 74.1, 'right': 74.1}
- howler-attack: reach {'down': 0.0, 'up': 81.5, 'left': 42.0, 'right': 42.0, 'downleft': 8.6, 'downright': 8.6, 'upleft': 67.0, 'upright': 67.0} ; standoff L/R {'left': 72.0, 'right': 72.0}
- bulwark-attack: reach {'down': 0.0, 'up': 91.7, 'left': 50.6, 'right': 50.6, 'downleft': 11.5, 'downright': 11.5, 'upleft': 76.1, 'upright': 76.1} ; standoff L/R {'left': 80.6, 'right': 80.6}
- Vertical/diagonal stop distance: 42-50 world px from the barricade pivot.

---
## 2. Drone Strike at 1.4x - `drone-strike-1p4/` (replaces drone-strike-v2 drone, droneShadow, bomb, bombShadow)
I re-rendered it in 3D at 1.4x with the same model and camera, 16 headings x 3 rotor frames, so it is not an upscale. I checked all 16 headings: the 4 arms show in every one, and nothing is clipped.

| sprite | file | cell @2x | anchor @2x | 1x cell / anchor |
|---|---|---|---|---|
| drone | drone-16dir@2x.png (rows = heading 0..15, cols = 3 rotor frames, 24 fps) | **188x128** (v2 140x100) | **(94,77)** (v2 70,59) | 94x64 / (47,38.5) |
| droneShadow | drone-shadow-16dir@2x.png (16 frames left to right) | **188x124** (v2 144x96) | **(94,62)** | 94x62 / (47,31) |
| bomb | bomb-fall@2x.png (2 frames, 8 fps) | **80x112** (v2 56x80) | **(40,59)** | 40x56 / (20,29.5) |
| bombShadow | bomb-shadow@2x.png | **50x26** (v2 36x18) | **(25,13)** | 25x13 / (12.5,6.5) |
| explosion, scorch | reused unchanged from `../drone-strike-v2/` (they are sized by blast radius) | | | |

**Offsets:**
- Bomb spawnOffset @2x = **(0,34)** (v2 (0,25)); noseOffset @2x = **(0,25)** (v2 (0,18)).
- dropOffset2x (release point from the drone anchor, per heading): 0:(0.0,1.0), 1:(4.2,1.3), 2:(9.0,2.4), 3:(14.6,5.3), 4:(18.1,11.4), 5:(14.6,17.5), 6:(9.0,20.4), 7:(4.2,21.5), 8:(0.0,21.8), 9:(-4.2,21.5), 10:(-9.0,20.4), 11:(-14.6,17.5), 12:(-18.1,11.4), 13:(-14.6,5.3), 14:(-9.0,2.4), 15:(-4.2,1.3)
- dropGround2x (landing point from the drone ground point): 0:(0.0,-10.4), 1:(4.2,-10.1), 2:(9.0,-9.0), 3:(14.6,-6.1), 4:(18.1,-0.0), 5:(14.6,6.1), 6:(9.0,9.0), 7:(4.2,10.1), 8:(0.0,10.4), 9:(-4.2,10.1), 10:(-9.0,9.0), 11:(-14.6,6.1), 12:(-18.1,0.0), 13:(-14.6,-6.1), 14:(-9.0,-9.0), 15:(-4.2,-10.1)
- The 1x values are half. Heading pick, bank rule, timeline and fall easing are unchanged from v2.
- Suggested altitude is 78 world (v2 70), so the bigger drone clears the tower heads. The offsets don't depend on altitude.

---
## 3. Sentry heads, south-facing - `sentry-heads/` (replaces towers-aim-v1 sentry L1-L3 head sheets; keep the towers-aim-v1 bases)
- **Same as towers-aim-v1:** sheet layout (8 cells 192x208 in the order N, NE, E, SE, S, SW, W, NW), anchor (96,202), pivots (L1 (95,130.9), L2 (93.9,135.0), L3 (94,104.6)), and draw order base then head. Per-direction files are in `heads/` and 1x copies in `1x/` and `heads/1x/`.
- **L1/L2 S:** redrawn. The twin barrels now point at the camera, foreshortened, with a mantlet, collar rings, a lit muzzle lip and a dark bore. The receiver above is the original art, and the palette is sampled from the original barrels.
- **L1/L2 SE/SW:** muzzle faces with dark bores were added at the existing muzzle points.
- **L3:** unchanged. Its S frame already reads as a gatling face with 5-6 bores, and my 3D attempt read as a dark blob. It is shipped as a copy so the set is complete.
- **Muzzle points:** updated in the JSON (`sentryHeads.levels.lX.head.muzzle2x/1x`). Only S changed:
- L1: changed ['S', 'SE', 'SW']; S muzzles @2x [[9.5, 41.3], [-9.5, 41.3]]
- L2: changed ['S', 'SE', 'SW']; S muzzles @2x [[12.1, 35.0], [-10.9, 35.0]]
- L3: changed none; S muzzles @2x [[-0.5, 45.9]]

---
## 4. Floating combat text + HUD - `combat-text/`, `hud/`
**Word art** is Luckiest Guy (OFL) with a 3-band cel gradient, a thick #2A1A10 outline and a drop shadow, baked at @1x/@2x/@3x. The anchor is the centre.

| word | 1x | 2x | 3x |
|---|---|---|---|
| word-boom | [214, 110] | [428, 220] | [642, 330] |
| word-call-in | [156, 46] | [310, 94] | [466, 140] |
| word-drone-strike | [272, 46] | [542, 94] | [814, 140] |
| word-pounce | [162, 56] | [324, 110] | [486, 164] |

Where each word is used:
- BOOM! (fire, with a spiky burst, baked +6 deg tilt): drone-strike impact frame. It also works for the mortar at 0.8x.
- CALL IN (amber): above the hero.
- DRONE STRIKE (cyan, because the drone is powered gear): above the reticle.
- POUNCE (yellow-green, baked -4 deg tilt): Coupler's landing.

**Numbers:** glyph atlases in Lilita One (OFL). The glyphs are `0123456789+-`, one cell each, and the JSON gives `advance` per glyph.
- dmg = cream (normal damage).
- crit = orange, 1.36x size (crits / damage of 100 or more).
- salvage = gold. Draw `hud/salvage-icon` to the left at 1.1x digit cap height, with a 2 px gap @1x.

| atlas | cell 1x | 2x | 3x |
|---|---|---|---|
| digits-dmg | [34, 40] | [68, 78] | [102, 116] |
| digits-crit | [46, 54] | [92, 106] | [138, 158] |
| digits-salvage | [40, 46] | [80, 92] | [120, 136] |

**Timing:**
- Words: 0.75 s. Pop 0.6 -> 1.15 in 0.08 s, then settle to 1.0 by 0.16 s. Rise 28 px @1x (easeOutCubic). Full alpha until 0.45 s, then fade to 0 at 0.75 s.
- Numbers: 0.6 s. Pop 0.7 -> 1.1 -> 1.0 by 0.12 s. Rise 18 px, plus a random x drift of +/-6 px. Fade from 0.35 s.
- Crit: 0.7 s, pop to 1.25, rise 22 px.

**No-stacking rule:**
- Only one live copy of a word: re-trigger the live copy instead of spawning another.
- Hits on the same target within 0.25 s merge into one live number (update the digits and re-pop it).
- If a new text overlaps a live one, fade the older one out in 0.1 s.
- Cap: 6 numbers + 2 words on screen; drop the smallest number first.
- Salvage from several kills within 0.3 s merges the same way.

**Skull wave timer:** `hud/skull-timer`, `skull-timer-ready`, `skull-timer-ready-glow` and `skull-timer-progress-ring`, all on an 88 px canvas @1x (176 / 264) with a 64 px badge and the anchor at the centre.
- **Size:** draw it at 88 CSS px on phone and 154 px on desktop 1920 (badge 64 / 112). It was about 33 / 60 px.
- **Countdown:** mask the progress ring with a conic sweep, clockwise from 12 o'clock.
- **Ready pulse:** when the early call is available, swap to the ready art. Put the glow layer under it and pulse it in code: scale 1.0 -> 1.12 and alpha 0.5 -> 1.0, sine at 1.2 Hz; the badge itself scales 1.0 -> 1.04 in phase.
- **Seconds:** draw them under the badge in digits-dmg at 0.8x.

**HUD readability:**
- Phone landscape 844x390:
  - stat numbers >= 20 CSS px (they measure about 12 now), labels >= 11 px;
  - tray portraits 56-64 px;
  - tap targets >= 44 px.
- Desktop 1920: stat numbers 34 px (about 22 now), labels 14 px, portraits 80-88 px.
- Everywhere:
  - numbers in Lilita One with a 2-3 px #2A1A10 stroke plus a 1-2 px drop shadow;
  - HUD palette: panel (29,18,10), brass (141,93,46), orange (215,135,68), cream (236,226,200);
  - scale the HUD by min(W/1920, H/1080), but clamp it so it never goes under the phone minimums.

---
## 5. New UI art - `ui/`
**Build-spot marker:** `ui/build-spot/build-spot-loop@2x.png` (8 frames x 112x112, anchor (56,56) = build-tile centre). There are 1x copies (56x56) in `1x/` and the single frames are `build-spot-f0..7`.
- World space, on the ground layer (above the map, under shadows, towers and units).
- Loops at 10 fps. The ring breathes, the corner brackets sit on the 46-world-px tile and tighten, and a faint ping ring expands.
- Hide it on occupied tiles. Show it at 40% alpha when the player can't afford to build.

**NEXT WAVE NOW:** `ui/next-wave/next-wave-now-<normal|pressed|disabled>@1x/2x/3x.png` (192x70 @1x canvas, button face 184x60).
- It uses the HUD palette with a brass frame, rivets, an orange accent and the salvage icon.
- Builder draws the bonus "+N" in digits-salvage at 0.75x inside `bonusLabelRect1x` (JSON).
- The pressed art is already shifted 2 px down. Disabled is for while a wave is incoming.

**Hero-tray portraits:** `ui/portraits/tray-<hero>-<ready|cooldown|selected>@1x/2x/3x.png`, 88x88 @1x (176 / 264), with an 80 px frame and the anchor at the centre.
- Tray order: Jess, Kate, Coupler, Relay, Breaker.
- Crops are head and shoulders from `../portraits/portrait-<hero>-keyed.png`, with 7-10% headroom. No head is cropped, and Coupler (the white robot) shows its full head/visor block. The crop boxes are in the JSON.
- ready = full colour.
- cooldown = desaturated and darkened, with a grey frame. Builder draws the sweep (#000 at 45%) and the seconds.
- selected = orange-gold frame plus glow.

---
## Weak spots / notes
- **Sprinter** reads 0.76x hero height because it is crouched. Bump the Sprinter alone to 1.4x if it still reads small in play.
- **L3 sentry** S is unchanged (judged OK, see above). If the playtest complaint included L3, it needs a hand-painted pass.
- **Damage text minus sign:** pick either "-N" or plain "N" game-wide. I recommend plain N.
- The **portraits** use the existing keyed portrait paintings, so their rendering style is the painted portrait style the tray already uses, not the sprite style.
- **Work scripts** are in `work/` and are re-runnable (`zbuild.py`, `drone14.py`, `bomb14.py`, `sentry_fix.py`, `wordart.py`, `icons.py`, `uibits.py`, `portraits.py`, `make_json.py`, `sheet_*.py`). QC images are in `work/qc/`.
