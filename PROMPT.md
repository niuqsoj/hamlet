# Build prompt — Hamlet

Use this document as the complete specification for building **Hamlet** from
an empty directory. It is self-contained and matches the shipped reference
implementation and its verified baseline (last verified **2026-12-26**, Windows
Chrome 159.0.8154.108). Gameplay numbers, formulas, UI copy/behavior, the test
hook and the acceptance checks are requirements; visual palettes and secondary
copy may use equivalent wording/hues where no exact value is given.

---

## 1. Mission

Build a cozy, immediately playable **isometric city builder** in one HTML file.
The player inherits a small starter town — a Settlement on a bay shoreline — and
extends it by painting streets, residential/commercial/industrial zones and
parks. A living simulation of demand, housing, jobs, land value, pollution,
happiness, taxes and city milestones reacts to every choice. The whole thing
must feel like a finished little toy: tactile building, a living day/night
landscape with traffic and lit windows, inspectable tiles, an advisor, a monthly
budget with adjustable taxes, satisfying growth from cottages to glass towers,
a gentle synthesized soundtrack with sound effects, and a complete French
interface alongside English.

Success is a player who loads the page, understands what to do from the visible
advisor/ticker/help without reading an external manual, drags a new street and
some zones, and watches new buildings and taller upgrades appear while the
ledger and demand bars respond.

## 2. Deliverables & non-negotiables

Deliverables in the project root:

- `index.html` — the complete game: HTML markup, all CSS in one `<style>`, and
  all JavaScript in one strict-mode IIFE inside one `<script>` at the end of
  `<body>`.
- `README.md` — player/maintainer guide: run instructions, controls, systems,
  architecture, debug hook, verification log and known limits.
- `PROMPT.md` — this maintained build specification.
- `AGENTS.md` — invariants, gotchas, source map and the browser verification
  checklist for coding agents.
- `docs/screenshots/*.webp` — five documentation captures linked from README
  (optional for a fresh rebuild; never loaded by the game).

Non-negotiables:

1. **No build step, package manager, framework, bundler or dependency.** No
   modules/imports are required; vanilla JavaScript, Canvas 2D, CSS, Pointer
   Events and Web Audio only.
2. **No network requests or external assets.** No external fonts, images,
   audio files, libraries or analytics. Use system font stacks, inline SVG
   icons and a `data:` SVG favicon so `/favicon.ico` is not requested. All art
   is procedural Canvas 2D + DOM/CSS, and all music/SFX are synthesized at
   runtime with the Web Audio API.
3. **Bounded local persistence: preferences plus one manual city save.**
   Interface preferences (`lang`, `musicOn`, `sfxOn`, `musicVol`, `sfxVol`,
   `muted`) live under `localStorage['hamlet.prefs.v1']`; at most one explicit
   city snapshot lives separately under `localStorage['hamlet.save.v1']`.
   Nothing is saved automatically or sent over the network. With no save,
   refresh starts the seeded starter town; with a valid save, launch asks
   whether to continue it or start fresh. New generates a fresh random map and
   never erases the save. Both keys are guarded by `try/catch`; see §6.13.
4. **Audio is part of the experience.** A lazy Web Audio engine creates/resumes
   only after the first user gesture, plays procedural cozy music plus short
   SFX (independent toggles/volumes, quick mute and `M`), suspends in hidden
   tabs and fails silently when Web Audio is unavailable. Exact sound design is
   in §6.11.
5. **English and French are both first-class.** Complete inline `en`/`fr`
   dictionaries, auto-detection from the browser language (`fr*` → French),
   instant live switching from Options, localized dates/numbers/money and no
   leftover untranslated strings; see §6.12.
6. **Serve over HTTP** for reproducible checks (`python3 -m http.server 8123`).
   There are no fetches/imports, so direct file opening is not the supported
   verification path.
7. **Desktop is the primary target; phone portrait layouts are supported.** A
   responsive layout and touch pinch/one-finger tool input are included. Narrow
   layouts fit the whole map (390 × 844 → 0.250 zoom), clear the bottom dock and
   stack the Demand card above the toolbar at ≤ 420 px, with a recenter-only
   zoom panel on touch. Physical devices (notches/safe-area, touch hardware,
   iOS/Android browsers) remain unverified.
8. **The debug API is part of the deliverable.** `window.Hamlet` must exist
   after load and expose the members in §8.
9. The English page title is **`Hamlet — A Tiny City Builder`** (French:
   **`Hamlet — Un petit constructeur de ville`**); the brand block reads
   **`Hamlet`** over **`Mayor's Desk`** (`Bureau du maire`); the ticker badge
   reads **`Hamlet Herald`** (`Le Héraut d’Hamlet`).

## 3. Reference baseline

On a fresh load with the default seed **`INITIAL_SEED = 20260421`**, once
the initial occupancy settle has run:

| Field | Value |
| --- | --- |
| Treasury / tax / speed | **$10,000** / **9%** / **1×**, unpaused |
| Calendar | **Mar 1 · Year 1** (Spring); simulation day 0 until the first tick |
| Map / tiles | **22 × 22** (484 tiles); `HW = 32`, `HH = 16`, diamond 64 × 32 px |
| Streets / parks / buildings | **18** / **2** / **23** |
| Population | **110** (residential capacity 110 = 13 × 6 + 2 × 16) |
| Jobs | **60** filled of **64** (commercial capacity 24, industrial capacity 40; staff 24 + 36) |
| Labour / unemployment | 60 / 0% |
| Vacancy | residential 0% / jobs 6.25% |
| Happiness | **70%** (parkScore 16, average residential pollution ≈ 0.323) |
| Demand R / C / I | **31% / 80% / 43%** |
| Vehicles | **11** |
| Projected monthly budget | Revenue **+$528** (R $317, C $95, I $117); expenses **$133** (streets $32, parks $20, services $81); net **+$395 / month** |
| Tier | index 1, **Settlement** ("50 to go"); no starting grant |

Gameplay values are independent of language and audio preferences. Display
formatting is localized: English shows `$10,000`, `70%`, `Mar 1 · Year 1`,
`Settlement`; French shows `10 000 $` (narrow no-break grouping, NBSP before
`$`), `70 %`, `1 mars · An 1`, `Bourgade` (see §6.12 for terminology).

The untouched starter town is not static: if it is reset and immediately
advanced with `simulateDays(30)` (before the real-time loop ticks), five starter
buildings upgrade, giving residential/commercial/industrial capacity
**130 / 48 / 40** (jobs 88), population **116**, jobs **63**, happiness 70%,
demand **46 / 71 / 49**, and one closed ledger of revenue $558, expenses $135,
net **+$422** (money **$10,422.24**). Growth/upgrade fixture numbers for the
painted expansion scenario are in §9.

## 4. World, projection & camera

### 4.1 Grid and terrain

- `W = 22`, `H = 22`; tile `(x, y)` is stored at `tiles[y * 22 + x]`.
- Each tile has `{ x, y, ground, tone, deco[], dev, lv, poll, wdist, seed }` and
  a generation-only shoreline value. `ground` is `'grass' | 'sand' | 'water'`.
- **Coastline** (for each row `y`, using two seeded phases `phase`, `phase2`):

  `shore = 18.35 + 1.0 × sin(y × 0.62 + phase) + 0.25 × sin(y × 1.31 + phase2)`

  `ground = water` if `x > shore`, `sand` if `x > shore − 1.35`, else `grass`.
  Water occupies the high-`x` bay along the lower-right of the isometric view.
- `wdist` for every tile is its BFS Manhattan distance to the nearest water tile
  (multi-source BFS, water = 0).
- Outside the town plot (`x 5..16`, `y 6..16`), seeded scatter places oak, pine,
  bush, rock and wildflower decorations (denser along map edges and the shore,
  plus occasional flower patches). A few hand-placed trees/flowers frame the
  starter town: oak at (10,7), pine at (12,6), flowers at (13,7), oak at (15,13),
  oak at (15,9), flowers at (5,12). Decorations do not exist on water.
- Seeds drive terrain phases, decoration placement, building variants/window
  lighting and simulation rolls. `mulberry32`, `hash2`, `hash3` are used
  throughout.

### 4.2 Starter town

- **Main Street:** tiles `(x, 11)` for `x = 6..15` (10 tiles).
- **Cross Street:** tiles `(11, y)` for `y = 7..15` (9 tiles); they overlap at
  (11,11), giving **18** street tiles.
- Clear all wild decoration inside the rectangular town plot `x 5..16`, `y 6..16`.
- **Parks:** `(8, 9)` variant 0 (pocket park); `(12, 12)` variant 1 (pond garden).
- **Residential L1 (Cottages, 13):** (7,10), (8,10), (9,10), (12,10), (6,12),
  (7,12), (8,12), (9,12), (13,12), (10,9), (10,8), (12,9), (12,8).
- **Residential L2 (Apartments, 2):** (14,10), (10,12).
- **Commercial L1 (Corner shops, 4):** (6,10), (10,10), (13,10), (14,12).
- **Industrial L1 (Workshops, 3):** (10,14), (10,15), (12,14).
- **Industrial L2 (Factory, 1):** (12,15).
- Starter buildings begin full (`fill = capacity`) with deterministic random
  seeds; the initial occupancy settle then reduces jobs from 64 to 60 because
  `floor(110 × 0.55) = 60`.

### 4.3 Projection, camera and input mapping

- Isometric projection, screen-world coordinates in CSS pixels:
  `tileWorld(x,y) = ((x − y) × 32, (x + y + 1) × 16)`.
  Local point helper: `P(dx, dy, z) = (ox + (dx − dy) × 32, oy + (dx + dy) × 16 − z)`
  where `(ox, oy)` is a tile centre. Ground diamonds have corners at
  centre ±(32, 0) and ±(0, 16).
- Inverse (pointer → tile) must use **rounding**:
  `u = wx / 32`, `v = wy / 16 − 1`, `x = round((u + v) / 2)`, `y = round((v − u) / 2)`.
  Tile centres land on integer `(x, y)` in inverse space; `floor` shifts hit
  testing by half a tile and is wrong.
- Canvas: full viewport `<canvas id="game">`; backing store
  `round(innerWidth × dpr) × round(innerHeight × dpr)` with `dpr = min(devicePixelRatio, 2)`.
  Draw in CSS pixels under `setTransform(dpr, 0, 0, dpr, 0, 0)`.
- Safe layout for fit/anchors: topbar/ticker/controls DOM rects are read live.
  Desktop side margins 82 / 18 px; at **≤ 760 px** width margins become 12 / 12
  px. `top = min(innerHeight − 190, topbar.bottom + 10)`. Desktop
  `bottom = max(top + 110, ticker.top − 10)`; mobile
  `bottom = max(top + 50, min(toolbar.top, demandCard.top, ticker.top) − 10)` so
  the fit view clears the whole bottom dock. `availW = max(120, w − left − right)`
  and `availH = max(mobile ? 50 : 100, bottom − top)`; anchor `(ax, ay)` is the
  centre of that safe area. `computeLayout()` also sets the root CSS variable
  `--ui-top` to `top` for the mobile inspector's max-height.
- Fit: `fitZoom = clamp(min(availW / 1464, availH / 899), 0.05, 1.25)` and
  centre `(0, 310)` (the 22 × 22 world's island slab spans `x ∈ [−704, 704]`,
  `y ∈ [−138, 721]` including slab and tall towers). At 390 × 844 mobile this is
  **0.250**, map `x = 12..378`; desktop 1442 × 902 stays **0.8236**.
- Zoom limits: `minZoom = max(min(0.30, fitZoom), fitZoom × 0.55)` (so desktop
  fits keep the 0.30 floor / 0.55× relation, while phones whose fit is below
  0.30 cannot zoom out below the fit itself), max **2.7**. Zooming at a
  screen point keeps the world point under it fixed. Wheel factor:
  `exp(−clamp(deltaY, −260, 260) × 0.0014)` (line-mode `deltaY` is multiplied by
  18 first). `+ / −` zoom around the safe-area anchor by ×1.22 / ÷1.22.
- Pan: right/middle mouse drag moves `cam.x −= dx / zoom`, `cam.y −= dy / zoom`;
  WASD/arrows pan at 540 screen px/s ÷ zoom. Camera clamps to
  `x ∈ [−884, 884]`, `y ∈ [−200, 834]`.
- Recenter (`F`, UI button, or debug `recenterView()`) animates to the fit view
  with an exponential lerp (`k = 1 − exp(−dt × 7.5)`). A window resize refits
  only if the user has not manually moved the camera; otherwise it clamps.
- Two pointers (touch) pinch/pan anchored on the world point under their
  midpoint. With one pointer, mouse right/middle drags pan; touch one-finger
  input only builds/inspects. A second pointer cancels any pending Inspect tap,
  clears the hover preview and starts the pinch before any inspector can open,
  so a finger resting on a building cannot block two-finger zoom.

## 5. Tools, costs and controls

### 5.1 Tools (`TOOLS`)

| Key | id | Label | Cost | Behavior |
| --- | --- | --- | --- | --- |
| 1 / I | `inspect` | Inspect | Free | Hover pill; click selects tile and opens inspector |
| 2 | `road` | Road | $20 | Land only. Allowed on empty tile or undeveloped zone. Not on roads, parks, buildings, water |
| 3 | `R` | Residential zone | $10 | Land only. Allowed on empty tile or a different undeveloped zone. Not on same zone, building, road, park, water |
| 4 | `C` | Commercial zone | $10 | Same as R with zone C |
| 5 | `I` | Industrial zone | $10 | Same as R with zone I |
| 6 | `park` | Park | $55 | Land only. Allowed on empty tile or undeveloped zone. Not on roads, parks, buildings, water |
| 7 / B | `bulldoze` | Bulldoze | $4 / $2 | Removes any development for $4; if no development but wild `deco` exists, removes it for $2; otherwise invalid |

- Tool definitions carry keyed `name`/`tip` fields resolved through the current
  language, plus `key`, `cost`, `color`, `dark` and an inline 24 × 24 SVG icon.
  Toolbar tooltips show localized label + localized cost (`Free` / `Gratuit`,
  `$20` / `20 $`); active tool gets its zone/tool gradient and a pressed state.
- `canApply(tool, x, y)` returns `{ ok, cost, reason? }` with `reason` localized
  in the active language. `applyTool` validates, checks funds, deducts cost,
  adds a floating localized cost label, clears wild decoration, mutates the
  tile, plays a throttled build SFX and calls the world-change refresh (land
  values, stats, vehicles, inspector, HUD). Invalid clicks cost nothing.
- Water rejects everything with "Can't build on water". Existing buildings,
  roads and parks reject incompatible tools with "Bulldoze this first" (or
  "Already a street" / "Already zoned R" etc.).
- If funds are insufficient, the tile is not changed, the active stroke is
  blocked, and a "Not enough funds" toast is throttled to once per 1.6 s while
  the Treasury chip flashes.
- Drag strokes interpolate tiles with integer Bresenham between pointer
  samples. Moving off the map resets the line anchor so re-entering does not
  paint a long diagonal across the map.

### 5.2 Controls

| Input | Action |
| --- | --- |
| Left pointer down / drag | Inspect click (tool `inspect`) or paint stroke with active tool |
| Right / middle mouse drag | Pan |
| Wheel over canvas | Zoom at pointer |
| `W A S D` / arrow keys | Pan while held (ignored while a modal is open) |
| `1`–`7` | Select tools in order |
| `B` / `I` | Bulldoze / Inspect |
| `Space` | Toggle pause (unless a modal is open or focus is in an input) |
| `F` | Recenter/fit with animation |
| `H` or `?` | Open Help modal |
| `M` | Toggle master mute (only when no modal is open; Options modal has its own mute toggle) |
| `+` / `=` / `-` | Zoom step around anchor |
| `Esc` | Close modal (ignored by the startup saved-city prompt) → else close inspector → else return to Inspect |
| Top-bar buttons | Budget, speaker quick-mute, fullscreen, Help, Options, New; all action labels become icon-only at ≤ 1280 px (mute and fullscreen are always icon-only) |
| Fullscreen button | Toggle browser fullscreen on `document.documentElement` via the Fullscreen API (with a WebKit-prefixed fallback); hidden when unsupported. Uses dynamic localized `Enter fullscreen` / `Exit fullscreen` (`Passer en plein écran` / `Quitter le plein écran`) `title`/`aria-label`, `aria-pressed`, and swaps the enter/exit icons; rejected or failed requests leave the view unchanged |
| Zoom buttons | + (×1.25), − (×0.8), recenter; at ≤ 760 px the +/− buttons are hidden and the recenter button stays visible above the dock (hidden when the inspector is open) |
| Touch one finger | Active build tool paints. In Inspect, touch/pen selection resolves on `pointerup` only if movement is ≤ 10 px, no second pointer joined and no cancel occurred; mouse Inspect still opens on left `pointerdown` |
| Touch two fingers | Pinch zoom + pan around midpoint; clears any pending tap/hover and never opens the inspector |

- Modals (Budget, Help, Options, New City and the startup saved-city prompt)
  freeze simulation and vehicle movement; they do not freeze the ambient sky,
  water, cloud, sway or the music engine. Canvas events stop when the pointer
  is over DOM panels. The saved-city prompt has no close × and ignores backdrop
  clicks and `Esc`; only Continue saved city or Start fresh resolves it.
- Window `blur` clears held keys, ends strokes/pans and drops pointer captures.

## 6. Simulation specification

### 6.1 Time pipeline

- `DAY_SECONDS = [Infinity, 1.05, 0.52, 0.30]` indexed by speed 1 / 2 / 3.
  Pause is a separate `state.paused` boolean. Pressing a speed button sets speed
  and unpauses; pause toggles without changing speed.
- The main loop uses `requestAnimationFrame`; frame `dt` is capped at **0.05 s**.
  While no modal is open and not paused, `dayTimer` counts down and up to four
  `simulateDay()` calls are allowed per frame.
- **Per-day order:** `recomputeStats()` → `updateOccupancy()` →
  `updateLandValues()` → `recomputeStats()` → `growCity()` → (if changed:
  recompute land values/stats) → `dayCount++` → `advanceCalendar()` →
  `recomputeStats()` → if month closed `settleMonth()` → `syncCars()` →
  `checkMilestones()` → `maybeAutoNews()` → refresh inspector and HUD.
- Calendar: 30-day months (all 12 months), starting `month = 2` (March), `day = 1`,
  `year = 1`. When `day` increments past 30 it resets to 1, closes the previous
  month's ledger and advances the month/year. Seasons: Mar–May Spring, Jun–Aug
  Summer, Sep–Nov Autumn, Dec–Feb Winter. Display copy: `Mar 1 · Year 1`.
- Ambient sky phase advances by `dt / 175` every frame regardless of pause or
  modals. `SKY_CYCLE = 175` s, start phase **0.36**. `sun = cos((phase − 0.5) × 2π)`,
  `night = 1 − smoothstep(−0.30, 0.14, sun)`, `dusk = clamp(1 − |sun| / 0.34, 0, 1)`.
  Phase 0.5 = noon, 0.0 = midnight, 0.25 = dawn, 0.75 = dusk.
- **Cosmetic seasons/weather (`env`):** `seasonKeyOf(month)` maps months
  (2–4 `spring`, 5–7 `summer`, 8–10 `autumn`, else `winter`); `seasonOf(month)`
  returns the localized `Spring/Summer/Autumn/Winter` label. `env` is derived
  runtime state, never saved and never economic:
  `{season, weather, override, cloud, rain, snow, fog, wet, snowCover, target}`.
  `weatherKindFor(seed, year, month, day)` is deterministic:
  `block = floor(((year−1)·360 + month·30 + day−1)/5)` and
  `r = hash3(seed>>>0, block·131+7, month·17+3)`, picking from
  `WEATHER_BY_SEASON` cumulative weights:
  spring `clear .40 / cloudy .24 / rain .26 / fog .10`,
  summer `.54/.20/.21/.05`, autumn `.30/.26/.26/.18`,
  winter `clear .24 / cloudy .28 / snow .32 / fog .16`.
  `WEATHER_PRESETS` map each kind to target `{cloud, rain, snow, fog, wet,
  snowCover}`; winter non-rain adds minimum `snowCover = .16`.
  `updateEnvironment(dt, snap)` recomputes season/weather/targets every frame
  (also in `updateAmbient`) and after `advanceCalendar(S)`; when not snapping it
  exponentially smooths current values (`cloud .9`, `rain .8/1.8`, `snow
  .8/1.8`, `fog .8`, `wet .85/.18`, `snowCover .5/.12` toward/away from
  target). `resetGame` and `loadGame` set `override='auto'` and snap current
  values from derived state; debug `setWeather(kind)` sets an override and snaps.
  Weather never mutates tiles, stats, money, growth hashes or RNG streams.

### 6.2 Zones and building capacities

| Zone | Color | Names L1 / L2 / L3 | Capacity L1 / L2 / L3 (`caps[level]`) | Unit |
| --- | --- | --- | --- | --- |
| R | `#3f9f65` | Cottages / Apartments / High-rise | 6 / 16 / 34 | Residents |
| C | `#3f86c9` | Corner shop / Office block / Glass tower | 6 / 14 / 28 | Workers (jobs) |
| I | `#df9f35` | Workshop / Factory / Industrial works | 8 / 16 / 28 | Workers (jobs) |

- Tile `dev` is either `null`, `{kind:'road'}`, `{kind:'park', variant, seed}`,
  `{kind:'zone', zone}` or `{kind:'bldg', zone, level, fill, seed, x, y, noRoad}`.
- `noRoad` is recomputed from four-neighbour street adjacency for every
  building. Cut-off buildings are excluded from capacity, population, jobs and
  tax; their `fill` stays stored. They render with an amber **!** alert badge.
- `fill` means residents for R and workers for C/I.

### 6.3 Land value and pollution

For every non-water tile (water tiles store `lv = poll = 0`):

- Base `41`; sand `−3`.
- Bay proximity `+2.4 × (4 − wdist)` (wdist 1, 2, 3 → +7.2, +4.8, +2.4;
  capped by the max(0, …) factor).
- Parks: for each park with Chebyshev distance `d ≤ 4`, add
  `26 × (1 − d / 5)`; park boost is capped at **+26**.
- Wild trees: `+min(4, 0.8 × N)` where `N` is the number of oak/pine
  decorations on tiles within Chebyshev distance 2 (undeveloped tiles only).
- Pollution: every industrial building contributes
  `(0.55 + 0.28 × level) × (1 − dist / 5.2)^1.25` when Euclidean `dist < 5.2`;
  total `poll` is clamped to 2; land value loses `poll × 22`.
- Adjacent street `+2`. Final `lv = round(clamp(value, 6, 100))`.
- Recompute land values after every world mutation and every growth day; it
  drives upgrades, inspector values and residential happiness pollution.

### 6.4 Aggregate stats, happiness and demand

From active (`!noRoad`) buildings and all road/park/zone tiles:

- `resCap`, `comCap`, `indCap`, `pop`, `comStaff`, `indStaff`;
  `jobCap = comCap + indCap`, `jobs = comStaff + indStaff`;
  `labor = floor(pop × 0.55)` (LABOR_RATIO = 0.55).
- `unemployment = labor > 0 ? max(0, labor − jobs) / labor : 0`.
- `resVacancy = resCap > 0 ? max(0, resCap − pop) / resCap : 0`.
- `jobVacancy = jobCap > 0 ? max(0, jobCap − jobs) / jobCap : 0`.
- `avgPoll` = mean `tile.poll` across active residential buildings (0 if none).
- `parkScore = min(16, (parks × 8.5) / max(0.45, pop / 120))`.
- **Happiness:**
  `round(clamp(64 + parkScore − avgPoll × 30 − unemployment × 120 − (taxRate − 9) × 2.2 − (money < 0 ? 8 : 0), 5, 99))`.
- **Demand** (computed values, rounded and clamped 0–100):
  - If `resCap === 0 && jobCap === 0`: `R = 48 + round((happy − 64) × 0.3)`, `C = 46`, `I = 46`.
  - Otherwise:
    - `R = 18 + jobVacancy × 95 − unemployment × 170 − resVacancy × 55 + (happy − 55) × 0.45 − (jobCap === 0 ? 12 : 0)`
    - `C = 20 + pop × 0.62 − comCap × 0.55 + (happy − 55) × 0.35`
    - `I = 27 + pop × 0.27 + comCap × 0.16 − indCap × 0.55 + (happy − 55) × 0.30`
- Expose totals in `state.stats`: roads, parks, waitingZones, resCap, comCap,
  indCap, jobCap, pop, jobs, comStaff, indStaff, labor, unemployment,
  resVacancy, jobVacancy, avgPoll, parkScore, happy, demand {r,c,i}, buildings
  (all), activeBuildings, resBldgs, lvAvg. **Demand keys are lowercase**; zone
  keys are uppercase — always `.toLowerCase()` when indexing demand by zone.

### 6.5 Occupancy

Run once at reset and once per simulated day before growth:

- `popTarget = resCap > 0 ? min(resCap, floor(jobCap / 0.55) + 4) : 0`.
- If `pop < popTarget`: move in `min(needed, max(1, round(totalGap × 0.24)))`;
  if `pop > popTarget`: move out `min(excess, max(1, round(pop × 0.08)))`.
- `jobTarget = min(jobCap, floor(pop × 0.55))`.
- If `jobs < jobTarget`: hire `min(needed, max(1, round(totalGap × 0.32)))`;
  if `jobs > jobTarget`: cut `min(excess, max(1, round(jobs × 0.10)))`.
- Units are apportioned proportionally by gap (for moves in/hiring) or by
  current fill (for moves out/cuts) with largest-remainder rounding, and clamped
  to building capacity/zero.

### 6.6 Zone development and upgrades

- **Development** (daily, deterministic hash): only `dev.kind === 'zone'` tiles
  with an adjacent street and zone demand **> 24** are eligible. For R/C/I
  demand `dem` and tile land value `lv`:

  `p = (0.018 + 0.115 × (dem − 24) / 76) × (0.82 + lv / 280)`

  If `hash3(dayCount + 1, x × 131 + y × 17, zone.charCodeAt(0) × 7) < p`, replace
  the parcel with a level-1 building (`fill = 0`, seed from
  `hash3(x, y, dayCount × 7 + 3) × 1e9`). The first new building sets a
  `firstGrowth` flag and ticker story.
- **Upgrade** (daily, deterministic hash, only `!noRoad` buildings):
  - Level 1 → 2 requires demand **> 46**, land value **≥ 36**, fill ratio
    **≥ 0.70**; chance `p = 0.011 + max(0, lv − 36) / 900`.
  - Level 2 → 3 requires demand **> 56**, land value **≥ 58**, fill ratio
    **≥ 0.78**, city population **≥ 100**; chance
    `p = 0.0065 + max(0, lv − 58) / 1100`.
  - Hash input `hash3(dayCount × 3 + 11, x × 197 + y × 29, seed & 0xffff) < p`.
    On success `level++`, re-roll the seed with
    `(seed × 1664525 + 1013904223) >>> 0`, spawn an "Upgraded!" floater; the
    first upgrade sets `firstUpgrade` and a ticker story. Cap is level 3.
- Building `seed` selects palette and silhouette variant for all procedural
  architecture and drives deterministic lit-window selection.

### 6.7 Budget and month close

- Revenue per month at `taxRate` (5–15 integer, default 9):
  - Residential `pop × (taxRate / 100) × 32`
  - Commercial `comStaff × (taxRate / 100) × 44`
  - Industrial `indStaff × (taxRate / 100) × 36`
- Expenses per month:
  - Streets `roads × 1.8`
  - Parks `parks × 10`
  - City services & upkeep `24 + pop × 0.35 + buildings × 0.8` (all buildings,
    including cut-off ones)
- Month close (`advanceCalendar` passes the closed month/year to `settleMonth`):
  add `net = revenue − expenses` to `state.money`, prepend
  `{month, year, revenue, expenses, net}` to `state.history` (keep newest 6),
  flash treasury, pulse Budget, push ledger ticker story. The first closed
  ledger also shows a toast with `Revenue − expenses = net`. If money is
  negative, push a treasury-warning story.
- Tax slider in the Budget modal updates `state.taxRate`, recomputes stats,
  refreshes inspector/HUD and rerenders budget figures live. Slider callouts:
  ≤ 7% light/cheerful; 8–10% balanced; 11–12% noticeable/slower growth; ≥ 13%
  steep/grumbling. Inspection building tax must use the same 32 / 44 / 36
  factors.
- Treasury may be negative; no loans, no bankruptcy end state. Building is
  blocked whenever funds are insufficient.

### 6.8 Tiers, milestones and grants

| index | Tier | Population threshold | Icon | Grant on first reaching tier |
| --- | --- | --- | --- | --- |
| 0 | Outpost | 0 | 🌱 | — |
| 1 | Settlement | 50 | 🏡 | $250 × 1 |
| 2 | Village | 160 | 🏘️ | $250 × 2 = $500 |
| 3 | Town | 350 | 🏙️ | $250 × 3 = $750 |
| 4 | City | 750 | 🌆 | $250 × 4 = $1,000 |
| 5 | Metropolis | 1,400 | 🌃 | $250 × 5 = $1,250 |

- `checkMilestones(silent=true)` at reset sets `tierIndex` to the starter's
  highest reached tier (1, Settlement) **without** a grant or celebration.
- In play, any jump loops through each newly reached tier: increment index, add
  `250 × tierIndex` to money, flash treasury, launch **150** confetti particles,
  show a gold toast ("Hamlet is now a {Tier}!" with population threshold and
  grant), and push a milestone ticker story. Tiers never demote or re-award.
- Advisor card: show the current tier icon/name, "Next: {name} at {pop}
  citizens" (or "Top tier reached — Hamlet is thriving!"), a progress bar
  from the current tier threshold to the next (`(pop − tier.pop) / (next.pop −
  tier.pop)` clamped), literal `"{pop} / {next.pop} citizens"` text, percentage,
  and chip `"{N} to go"` or `"Top tier"`.

### 6.9 Advice, news, ticker and notifications

- Advisor priority order (first match, with `<b>` highlights in DOM):
  1. Fresh town onboarding before 3 days / no first road / no waiting parcels:
     "Welcome, Mayor! Pick **Road** (key 2) and drag along the grass to extend
     Main Street."
  2. Waiting zoned parcels not touching streets → add a road.
  3. Zero roads → paint a road first, then zone beside it.
  4. Money `< 150` → treasury thin, check Budget.
  5. Unemployment `> 8%` → paint commercial/industrial zones.
  6. C demand `> 68` → shops in high demand, paint blue commercial.
  7. R demand `> 60` → zone green residential.
  8. I demand `> 62` → zone amber industrial away from homes.
  9. `resVacancy > 0.22 && pop > 40` → homes sitting empty, grow jobs.
  10. `pop > 130 && parkScore < 9.5` → green space stretched thin, add a park.
  11. `taxRate ≥ 12` → taxes steep, lowering could help.
  12. Otherwise rotate five tips by `floor(dayCount / 7 + tipIndex) % 5`:
      upgrades/land value, RCI bars, streets requirement, factory pollution vs
      parks, camera/pause controls.
- Ticker: `pushNews(key, params, show=true)` stores a structured `{key, params}`
  entry (legacy two-arg boolean `show` still accepted), ignores duplicates of
  the current top entry, unshifts, keeps at most 7. `newsText(entry)` resolves
  through `tr(key, params)` so switching language re-renders history. New shown
  items reset to index 0 and swap text with a 175 ms fade. Without new items,
  rotate to the next feed entry every 8.5 s. Reset seeds the feed with the
  welcome line (newest) then the pan/zoom/tools tip, with `show=false`.
- Every 9th simulated day (`dayCount % 9 === 0`) auto-news picks the first
  applicable: waiting parcels, unemployment > 10%, C demand > 75%, R demand
  > 65%, happiness < 48, happiness ≥ 82, else a rotating flavor line (birds,
  café, farmers' market, library puzzle club, etc.). All lines are dictionary
  keys/params, in both languages.
- Toasts: top centre stack, max 3 (oldest removed), auto-dismiss 5.2 s with a
  0.3 s exit. Used for first ledger, tier-ups, insufficient funds and fresh
  city. Payload carries `titleKey/textKey` + params (resolved via `tr`); active
  toast DOM is re-rendered on language switch. Each has an icon tile, bold serif
  title, one/two-line body and tone (`good | bad | gold`).
- Floating labels follow world anchors: building upgrade `Upgraded!` (localized
  key, green), tool costs `-$N` / `-N $` (green/cream), milestone text not
  needed; lifetime 1.25 s, rise and fade.
- Confetti: canvas particles with colour palette `#f4c15d, #e87852, #4a9bd1,
  #63bd7f, #faf1dc, #b78bd8, #f08f5f`, launched 150 at tier-up from left/right
  lower-centre clusters, gravity 760, fluttering rect/round pieces, ~2.5–3.6 s
  lifetime, hard cap 400.

### 6.10 Traffic

- `targetCarCount = 0` if no roads, else
  `clamp(round(pop / 20) + round(jobs / 24) + 2, 3, 30)` (starter baseline →
  11). `syncCars(initial)` runs at reset, on world changes and daily; removes
  vehicles whose street tiles are no longer roads, trims extras, and spawns on
  street tiles with at least one adjacent road. Initial spawns get random `t`.
- Vehicle record: `{fx, fy, tx, ty, dx, dy, t, speed, color, type, seed}` where
  tile centres are continuous `(tile + 0.5)` coordinates and lane offset is
  `0.135` tiles to the right of travel: `px = lerp(fx, tx, t) + 0.5 − dy × 0.135`,
  `py = lerp(fy, ty, t) + 0.5 + dx × 0.135`. World position
  `((px − py) × 32, (px + py) × 16)`; depth `px + py`.
- Type choice: bus if `pop ≥ 240` and random `< 0.09`; else truck if
  `indStaff > 8` and random `< 0.20`; else car. Speeds in tiles/s: car
  0.86–1.28, truck 0.66–0.88, bus 0.72–0.92. Frame travel is
  `dt × speed × mult` with `mult = [0, 1, 2, 2.7][state.speed]`; paused returns
  early, modal open skips update.
- Routing: exclude immediate reverse when other road neighbours exist; if
  straight is available among multiple options choose it 50% of the time; else
  pick randomly among turns (or only option); U-turn at dead ends; prune vehicles
  flagged undrivable.
- Types: car (colour palette of 10), box truck (chassis + cargo box + cabin +
  windscreen), bus (body + window band + mullions). Headlight glows at night.
  Warm/pink body colors include `#e2654b, #f0b34a, #4388ba, #f2eadc, #3f8e68,
  #8d6bb4, #da7092, #5b6670, #d96a3d, #58a6a0`; buses use amber or teal.

### 6.11 Audio (procedural Web Audio)

- **No audio files or network streams.** Everything is synthesized by the
  section 15 engine. `AudioContext || webkitAudioContext` is created lazily:
  before the first user gesture there is no context and `getAudioState()` reports
  `contextState: "none"`, `unlocked: false`. A capture-phase `pointerdown` or
  `keydown` creates/resumes the context, marks it unlocked and applies
  preferences. Unsupported/blocked Web Audio leaves the game silent with no
  errors.
- **Signal graph:** music bus + SFX bus → master gain → `DynamicsCompressor`
  (threshold −20 dB, knee 22, ratio 4, attack 0.006 s, release 0.24 s) →
  `AnalyserNode` (`fftSize = 1024`) → destination. One second of deterministic
  white noise (LCG seeded `0x51f15e`) is baked into an `AudioBuffer` for pick
  transients/filtered noise.
- **Gain law:** master = `muted ? 0 : 1`; music bus =
  `musicOn ? (musicVol/100)^1.45 × 1.5 : 0`; SFX bus =
  `sfxOn ? (sfxVol/100)^1.35 × 1.5 : 0`. All changes use `setTargetAtTime`
  (~0.05 s). Defaults: `musicOn: true`, `sfxOn: true`, `musicVol: 55`,
  `sfxVol: 70`, `muted: false`.
- **Music:** 78 BPM, 4/4 bars (`MUSIC_BAR ≈ 3.077 s`), eight-bar D-major
  progression **D – Bm – G – A – G – D – Em – A** with MIDI chord voices
  `[bassRoot, tone1..tone5]`. Each bar schedules:
  - a warm pad (detuned triangle + sine voices through a lowpass; 4 chord tones,
    slow attack/release, cutoff ~1150 Hz by day → ~730 Hz at night);
  - two round bass plucks (root on beat 1, fifth on beat 3, lowpass 460 Hz);
  - eight eighth-note plucks cycling one of four chord-tone patterns (triangle +
    octave sine through decaying lowpass plus a short band-passed noise pick);
  - occasional high bell (sine partials at 1×, 2.01×, 3.98×) every fourth bar by
    day, every bar at night.
  `sky.night` darkens the pad, reduces pluck level/cutoff, skips odd eighth
  notes above 0.55 night (another for deep night), and brings bells forward.
  A look-ahead `setInterval(80 ms)` schedules bars up to 0.55 s ahead and stops
  cleanly when muted/disabled/hidden. Music keeps playing while the simulation is
  paused or a modal is open.
- **SFX:** named effects `click`, `open`, `close`, `road`, `zone`, `park`,
  `bulldoze`, `invalid`, `upgrade`, `tier`, `ledger`, `newcity`, all short
  envelope-shaped oscillators/filtered noise. Triggers: any `<button>` click
  (`click`); modal open/close; successful `applyTool` (`road`, `zone` for R/C/I,
  `park`, `bulldoze`); first no-funds warning per throttle (`invalid`); any
  upgrade tick (`upgrade`); any milestone loop (`tier`); month settlement
  (`ledger`); `startNewCity()` (`newcity`). Throttle gaps: click 35 ms, open/close
  70 ms, road/zone/park 45 ms with a shared 38 ms build group guard, bulldoze
  55 ms, invalid 160 ms, upgrade 140 ms, tier 500 ms, ledger 250 ms, newcity
  500 ms. SFX are skipped while muted, disabled or before unlock/running.
- **Visibility & controls:** `visibilitychange` to hidden stops the scheduler
  and suspends the context; becoming visible resumes it and restarts music if
  allowed. Top-bar speaker button and `M` toggle `prefs.muted`; Options has
  Music/SFX toggles, 0–100 sliders, **Mute all sound**, the language
  selector and the **Saved city** controls. Any preference change updates
  gain/music scheduling immediately and is persisted separately from
  `hamlet.save.v1`. Measured desktop output at defaults: music RMS ≈ 0.02–0.06 /
  peaks ≤ ~0.16; SFX peaks ≈ 0.05–0.11; no clipping.

### 6.12 Localization, preferences & formatting

- **Preferences:** `PREF_KEY = 'hamlet.prefs.v1'`. Loaded at script start with
  defaults `{lang: detectLanguage(), musicOn: true, sfxOn: true, musicVol: 55,
  sfxVol: 70, muted: false}`; `detectLanguage()` returns `'fr'` when the browser's
  first preferred language starts with `fr` (word boundary), else `'en'`. Stored
  JSON is validated (`lang` en/fr, booleans, volumes clamped 0–100 and rounded);
  `localStorage.getItem/setItem` are wrapped in `try/catch` so blocked storage
  falls back to session-only values. Game state is stored only in the separate
  manual save described in §6.13, never in `hamlet.prefs.v1`.
- **Translation engine:** English source strings are the keys; a complete
  inline `FR` map (≈370 entries) supplies French. `tr(key, params)` returns the
  French value when `currentLang === 'fr'` and the key exists, else the English
  key, then replaces `{name}` tokens from `params`. `trCount(n, one, many,
  params)` selects singular for English `|n| === 1` and French `|n| ≤ 1`, binding
  `{n}`. Every player-visible string — labels, tooltips, dynamic hover/inspector
  rows, advisor, auto-news, toasts, milestone/ledger/warning lines, Help/Budget/
  Options/New City modals, validation reasons, tooltip titles, aria-labels,
  document title and meta description — must resolve through `tr`.
- **Localized data:** `TOOLS.name/tip`, `ZONES.name/levelNames/blurb` and
  `TIERS.name` are getters resolving dictionary keys in the active language;
  month names are `monthShort(i)`/`monthFull(i)` (`Jan…`/`janv.…`,
  `January…`/`janvier…`), seasons via `seasonOf(m)`. Key terminology:
  tiers `Avant-poste`, `Bourgade`, `Village`, `Bourg`, `Ville`, `Métropole`;
  newspaper `Le Héraut d’Hamlet`; zones `Résidentiel`, `Commercial`,
  `Industriel`; levels `Pavillons/Immeubles/Tours résidentielles`,
  `Épicerie de quartier/Immeuble de bureaux/Tour de verre`,
  `Atelier/Usine/Complexe industriel`; parks `Petit parc`, `Jardin avec étang`,
  `Place avec fontaine`; buttons e.g. `Budget`, `Aide`, `Options`, `Nouvelle`,
  `Retour à la ville`, `Compris, Maire`, `Garder ma ville`, `Fonder une
  nouvelle ville`.
- **Number/date formatting:** locale map `{en:'en-US', fr:'fr-FR'}`. `nfInt`
  uses `Intl` grouping (`1,234` / `1 234` with U+202F); `percent(n)` appends
  `%` (English) or NBSP + `%` (French); `money(n)` produces `$10,000` (English)
  or `10 000 $` with NBSP before `$` (French); `signedMoney` prefixes `+`/`-`.
  HUD date template is `{month} {day} · Year {year}` (`Mar 1 · Year 1`) or
  `{day} {month} · An {year}` (`1 mars · An 1`). Decimal displays use locale
  separators (`16.0` / `16,0`, `$1.80 / mois` / `1,80 $ / mois`). English
  formatting and all gameplay numbers remain byte-for-byte baseline.
- **Static DOM + live switching:** static markup uses `data-i18n`,
  `data-i18n-html`, `data-i18n-title`, `data-i18n-aria`. `translateStaticDom()`
  sets `<html lang>`, `document.title`, meta description and those attributes.
  `applyLanguage()` rebuilds the toolbar, resets HUD caches, refreshes mute UI,
  calls `computeLayout()`, reopens any open modal in the new language with
  `quiet=true` (preserving `modalMode`), calls `syncHUD(true)`, re-renders ticker
  history, inspector, active toast text and hover pill, and focuses the active
  language button inside Options. `setLanguage(lang)` accepts `'en'|'fr'`,
  saves, applies and returns boolean; it never resets or pauses the town.
  Ticker headings and toasts are stored as keys/params so history re-renders.

### 6.13 City save, validation and startup resume

- **Storage contract:** manual single slot under `SAVE_KEY = 'hamlet.save.v1'`,
  format `SAVE_VERSION = 1`, fully separate from preferences. There is no
  autosave. Every `localStorage` read/write/remove for the save is wrapped so
  blocked or full storage fails gracefully with a localized inline/toast error
  and leaves the current town and any existing save unchanged. The write is a
  single `setItem` after serializing the snapshot. Saving is available from
  Options, which already freezes simulation, so the snapshot is taken from a
  still town.
- **Payload shape:**
  `{version: 1, savedAt: <epoch ms>, seed, dayTimer, summary: {pop}, state, tiles}`.
  `state` contains only `money, taxRate, speed, paused, day, month, year,
  dayCount, tipIndex, tierIndex, history, flags, seed, built, bulldozed,
  upgraded`. `tiles` is a 484-entry array in row-major order with
  `{ground, tone, seed, deco, dev}`. Each decoration stores only
  `{type, variant, ox, oy, s, seed}`. `dev` is whitelisted by kind: road
  `{kind:'road'}`; park `{kind:'park', variant, seed}`; zone
  `{kind:'zone', zone}`; building
  `{kind:'bldg', zone, level, fill, seed}` plus optional integer `born` and
  `upgraded`. Derived `lv`, `poll`, `wdist`, `shore`, building `x/y/noRoad` and
  `stats` are not saved. Camera, selection, vehicles, floaters, confetti, news
  feed, open modal, sky phase, audio, preferences and derived `env`
  season/weather values/debug override are not saved; season/weather are derived
  from the saved `seed`/`year`/`month`/`day` and reproduce identically on load.
  Saving the same deterministic checkpoint must be small enough for
  `localStorage` (measured ~44.6 KB in the 30-day extended test town).
- **Reading/validation:** parse JSON and validate the whole payload into fresh
  detached objects before mutating anything. Require: version exactly 1;
  integer seed 1..2³²−1; finite savedAt; finite dayTimer 0..5; valid summary
  population; state types/ranges (money finite ±1e12, taxRate integer 5–15,
  speed 1–3, paused boolean, day 1–30, month 0–11, year 1–9999, dayCount/tipIndex/
  counters non-negative integers, tierIndex 0..5, all eight flags boolean,
  history length ≤ 6 with valid month/year, revenue/expenses in 0..1e12 and
  net in ±1e12); exactly 484 tiles with ground
  grass/sand/water, tone 0–4, uint seed, clean decoration list (known types
  `oak|pine|bush|rock|flowers`, variant 0–2, ox/oy ±1, s 0.3–2.5, uint seed,
  max 12 per tile); valid `dev` shapes; water has no decorations or
  development; building zone valid, level 1..3, integer fill 0..cap, uint seed;
  optional born/upgraded 0..1e9. Missing, corrupt, wrong-version, truncated or
  invalid data is treated as no usable save; loading it returns false and leaves
  the current town untouched. Only whitelisted typed fields are restored; saved
  text is never inserted as HTML.
- **Save UI and actions:** `saveGame()` returns false without mutating storage
  if serialization/storage fails; on success it sets a good `saveUi.notice`,
  updates the open Options save section in place and preserves focus on its
  primary button (or shows a toast when Options is closed). It overwrites the
  slot without a confirmation step. `deleteSavedGame()` removes only
  `hamlet.save.v1`, sets a notice/toast, and never changes the current town.
  `readSavedGame()` returns `{status:'ok'|'empty'|'invalid'|'blocked', save,
  info}`; `info` is `{savedAt, day, month, year, pop, money}`. Summary display
  uses the HUD date template with `monthFull`, localized population/money and
  an `Intl.DateTimeFormat` local short date+time.
- **Load pipeline:** validate first; on failure leave everything live
  unchanged. On success close any modal, clear active toasts and transient
  arrays/selection/hover/pointers, rebuild 484 tile objects with fresh `deco`/
  `dev` copies, restore state (tool reset to Inspect, stats null), restore
  `dayTimer`, recompute water distances → land values → stats → land values →
  stats, call `checkMilestones(true)` (silent; no grant, no toast, no confetti),
  `syncCars(true)`, hide inspector, reset camera fit, seed one "welcome back"
  news line, reset HUD caches, sync HUD/ticker, and show a "Welcome back" toast.
  Do **not** run `updateOccupancy()` during load: stored building fills are the
  player's saved occupancy and must be preserved. State speed/paused restore as
  saved; camera, tool and sky do not. Loaded cities continue deterministically:
  extending an uninterrupted run by 30 simulated days must produce identical
  state, stats, money, history and tiles as loading the same checkpoint and
  simulating 30 days.
- **Startup resume:** after `init()` builds the normal seeded starter town,
  binds events and refreshes audio UI, if `readSavedGame().status === 'ok'`, open
  a quiet `resume` modal (no open SFX, no audio context). It shows eyebrow
  "Saved city", title "Continue your Hamlet?", explanatory copy, saved summary
  and two buttons: **Start fresh** and primary, auto-focused **Continue saved
  city**. Start fresh only closes the modal, releasing the already-built
  starter town and leaving the save intact. Continue calls `loadGame()`; failure
  leaves the prompt open. The prompt has no ×, does not close on backdrop click,
  and ignores `Esc`. Language switches re-render it quietly in the new language.
  Every launch with a valid save repeats the prompt, even if the previous
  session chose Start fresh or New.

## 7. Presentation and interface

### 7.1 Art direction and procedural world

- Warm cream paper panels, deep forest-green top/ticker (`#173f35` /
  `#0e2f27`), golden-amber primary buttons (`#f4c15d` / `#f0b143`), coral for
  errors/danger (`#dd6d4c`), ink `#1d372e`. Rounded corners 13–25 px, soft
  multi-layer shadows, subtle inset highlights.
- Fonts: display = `"Iowan Old Style", "Palatino Linotype", "Book Antiqua",
  Georgia, serif`; UI = `"Avenir Next", "Segoe UI", "Helvetica Neue",
  "Nunito Sans", Arial, sans-serif`. No external font files.
- Background: CSS warm radial/linear gradient sky + CSS vignette-style blobs;
  canvas adds a baked-soft cloud sprite (five drifting clouds) and at night 70
  hash-positioned twinkling stars plus deep navy gradient. A canvas slab under
  the map gives the diorama 17 px earth sides and a blurred drop shadow.
- Ground: 5 color tones each for grass, sand and water; procedural grass tufts,
  sand specks, animated water highlights/foam at shorelines, subtle water
  patches. Street tiles draw slate asphalt diamonds with a subtle crown and
  deterministic aggregate flecks, pale concrete sidewalks (0.16 grid-tile strips
  with outer highlight, inner curb line and paving joints) on open edges, white
  edge lines hugging open curbs, dashed white centre lines toward connected
  neighbours, and a small white centre diamond when isolated. Grid-local tile
  coordinates `(u,v) ∈ [-0.5,0.5]²` map via
  `P(u,v) = (cx + (u−v)·HW, cy + (u+v)·HH)`; `RH = 0.5 − 0.16` is the asphalt
  half-width and `LINE = RH − 0.03` the edge-line inset. Centre dashes are
  0.10 grid units long with 0.10 gaps (`s = −0.45 + 0.2k`); 3- or 4-way
  junctions omit centre dashes, while straight/curved tiles approaching a
  junction neighbour (≥3 road connections) draw five-bar white zebra crossings
  just inside the shared edge and trim their centre dashes to `±0.27` first.
  Undeveloped zones draw tinted hatched diamonds, animated
  dashed outlines, a bold R/C/I letter and a pulsing amber "!" badge when no
  street touches them.
- Seasons & weather (cosmetic): `SEASON_GROUND` and `SEASON_FOLIAGE` recolor
  grass, sand, park lawn, oaks, pines, bushes and flowers for spring / summer /
  autumn / winter (spring equals the baseline palette). Autumn oaks turn
  amber/rust; winter frosts the palette, mutes/browns oaks, suppresses wild and
  garden flowers/flower beds, and puts snow caps on trees/roofs when cover is
  active. Weather rendering layers: `drawWeatherBackdrop` (cool overcast wash,
  fog/snow sky tint, before the cloud sprite and stars; cloud cover masks stars
  and boosts cloud alpha), wet road sheen/darkening (`env.wet`) and snow
  wash/drifts (`drawSnowCover` per tile + `drawSnowDrifts` after ground),
  snow caps on `drawFlatRoof`, pitched house roofs and chimneys, `drawWeatherVeil`
  after dusk/night overlays and **before** the lighting pass, and
  `drawWeatherFx` after lighting (≤150 rain streaks, ≤120 snowflakes, 4
  drifting fog bands; stateless hashed loops scaled by viewport area, no
  particle arrays). `drawGround`, `drawRoad`, trees/bushes/flowers, parks and
  roofs read `env.season`/`env.snowCover`/`env.wet` directly; no economic values
  change.
- Procedural architecture (all shapes drawn with Canvas primitives; windows,
  doors, awnings, balconies, roof units, tanks/silos, roof signs, beacons,
  smoke; palette/variant chosen by `seed`):
  - **R1 Cottages:** 4 house shapes (small, long, 2-storey, bungalow) with
    gabled roofs in two ridge orientations, shingle lines, attic windows, trim,
    stone foundation, door, windows, optional chimney + smoke, garden shrubs
    and flowers. Roof/wall palettes are seeded 9/8-entry arrays.
  - **R2 Apartments:** 3 footprint/hue variants, 3–4 floors, 4 palettes, base
    and cornice bands, ground windows/door/canopy, upper window grid + selected
    balconies, flat roof and one of water tank, roof garden, or AC/vent combos.
  - **C1 Corner shops:** 5 palettes, 22-unit height, bright storefront glazing
    on left, display window + glass door on right, striped awnings on both
    faces, wall sign bands with cream glyph bars, cornice, flat roof, AC unit
    plus either water tank or a rooftop sign. Warm spill glows at night.
  - **C2 Office blocks:** 4 palettes, height 44/49/54, 3-column glazing on
    three floors+, ground shopfront grids, awnings, accent sign panel, horizontal
    spandrels, roof AC + either roof sign or water tank + antenna/beacon.
  - **C3 Glass towers:** 4 palettes, 0.37 podium with three-pane storefronts,
    awnings and warm glow, 0.265 shaft of 70–91 px with a 3-column grid of
    reflective glass panes, mechanical accent bands, optional crown (every third
    seed) 7.5 px taller, roof AC, antenna with crossbar and blinking red beacon.
  - **I1 Workshops:** 4 industrial palettes, 16–20 height, corrugated banding,
    roll-up door, small office door, two factory windows, flat roof with
    sawtooth-like monitor and glass panes, AC, skinny striped chimney with
    smoke, crates.
  - **I2 Factories:** 27–33 height, double roll-up doors, window grids, raised
    clerestory monitor with skylights, AC, taller striped smokestack with smoke
    and a crate.
  - **I3 Industrial works:** 36/41 height, double doors, triple window bands,
    large monitor roof, two cylindrical silos with banding and domed highlights,
    tall striped smokestack with smoke, crates.
  - Cut-off buildings additionally draw a floating amber "!" bubble.
- Parks (1 tile each, variant 0/1/2 plus seed variation): **0 Pocket park** —
  curved sand path, lawn, oak/pine, bench, flower beds, bush, lamp; **1 Pond
  garden** — looping path, stone-rimmed pond with ripples, lily pads, animated
  duck, two trees, bench, flowers, bush, lamp; **2 Fountain plaza** — circular
  two-tone paved plaza with radial joints, tiered fountain and animated water
  jets, two trees, flower beds, bench, lamp.
- Wild decorations: broadleaf oaks (4 palettes, layered round foliage, sway),
  pines (3 palettes, stacked tiers), bushes, faceted rocks, flower clusters
  (4 palettes), all deterministic from seed and drawn in depth order.
- Water: 5 teal tones, darker soft patches, two drifting highlights per tile,
  occasional twinkling cross sparkle, shoreline foam lines on edges touching
  non-water tiles (double line, dashed outer line drifting).
- **Day/night lighting:** at dusk a warm gradient/overlay tints the scene; at
  night the sky becomes deep navy with stars, and after the world night tint a
  lighting pass redraws hash-selected lit windows in warm yellow/cream, adds
  additive radial `screen` glows for shop spill light, street lamps, park lamps
  and car headlights, plus blinking red tower/antenna beacons. Ambient time and
  sky keep moving while paused or in modals; cars freeze with pause/modal.

### 7.2 Screen layout (desktop)

- **Top bar** fixed 14 px inset, min-height 66, radius 21, z-index 30:
  brand logo tile + "Hamlet"/"Mayor's Desk"; four stat cards (Treasury,
  Citizens, Jobs `filled / cap`, Happiness `%`); date + season block; segmented
  time controls (pause button, 1×, 2×, 3×); top actions (primary gold Budget,
  speaker quick-mute, fullscreen toggle, Help, Options, New). Icons are inline
  SVGs; all button labels hide at ≤ 1280 px (quick-mute and fullscreen are
  always icon-only). Quick-mute uses `aria-pressed` + localized
  `title`/`aria-label`, swaps waves/slash paths and adds `.muted`. The
  fullscreen toggle uses the same `aria-pressed` + localized `title`/`aria-label`
  pattern, swaps `.fs-enter`/`.fs-exit` icons, adds `.is-fullscreen`, hides
  itself (`hidden`, `display:none`) when the browser has no Fullscreen API, and
  refreshes on `fullscreenchange`/`webkitfullscreenchange`, init and language
  switches.
- **Toolbar** left 16 / top 98, radius 20, vertical 46 px buttons in order:
  Inspect, Road, R, C, I, Park, separator, Bulldoze. Each has hover/focus
  tooltip to the right (localized name + localized cost/Free), hotkey badge,
  active gradient.
- **Demand card** left 16 / bottom 76: "Demand" eyebrow + three 56 px tracks
  (R green, C blue, I amber) with animated-height fills and R/C/I labels;
  titles show exact demand percentages on hover.
- **City status card** right 16 / bottom 76, width 274: "City status" eyebrow,
  "N to go" chip, tier icon tile, serif title, next target, gradient progress
  bar, fraction + percent, divider, advisor avatar (hard-hat icon) + hint.
- **Inspector** right 16 / top 98, width 276, hidden by default; opens on
  Inspect click; fades/slides; includes colored badge, title, subtitle, blurb,
  optional meter, rows and colored note (warn/ok/hint). Selecting a non-Inspect
  tool hides it; zoom controls fade out while it is open.
- **Zoom controls** right 16, vertically centred, radius 15: +, −, recenter.
- **Ticker** bottom 14, height 48, radius 16: gold dot + localized badge
  ("Hamlet Herald" / "Le Héraut d’Hamlet"), divider, flexible ellipsis text,
  desktop shortcut hints (localized `Right-drag pan`, `Scroll zoom`,
  `Space pause`, `1–7 tools`). On mobile it becomes a 2-line clipped ticket
  without badge/hints.
- **Hover pill** fixed, transform `translate(-50%, -100%)`, dark pill; in
  Inspect shows color dot + localized tile title + hint; for tools shows name +
  localized cost, or red-equivalent reason/"Not enough funds". Hidden while
  dragging/panning or in modals and disabled for touch.
- **Toasts** top centre; JS `computeLayout()` sets inline
  `top = max(92, round(topbar.bottom + 12)) px` so the stack clears the top bar
  at every wrap/language (92 px desktop, 158 px at 390 px mobile), max 480 px
  wide, stack gap 8.
- **Modals** overlay z-index 80, blurred backdrop, centred cream sheet, radius
  25, max-height `100vh − 36px`, overflow auto, close × at top-right (except the
  startup saved-city prompt), entrance scale/slide animation. `modalMode` is
  `'resume' | 'budget' | 'help' | 'options' | 'newcity' | null`; all pause
  simulation/traffic.

### 7.3 Modals

- **Budget:** eyebrow "City finances", title "Monthly Budget", pill "Next
  ledger in N days" (`N = max(1, 31 − day)`), subtitle `Year Y · Month · projected
  from today's city`; two cards — Revenue (total `+$…` with rows Residential
  tax, Commercial tax, Industrial tax, colored dots) and Expenses (total `−$…`
  with rows Streets, Parks & recreation, City services & upkeep); a gradient net
  banner (`Projected monthly balance`, `+$… / month`, negative style when < 0);
  tax box with "Property tax rate", live `%`, 5–15 range slider, 5% / 15%
  labels and dynamic callout; "Recent ledgers" bar chart (last six months
  chronological, net labels, green positive / coral negative bars, empty state
  "No ledgers closed yet. Your first statement arrives when the month ends.");
  explanatory footnote; "Back to the city" primary button.
- **Help:** eyebrow "Mayor's handbook" (`Manuel du maire`), title "How to grow
  Hamlet" (`Comment développer Hamlet`), subtitle, 4 numbered steps (streets &
  zones, demand bars, monthly ledger, skyline/tiers); two boxes: color legend
  (Residential, Commercial, Industrial, Park, Street) and controls grid
  (Left-drag, Right-drag, WASD/arrows, Scroll, Space, 1–7, F, M, Esc); costs
  footnote; a note that Hamlet does not save automatically and pointing to
  Options → Saved city for the one local town slot; "Got it, Mayor" button. All
  copy localized via `tr`.
- **Options:** narrow sheet with eyebrow "Settings" (`Réglages`), title
  "Options", explanatory sub mentioning settings are remembered and the city
  can be saved below; language box (`Language`/`Langue`, two `.lang-btn`
  buttons English/Français with `.active` + `aria-pressed`); audio box with
  Music toggle + Volume slider/output (0–100, `%`), Sound effects toggle +
  Volume slider/output, disabled styling when toggled off; mute-all toggle that
  syncs with `prefs.muted` and the top-bar speaker button; a **Saved city**
  (`Ville enregistrée`) box; "Back to the city" button. Toggle buttons expose
  `aria-pressed` and localized `aria-label`; sliders save/update live;
  language click calls `setLanguage()` and `applyLanguage()` reopens this modal
  quietly, focusing the active language button. No "Apply" step.
  - Saved-city box with no usable save: short explanation ("Keep this Hamlet
    on this device so you can continue later. One city can be saved at a
    time.") and primary **Save city** (`Enregistrer la ville`).
  - With a save: shows local saved time (`Saved {when}` / `Enregistrée :
    {when}`), game date via `{month} {day} · Year {year}` with full month, and
    `Population {pop} · Treasury {money}`; primary **Save city**, **Load saved
    city** (`Charger la ville enregistrée`) and quiet-danger **Delete save**
    (`Supprimer la sauvegarde`); note that saving replaces the stored city and
    loading replaces the current town.
  - **Load saved city** swaps the box to an inline confirmation: "Replace your
    current city with the saved one? Unsaved progress in the current town will
    be lost." with Cancel and primary Load saved city. Confirming runs
    `loadGame()`, closes Options on success, and leaves the confirmation with a
    bad notice on failure.
  - **Delete save** swaps to an inline confirmation: "Delete the saved city?
    Your current city will stay as it is." with Cancel and danger **Delete
    saved city**. Cancel restores the prior button and focus; confirming removes
    only the save and shows a good notice.
  - **Save city** overwrites immediately, shows a good notice (or a bad
    storage error), refreshes the summary and returns focus to the Save button.
    A save/delete/load inline notice is a status line inside the box; when the
    action is invoked through the debug API with Options closed, the same
    message appears as a localized toast. Language switching while Options is
    open preserves the current confirmation or notice and retranslates it.
- **New City:** small sheet with gold refresh icon, eyebrow "New map", title
  "Start a new city?", explanation, three bullets (new shoreline/forest, same
  cozy starter street, clean $10,000/March 1), a note that any saved city stays
  available in Options, buttons "Keep my city" / primary "Found a new city".
  Confirming calls `startNewCity()` → random seed → reset → toast "A fresh
  start", without touching the save. All copy localized.
- **Saved-city prompt (`resume`):** narrow sheet with mint save/disk icon,
  eyebrow "Saved city", title "Continue your Hamlet?", explanation that a saved
  city is waiting and starting fresh will not delete it, saved summary block
  (same fields as Options), note that starting fresh keeps the save available
  in Options, buttons "Start fresh" and primary **Continue saved city**
  (`Reprendre la ville enregistrée`). No close button. Opened quietly on
  startup with focus on Continue; language switch re-renders it quietly.
- All modals except the startup saved-city prompt: backdrop click, × button,
  `[data-close]` buttons or `Esc` close; auto-focus `[data-autofocus]`, else
  `.modal-close`, else the first button on open; body of modal selectable while
  HUD remains non-selectable. Opening plays the soft `open` SFX, closing plays
  `close` (quiet re-renders on language switch suppress `open`). The saved-city
  prompt only resolves via its two action buttons.

### 7.4 Responsive behavior

- Breakpoints and effects: **≤ 1280** (hide brand subtitle; tighten stats; hide
  Budget/Help/Options/New labels, keeping speaker and fullscreen icon-only;
  tighten gaps);
  **≤ 1080** (hide stat labels; smaller brand/logo; narrower City status; fewer
  ticker hints; toolbar/inspector top 92); **≤ 860** (hide City status card,
  hide season label, compact timebox, hide ticker hints); **≤ 760** (wrapping top
  bar: brand+time row, action-button row when needed, full-width stat row —
  two rows around 500 px but three rows/138 px tall at 390 px; bottom horizontal
  toolbar above ticker; compact right-bottom demand card with no title; zoom +/−
  hidden while the 38 × 38 recenter button remains floating (panel 47.6 × 47.6,
  bottom 147 px; hidden when the inspector is open); bottom-sheet inspector
  above the dock (bottom 166 px) with
  `max-height: min(42vh, calc(100vh − var(--ui-top) − 166px))`; two-line ticker;
  single-column budget/help grids; Options modal fits 390 px (346 × 808 measured
  after animation, internal scroll for the added Saved city box, all controls
  reachable including Back to the city); resume prompt 346 × 417 fits without
  scrolling; smaller modal padding/title; touch tooltips/kbd hidden; toast top
  comes from `computeLayout()` below the live top bar, measured 158 px at
  390 px; map fit respects the live topbar/dock/ticker rects);
  **≤ 420** (compact demand card stacks above the toolbar at bottom 125 px;
  recenter panel and inspector bottom 202 px, inspector
  `max-height: min(42vh, calc(100vh − var(--ui-top) − 202px))`; no dock overlap);
  **max-height 740 & min-width 761** (hide advisor, smaller toolbar/tool buttons
  and demand track); **max-height 650 & min-width 761** (shift demand card to
  left 78, hide ticker hints; mobile is unaffected so the demand card is never
  stretched); reduced-motion media query collapses CSS animation/transition
  durations; canvas ambience and audio are not gated.
- Phone measurements and remaining caveats for the reference implementation:
  at 390 × 844 (DPR 2, mobile/touch, French) fitZoom is 0.250, the map spans
  x = 12–378 and y ≈ 285–509, the toolbar (296.6 × 48.6) and demand card
  (91.6 × 71.1) are stacked with a 6.4 px gap, and the recenter panel sits
  5.9 px above the demand card. Smaller portrait viewports (360 × 740 → 0.2295,
  320 × 640 → 0.2022) and short landscape (740 × 360 → 0.1112,
  568 × 320 → 0.0588) fit the whole map, though very short landscape windows
  shrink it to a tiny plan until pinched. The six-button action row (Budget,
  mute, fullscreen, Help, Options, New) keeps the 390 px top bar at three rows
  (138 px; action row 229.6 px with no child overlap). Desktop fit/topbars are
  unchanged (1442 × 902 → 0.8236). Physical phones are still unverified.

## 8. Debug API — `window.Hamlet`

Exposed immediately after init (the script runs at end of body; `init()` runs
directly or on `DOMContentLoaded`):

- Getters: `state` (live state), `tiles` (live tile array), `cars` (live vehicle
  array), `camera` (live camera `{x, y, zoom, fitZoom, target, userMoved}`),
  `layout` (live safe-area layout `{ax, ay, availW, availH, left, right, top, bottom}`),
  `modalMode` (`null | 'resume' | 'budget' | 'help' | 'options' | 'newcity'`).
- Constants: `TOOLS`, `ZONES`, `TIERS`, `DAY_SECONDS`; displayed `name`/`tip`/
  `levelNames`/`blurb` getters follow the current language.
- Methods: `setTool(id, silent?)`, `applyTool(tool, x, y)`, `canApply(tool, x, y)`,
  `simulateDay()`, `simulateDays(n)`, `recomputeStats()`, `updateLandValues()`,
  `updateOccupancy()`, `syncHUD(force?)`, `fitView(animate)`, `recenterView()`,
  `zoomStep(factor)`, `resetGame(seed)`, `startNewCity()`, `openBudgetModal()`,
  `openHelpModal()`, `openOptionsModal()`, `openNewCityModal()`,
  `openResumeModal()`, `closeModal()`, `showInspector(x, y)`, `hideInspector()`,
  `setSpeed(n)`, `togglePause()`, `toggleFullscreen()`, `isFullscreen()`,
  `isFullscreenSupported()`, `setSkyPhase(p)`, `setMoney(v)`,
  `getEnvironment()`, `setWeather(kind)`, `saveGame()`, `loadGame()`,
  `deleteSavedGame()`, `getSaveInfo()`.
- Fullscreen hooks: `toggleFullscreen()` requests entry/exit on
  `document.documentElement` and returns a boolean (false when unsupported or
  the call throws; async browser rejection is swallowed and only refreshes the
  button UI); `isFullscreen()` reports whether a fullscreen element is active;
  `isFullscreenSupported()` reports Fullscreen API availability. Fullscreen
  state is browser-owned and is never stored in preferences or city saves.
- Environment hooks: `getEnvironment()` returns a rounded snapshot
  `{season, weather, override, cloud, rain, snow, fog, wet, snowCover}` after
  refreshing targets from state; `setWeather(kind)` accepts
  `'clear'|'cloudy'|'rain'|'snow'|'fog'|'auto'`, sets the debug override and
  snaps smoothed values (returns boolean); `resetGame`/`loadGame` reset
  `override` to `'auto'`.
- Save hooks: `saveGame()` serializes/validates current state and writes
  `hamlet.save.v1`, returning boolean (no Options button needed; UI notice/toast
  and Options box update); `loadGame()` validates the saved payload and applies
  it without a UI confirmation, returning boolean and leaving the current town
  untouched on failure; `deleteSavedGame()` removes the slot and returns
  boolean; `getSaveInfo()` returns `{savedAt, day, month, year, pop, money}` for
  a valid save or `null`; `openResumeModal()` opens the startup saved-city
  prompt only when a valid save exists and returns boolean. These bypass dialog
  confirmation by design and are debug helpers, not a security boundary.
- Localization/audio hooks: `setLanguage('en'|'fr')` (saves prefs, re-renders
  live, returns boolean), `getLanguage()` → `'en'|'fr'`,
  `getPreferences()` → `{lang, musicOn, sfxOn, musicVol, sfxVol, muted}`,
  `setAudioPrefs(partial)` (updates only audio keys, clamps volumes, saves,
  applies live, returns prefs), `getAudioState()` → `{supported, unlocked,
  contextState, playingMusic, barIndex, musicOn, sfxOn, musicVol, sfxVol,
  muted, rms, peak}` (RMS/peak measured from the analyser before destination),
  `playSfx(name)` → boolean for `click|open|close|road|zone|park|bulldoze|
  invalid|upgrade|tier|ledger|newcity` (respects unlock/enabled/muted/throttle).

`simulateDay()` is the same routine the real-time loop calls (it updates HUD,
ticker, toasts and milestones, so synchronous batches can queue toasts/confetti
which dismiss on real-time timers). `resetGame(seed)` resets the entire world,
state, feed, overlays, inspector, camera fit and tool to Inspect, but keeps the
current language and audio preferences. Tool and stat helpers call
`afterWorldChange()` where applicable. These live objects and preference
mutators are a debug surface, not a sandboxed API.

## 9. Acceptance criteria

A rebuild is complete when all of the following hold in a desktop browser:

1. Page loads with **no console messages/errors**, no `AudioContext` before a
   user gesture (`contextState: "none"`, `unlocked: false`), no network requests
   beyond the HTML document itself, and a visible canvas scene. In an English
   locale the title is `Hamlet — A Tiny City Builder` (French locale:
   `Hamlet — Un petit constructeur de ville`). `window.Hamlet` is present and
   baseline values match §3 (seed 20260421, 110 citizens, 60/64 jobs, 70%
   happiness, demand 31/80/43, 23 buildings, 18 streets, 2 parks, 11 cars,
   $10,000, 9% tax, 1×).
2. Rendering: all 23 starter buildings, roads, two distinct parks, bay with
   foam, trees, clouds, 11 vehicles and UI panels render at fit zoom; elements
   are depth-sorted, no blank canvas, no overlapping top-bar widgets at
   ≥ 1280 px. A night phase (debug `setSkyPhase(0.8)`) shows navy sky, stars,
   lit windows, lamps and glows while the UI stays readable. Season/weather
   checks: default Mar 1 Year 1 seed 20260421 is `spring`/`clear`; overriding
   each of `clear/cloudy/rain/snow/fog` changes only visuals (cloud/rain/snow/
   fog/wet/snowCover snapshots match presets, fixtures unchanged); advancing
   through 270 simulated days cycles spring→summer→autumn→winter and selects
   deterministic weather from `weatherKindFor`; winter snow shows frosty
   ground, snow caps and flakes; save→load reproduces season/weather exactly
   with no weather fields in the save JSON.
3. Controls: toolbar clicks and keys 1–7 switch tools; left-drag paints
   contiguous road/zone tiles with correct costs; right-drag pans; wheel zooms
   around the cursor; WASD pans; F animates back to fit; Space pauses/resumes;
   H/Esc open/close help; `M` and the speaker button mute/unmute; the top-bar
   fullscreen button enters/leaves browser fullscreen, updating `isFullscreen()`,
   `.is-fullscreen`, `aria-pressed`, localized title/aria-label and enter/exit
   icons, while the button hides itself when the API is unavailable; Options
   opens its modal; Esc exits modals (except the startup saved-city prompt)/
   inspector/tool. No-op invalid clicks never charge money or crash. Modals freeze
   simulation/traffic but not music or the sky. Touch/pen Inspect must not open
   the inspector on `pointerdown`: with the first finger on a building, adding a
   second pointer and pinching changes zoom with the inspector staying hidden
   through and after release (measured 0.824 → 1.647 at 1442 × 902 and
   0.250 → 0.500 at 390 × 844); the mobile recenter button returns to 0.250; a
   single tap (≤ 10 px movement) opens it, while a drag, `pointercancel`, blur
   or second pointer cancels the pending tap. Mouse Inspect still opens on
   pointerdown, and touch build-tool drags still paint.
4. Budget modal: at baseline it shows revenue +$528 (R $317, C $95, I $117),
   expenses −$133 (Streets $32, Parks $20, Services $81), balance +$395 / month
   and "Next ledger in 30 days". Setting 13% updates tax to 13, happiness
   70% → 62%, demand 31/80/43 → 27/77/41, and projected net to +$630 / month
   with the steep hint; restoring 9% restores the baseline.
5. Inspector: clicking the starter cottage at (8,10) shows "Cottages",
   Residential · Level 1 of 3, Residents 6/6, Land value 67/100, Connected,
   city tax ~$17/month and an upgrade hint. A zoned parcel with no adjacent
   road shows the waiting-zone warning and an amber badge on the map.
6. Growth fixture: reset, then apply **11 road tiles, 14 R zones, 8 C zones, 4 I
   zones** using these coordinates:

   - Roads: (2,11),(3,11),(4,11),(5,11),(16,11),(11,3),(11,4),(11,5),(11,6),
     (11,16),(11,17)
   - R: (4,10),(5,10),(2,12),(3,12),(4,12),(5,12),(10,5),(10,6),(12,5),(12,6),
     (10,3),(12,3),(16,10),(16,12)
   - C: (10,7),(12,7),(15,10),(15,12),(10,4),(12,4),(2,10),(3,10)
   - I: (10,16),(12,16),(10,17),(12,17)

   Total spend $480 (money $9,520). Then `simulateDays(30)` must yield:
   **buildings 42, pop 210, jobs 115/170, caps [244, 98, 72], happy 67%,
   demand 46/100/63, tier index 2 (Village), money $10,837, ledgers [817]**;
   and 60 more days must yield **buildings 49, pop 304, jobs 167/204, caps
   [304, 132, 72], happy 65%, demand 40/100/94, tier index 2, money $13,288,
   ledgers [1251, 1200, 817]**. This fixture pins demand keys, growth/upgrade
   probabilities, occupancy apportionment, land values, budget factors and
   grant order.
   - Untouched-starter fixture: reset and immediately `simulateDays(30)` (no
     real-time ticks in between) → **5 upgrades**, caps **130 / 48 / 40**,
     pop **116**, jobs **63 / 88**, happy 70%, demand **46 / 71 / 49**, money
     **$10,422.24**, one ledger (revenue $558, expenses $135, net +$422).
7. Ambience/traffic: cars move only while the simulation is unpaused and no
   modal is open; pausing freezes them and the day timer while sky/water/sway
   continue. Removing a street removes vehicles that depended on it.
8. New City: the confirm modal explains replacement and notes that any saved
   city stays in Options; confirming generates a new random map and starter
   town, resets money/date/tax/speed, closes modals and fits the camera, with a
   "A fresh start" toast and no console errors. The saved-city slot, if present,
   is byte-for-byte unchanged.
9. No external requests, assets or audio files; only the HTML document is
   requested. JS extracted from the single inline `<script>` passes
   `node --check`.
10. City save: with no save, refresh boots the seeded starter town with no
    prompt; `localStorage` holds only `hamlet.prefs.v1`. After **Save city** in
    Options, `hamlet.save.v1` exists separately and the summary shows the saved
    date, population, treasury and local time. Reloading opens the quiet
    `resume` prompt (no audio context, focus Continue; backdrop, × and `Esc`
    cannot dismiss it). Continue restores money, tax, speed/pause, calendar,
    tier, flags, counters, history, partial-day timer, terrain/tile seeds, all
    decorations/dev (building level, fill, seed, born/upgraded) and recomputed
    stats; stored occupancy is preserved, no milestone grant/toast/confetti is
    replayed, cars respawn, tool resets to Inspect and the camera fits.
    Start fresh and New keep the save. Options load asks first; delete asks and
    changes only the slot. Save → load → simulate 30 days produces exactly the
    same state/stats/history/tiles as continuing uninterrupted for 30 days.
    Invalid JSON, wrong version, truncated tiles, a road on water, a building
    fill above cap, an unknown decoration type, bad state types or bad history
    all fail validation and leave the live town untouched. Blocked/full
    `setItem`, `getItem` and `removeItem` fail gracefully, preserve any existing
    save and show a localized error. Measured reference save checkpoint:
    ~44.6 KB; uninterrupted extension and reloaded extension both reached
    money $26,177.60, dayCount 60, pop 147, two ledgers, tier 1 (Settlement).
11. Audio: after a trusted click/keypress the context is `running`, unlocked
    true and the music scheduler is advancing bars with non-silent analyser
    output at defaults (music 55 / SFX 70, unmuted; measured music RMS ≈
    0.02–0.06, peaks ≤ ~0.16 here, not a strict level requirement). All named
    SFX trigger without clipping; build-group throttling prevents spam. Speaker
    button and `M` toggle `muted`, quick-mute label/aria-pressed update, music
    stops (`playingMusic:false`, RMS 0) and resumes on unmute. Options toggles
    and 0–100 sliders update gains/preferences live. Hiding the tab suspends the
    context and stops scheduling; returning resumes. Preferences survive reload;
    without a save the town resets to the starter village, while a valid save
    triggers the resume prompt. Missing Web Audio leaves the game silent and
    error-free.
12. Localization: fresh storage + a `fr-*` browser language boots French
    (`<html lang="fr">`, French title/meta, `10 000 $`, `70 %`, `1 mars · An 1`,
    `Bourgade`, `Le Héraut d’Hamlet`, localized toolbar/tooltips/inspector/hover
    pills/news/toasts/validation reasons/Help/Budget/Options/New City and
    saved-city/resume copy, plus dynamic fullscreen labels `Passer en plein
    écran` / `Quitter le plein écran`). Switching `fr → en → fr` — including
    while any modal, the saved-city prompt or fullscreen itself is active —
    updates every visible surface and
    ticker/toast history immediately with zero leftover `{placeholder}` tokens
    or English strings in French mode, without resetting town state; an open
    load/delete confirmation or save notice is preserved and retranslated.
    English shows baseline `$10,000`, `70%`, `Mar 1 · Year 1`, `Settlement`,
    `Hamlet Herald`. Language/audio prefs and any saved city persist; the live
    unsaved town does not.
13. Responsive/layout: at 1442 / 1302 / 1280 px no top-bar child overflows or
    overlaps; all action labels are icon-only at ≤ 1280 px (mute and fullscreen
    are always icon-only); desktop fit is unchanged (0.8236 at 1442 × 902 DPR
    1.25). At 390 × 844 (DPR 2, mobile/touch, French) the six-button action row
    wraps the top bar to three rows within 374 px with no child overlap (138 px
    tall; action row ~229.6 px wide), toasts are placed 12 px below it (158 px),
    the body has no horizontal scroll, the startup prompt fits (346 × 417), and
    the Options modal (including the Saved city box) stays inside the viewport
    (346 × 808) and scrolls internally so every control, including Back to the
    city, is reachable. The map fits fully (fitZoom 0.250, x = 12–378) clear of
    the top bar and bottom dock; the demand card stacks above the toolbar
    (no overlap, 6.4 px gap), the recenter button (47.6 × 47.6) sits above the
    demand card with zoom +/− hidden, and the inspector opens above the demand
    card while hiding recenter. At ≤ 420 px the demand card stacks above the
    toolbar; at 360 × 740 and 320 × 640 the whole map fits (0.2295 / 0.2022);
    short landscape (740 × 360 / 568 × 320) fits inside the safe strip
    (0.1112 / 0.0588); the desktop `max-height: 650` demand shift to left 78
    still applies only at ≥ 761 px.
14. Debug API surface in §8 is callable and behaves as described.

## 10. Current scope limits

- Desktop-first; narrow phone portrait now fits the whole map, clears the dock
  and separates Demand/toolbar (recenter-only zoom panel), but the six-button
  top bar still wraps to three rows at 390 px (138 px) and very short landscape
  windows shrink the fitted map to a tiny plan until pinched. Physical phones,
  notches/safe areas and iOS/Android browsers remain unverified.
- Persistence is one manual local save slot plus language/audio preferences.
  There is no autosave, named slots, export/import, cloud sync, save history or
  undo; clearing site data removes the save. Start fresh and New preserve the
  slot. No multi-tile brush, adaptive quality, FPS governor or reduced-motion
  gating of canvas ambience/audio.
- Audio is synthesized Web Audio only (no samples/audio files); signal levels and
  non-silence were checked programmatically, not judged by human listening or on
  physical speakers/phones. Only English and French (`fr-FR`) are bundled.
- The `env` season/weather layer is cosmetic only: it has no growth, demand,
  happiness, budget or audio effect. Weather particles/transitions are not
  gated by `prefers-reduced-motion` (same as sky/water). Reduced-motion CSS and
  ambience limits below still apply.
- Fullscreen uses the browser Fullscreen API (standard with a WebKit-prefixed
  fallback). The button hides itself when the API is absent; browser or OS
  policies (embedded frames, kiosk restrictions, some mobile browsers) can
  refuse entry, leaving the view and game state unchanged without errors.
- FPS/performance profiling on low-end or high-DPR hardware has not been
  recorded; the map slab drop shadow intentionally uses one per-frame
  `ctx.filter = 'blur(16px)'` pass and the cloud sprite blur is baked once.
- Only Chrome 159 desktop has been used for verified checks; mobile/touch was
  emulated at 390 × 844 DPR 2 without console errors.
