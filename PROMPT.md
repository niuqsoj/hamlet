# Build prompt — Hamlet

Use this document as the complete specification for building **Hamlet** from
an empty directory. It is self-contained and matches the shipped reference
implementation and its verified baseline (last verified **2026-12-21**, Windows
Chrome 159). Gameplay numbers, formulas, UI copy/behavior, the test hook and the
acceptance checks are requirements; visual palettes and secondary copy may use
equivalent wording/hues where no exact value is given.

---

## 1. Mission

Build a cozy, immediately playable **isometric city builder** in one HTML file.
The player inherits a small starter town — a Settlement on a bay shoreline — and
extends it by painting streets, residential/commercial/industrial zones and
parks. A living simulation of demand, housing, jobs, land value, pollution,
happiness, taxes and city milestones reacts to every choice. The whole thing
must feel like a finished little toy: tactile building, a living day/night
landscape with traffic and lit windows, inspectable tiles, an advisor, a monthly
budget with adjustable taxes, and satisfying growth from cottages to glass
towers.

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

Non-negotiables:

1. **No build step, package manager, framework, bundler or dependency.** No
   modules/imports are required; vanilla JavaScript, Canvas 2D, CSS and Pointer
   Events only.
2. **No network requests or external assets.** No external fonts, images,
   audio, libraries or analytics. Use system font stacks, inline SVG icons and
   a `data:` SVG favicon so `/favicon.ico` is not requested. All art is
   procedural Canvas 2D + DOM/CSS.
3. **No audio and no persistence** in this version. Refresh resets to the
   seeded starter town; New generates a fresh random map. No localStorage.
4. **Serve over HTTP** for reproducible checks (`python3 -m http.server 8123`).
   There are no fetches/imports, so direct file opening is not the supported
   verification path.
5. **Desktop is the primary target.** A responsive layout and touch
   pinch/one-finger tool input are included, but the known 390 px portrait
   behavior (fit-zoom floor 0.32 cropping the map by ~30 px per side and a
   ~14 px Demand-card/toolbar overlap) is documented rather than claimed as
   mobile-first perfection.
6. **The debug API is part of the deliverable.** `window.Hamlet` must exist
   after load and expose the members in §8.
7. The page title is **`Hamlet — A Tiny City Builder`**; the brand block
   reads **`Hamlet`** over **`Mayor's Desk`**; the ticker badge reads
   **`Hamlet Herald`**.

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
- Safe layout for fit/anchors: topbar/ticker DOM rects are read. Desktop side
  margins 82 / 18 px; at `< 760 px` width margins become 12 / 12 px.
  `top = min(innerHeight − 190, topbar.bottom + 10)`,
  `bottom = max(top + 110, ticker.top − 10)`, anchor `(ax, ay)` = centre of that
  safe area.
- Fit: `fitZoom = clamp(min(availW / 1464, availH / 899), 0.32, 1.25)` and
  centre `(0, 310)` (the 22 × 22 world's island slab spans `x ∈ [−704, 704]`,
  `y ∈ [−138, 721]` including slab and tall towers).
- Zoom limits: `minZoom = max(0.30, fitZoom × 0.55)`, max **2.7**. Zooming at a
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
  input only builds/inspects.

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

- Tool definitions carry `name`, `key`, `cost`, `color`, `dark`, `tip` and an
  inline 24 × 24 SVG icon. Toolbar tooltips show label + cost ("Free" for
  Inspect); active tool gets its zone/tool gradient and a pressed state.
- `canApply(tool, x, y)` returns `{ ok, cost, reason? }`. `applyTool` validates,
  checks funds, deducts cost, adds a floating `-$cost` label, clears wild
  decoration, mutates the tile and calls the world-change refresh (land values,
  stats, vehicles, inspector, HUD). Invalid clicks cost nothing.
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
| `+` / `=` / `-` | Zoom step around anchor |
| `Esc` | Close modal → else close inspector → else return to Inspect |
| Zoom buttons | + (×1.25), − (×0.8), recenter |
| Touch one finger | Active build tool paints; Inspect taps select |
| Touch two fingers | Pinch zoom + pan around midpoint |

- Modals freeze simulation and vehicle movement; they do not freeze the ambient
  sky, water, cloud or sway time. Canvas events stop when the pointer is over
  DOM panels.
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
- Ticker: `pushNews(text, show=true)` ignores duplicates of the current top
  item, unshifts, keeps at most 7. New shown items reset to index 0 and swap
  text with a 175 ms fade. Without new items, rotate to the next feed entry
  every 8.5 s. Reset seeds the feed with welcome first, then the pan/zoom/tools
  tip.
- Every 9th simulated day (`dayCount % 9 === 0`) auto-news picks the first
  applicable: waiting parcels, unemployment > 10%, C demand > 75%, R demand
  > 65%, happiness < 48, happiness ≥ 82, else a rotating flavor line (birds,
  café, farmers' market, library puzzle club, etc.).
- Toasts: top centre stack, max 3 (oldest removed), auto-dismiss 5.2 s with a
  0.3 s exit. Used for first ledger, tier-ups, insufficient funds and fresh
  city. Each has an icon tile, bold serif title, one/two-line body and tone
  (`good | bad | gold`).
- Floating labels follow world anchors: building upgrade "Upgraded!" (green),
  tool costs `-$N`, milestone text not needed; lifetime 1.25 s, rise and fade.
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
  patches. Street tiles draw asphalt diamonds, sidewalk curbs on open edges,
  dashed amber center markings toward connected neighbors, and a small center
  mark when isolated. Undeveloped zones draw tinted hatched diamonds, animated
  dashed outlines, a bold R/C/I letter and a pulsing amber "!" badge when no
  street touches them.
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
  Help, New). Icons are inline SVGs; labels hide at ≤ 1280 px.
- **Toolbar** left 16 / top 98, radius 20, vertical 46 px buttons in order:
  Inspect, Road, R, C, I, Park, separator, Bulldoze. Each has hover/focus
  tooltip to the right (`name` + `$cost`/Free), hotkey badge, active gradient.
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
- **Ticker** bottom 14, height 48, radius 16: gold dot + "Hamlet Herald",
  divider, flexible ellipsis text, desktop shortcut hints (`Right-drag pan`,
  `Scroll zoom`, `Space pause`, `1–7 tools`). On mobile it becomes a 2-line
  clipped ticket without badge/hints.
- **Hover pill** fixed, transform `translate(-50%, -100%)`, dark pill; in
  Inspect shows color dot + tile title + hint; for tools shows name + cost, or
  red-equivalent reason/"Not enough funds". Hidden while dragging/panning or in
  modals and disabled for touch.
- **Toasts** top centre (92 px below top), max 480 px wide, stack gap 8.
- **Modals** overlay z-index 80, blurred backdrop, centred cream sheet, radius
  25, max-height `100vh − 36px`, overflow auto, close × at top-right, entrance
  scale/slide animation.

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
- **Help:** eyebrow "Mayor's handbook", title "How to grow Hamlet",
  subtitle, 4 numbered steps (streets & zones, demand bars, monthly ledger,
  skyline/tiers); two boxes: color legend (Residential, Commercial, Industrial,
  Park, Street) and controls grid (Left-drag, Right-drag, WASD/arrows, Scroll,
  Space, 1–7, F, Esc); costs footnote; "Got it, Mayor" button.
- **New City:** small sheet with gold refresh icon, eyebrow "New map", title
  "Start a new city?", explanation, three bullets (new shoreline/forest, same
  cozy starter street, clean $10,000/March 1), buttons "Keep my city" / primary
  "Found a new city". Confirming calls `startNewCity()` → random seed → reset →
  toast "A fresh start".
- All modals: backdrop click, × button, `[data-close]` buttons or `Esc` close;
  auto-focus `.modal-close` on open; body of modal selectable while HUD remains
  non-selectable.

### 7.4 Responsive behavior

- Breakpoints and effects: **≤ 1280** (hide brand subtitle; tighten stats; hide
  Budget/Help/New labels; tighten gaps); **≤ 1080** (hide stat labels; smaller
  brand/logo; narrower City status; fewer ticker hints; toolbar/inspector top
  92); **≤ 860** (hide City status card, hide season label, compact timebox,
  hide ticker hints); **≤ 760** (wrapping top bar with brand/time row and stat
  row, bottom horizontal toolbar above ticker, compact right-bottom demand card
  with no title, hidden zoom controls, inspector as bottom sheet above dock,
  two-line ticker, single-column budget/help grids, smaller modal padding/title,
  touch tooltips/kbd hidden, toast top 128); **max-height 740 & min-width 761**
  (hide advisor, smaller toolbar/tool buttons and demand track); **max-height
  650** (shift demand card to left 78, hide ticker hints). Reduced-motion
  media query collapses CSS animation/transition durations; canvas ambience is
  not gated.
- Documented phone-portrait caveats for the current implementation:
  fit zoom clamps at 0.32 on 390 px width (map ≈ −30..420, clipped ~30 px per
  side), compact Demand card overlaps the toolbar edge by ~14 px. Desktop and
  landscape tablet remain the reference form factors.

## 8. Debug API — `window.Hamlet`

Exposed immediately after init (the script runs at end of body; `init()` runs
directly or on `DOMContentLoaded`):

- Getters: `state` (live state), `tiles` (live tile array), `cars` (live vehicle
  array), `camera` (live camera `{x, y, zoom, fitZoom, target, userMoved}`),
  `layout` (live safe-area layout `{ax, ay, availW, availH, left, right, top, bottom}`),
  `modalMode` (`null | 'budget' | 'help' | 'newcity'`).
- Constants: `TOOLS`, `ZONES`, `TIERS`, `DAY_SECONDS`.
- Methods: `setTool(id, silent?)`, `applyTool(tool, x, y)`, `canApply(tool, x, y)`,
  `simulateDay()`, `simulateDays(n)`, `recomputeStats()`, `updateLandValues()`,
  `updateOccupancy()`, `syncHUD(force?)`, `fitView(animate)`, `recenterView()`,
  `zoomStep(factor)`, `resetGame(seed)`, `startNewCity()`, `openBudgetModal()`,
  `openHelpModal()`, `openNewCityModal()`, `closeModal()`, `showInspector(x, y)`,
  `hideInspector()`, `setSpeed(n)`, `togglePause()`, `setSkyPhase(p)`,
  `setMoney(v)`.

`simulateDay()` is the same routine the real-time loop calls (it updates HUD,
ticker, toasts and milestones, so synchronous batches can queue toasts/confetti
which dismiss on real-time timers). `resetGame(seed)` resets the entire world,
state, feed, overlays, inspector, camera fit and tool to Inspect. Tool and stat
helpers call `afterWorldChange()` where applicable. These live objects are a
debug surface, not a sandboxed API.

## 9. Acceptance criteria

A rebuild is complete when all of the following hold in a desktop browser:

1. Page loads with **no console messages/errors**, title `Hamlet — A Tiny
   City Builder`, visible canvas scene, and no network requests beyond the HTML
   document itself. `window.Hamlet` is present and baseline values match §3
   (seed 20260421, 110 citizens, 60/64 jobs, 70% happiness, demand 31/80/43, 23
   buildings, 18 streets, 2 parks, 11 cars, $10,000, 9% tax, 1×).
2. Rendering: all 23 starter buildings, roads, two distinct parks, bay with
   foam, trees, clouds, 11 vehicles and UI panels render at fit zoom; elements
   are depth-sorted, no blank canvas, no overlapping top-bar widgets at
   ≥ 1280 px. A night phase (debug `setSkyPhase(0.8)`) shows navy sky, stars,
   lit windows, lamps and glows while the UI stays readable.
3. Controls: toolbar clicks and keys 1–7 switch tools; left-drag paints
   contiguous road/zone tiles with correct costs; right-drag pans; wheel zooms
   around the cursor; WASD pans; F animates back to fit; Space pauses/resumes;
   H/Esc open/close help; Esc exits modals/inspector/tool. No-op invalid clicks
   never charge money or crash.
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
8. New City: the confirm modal explains replacement; confirming generates a
   new random map and starter town, resets money/date/tax/speed, closes modals
   and fits the camera, with a "A fresh start" toast and no console errors.
9. No external requests or assets, no audio, no persistence. JS extracted from
   the single inline `<script>` passes `node --check`.
10. Debug API surface in §8 is callable and behaves as described.

## 10. Current scope limits

- Desktop-first; narrow phone portrait layout is not polished (fit-zoom clamp
  crop, small Demand/toolbar overlap; see §4.3/§7.4). No physical-phone run has
  been part of verification.
- No save/load, undo, multi-tile brush, audio, adaptive quality, FPS governor or
  reduced-motion canvas gating.
- FPS/performance profiling on low-end or high-DPR hardware has not been
  recorded; the map slab drop shadow intentionally uses one per-frame
  `ctx.filter = 'blur(16px)'` pass and the cloud sprite blur is baked once.
- Only Chrome 159 desktop has been used for verified checks; mobile/touch was
  emulated at 390 × 844 DPR 2 without console errors.
