# AGENTS.md — Hamlet

Working notes for coding agents on **Hamlet**, a cozy single-file isometric
city builder. `README.md` is the player/maintainer guide; `PROMPT.md` is the
maintained, self-contained build/recreation specification; this file records
the invariants, gotchas, source map and verification checklist that are easy to
break.

## Documentation sync

The three Markdown documents have distinct roles and must stay consistent with
`index.html` and with each other:

- `PROMPT.md` — maintained, self-contained specification: product rules, exact
  dynamics/formulas, UI behavior, test-hook contract and acceptance fixtures.
  It must never drift into a historical prompt log.
- `README.md` — player/maintainer overview: run steps, controls, systems,
  architecture, debug hook, verification log with measured numbers, known
  limitations.
- `AGENTS.md` — this file: invariants, mobile/runtime gotchas, source map,
  "when you change X update Y" matrix and the agent verification checklist.

When you change gameplay constants or formulas, `window.Hamlet`, controls,
layout/breakpoints, copy/UI flow, the audio engine, localization, preference
storage, deliverables or visuals, update every affected section in **all three**
documents in the same change. If a measured check changes, re-run it and update
the verification notes in `README.md` and the fixture/acceptance numbers in
`PROMPT.md`; never leave stale numbers. Record the verification date and browser
build.

## Commands

There is no build step, package manager, test runner or generator script in this
repository. Run and verify `index.html` directly.

| Task | Command |
| --- | --- |
| Serve locally | `python3 -m http.server 8123` from the repo root, then open `http://localhost:8123/` |
| Syntax-check inline JS | `awk '/^<script>$/{f=1;next} /^<\/script>$/{f=0} f' index.html > /tmp/hamlet.js && node --check /tmp/hamlet.js` |
| Check for network/external assets | `grep -n -e 'fetch(' -e 'XMLHttpRequest' -e '@import' -e 'url(' index.html` (expect no matches; the favicon is an inline `data:image/svg+xml` URI) |
| Check storage/audio surface | `grep -n -e 'localStorage' -e 'AudioContext' -e 'webkitAudioContext' index.html` (expect `localStorage` only in preference helpers and the guarded `hamlet.save.v1` read/save/delete/load helpers; `AudioContext`/`webkitAudioContext` only in the lazy audio engine) |
| Browser preflight | `~/.config/opencode/skills/chrome-webgpu-verify/scripts/preflight.sh` |
| Browser automation | Global `chrome-devtools` MCP server (Windows Chrome via `wsl-chrome-bridge`; see checklist below) |

- Files in the project root: `index.html`, `README.md`, `PROMPT.md`,
  `AGENTS.md`, `LICENSE`. Do not add build scripts, lockfiles, dependencies or
  extra runtime assets unless the task explicitly expands scope, and then
  update all three docs.
- README captures live in `docs/screenshots/*.webp` (five: hero/day, night,
  budget, inspector, French Options) and are documentation only: the game never
  loads them, so the single-file/offline runtime contract is unchanged.
- Use the global `chrome-devtools` MCP, never a project-local server. If its
  preflight fails, report the missing step instead of claiming real-browser
  verification.

## Project map

Everything ships in `index.html` (~6.5k lines; ~5.1k lines of JS). The inline
`<script>` is one strict-mode IIFE closed at the very end; keep it that way.

| Part | Responsibility |
| --- | --- |
| `<style>` block | Design tokens, top bar (incl. quick-mute/fullscreen icon transitions), toolbar, Demand/Status cards, inspector, zoom controls, ticker, hover pill, toasts, Budget/Help/Options/New City modals, Saved city box and startup resume prompt, animations, responsive breakpoints (`1280 / 1080 / 860 / 760 px`, `max-height 740 / 650`), reduced-motion CSS |
| `<body>` markup | `<canvas id="game">` plus `#ui`: `#topbar` (6 top actions incl. `#btnMute`, `#btnFullscreen`, `#btnOptions`), `#toolbar` (filled by JS), `#demandCard`, `#goalsCard`, `#inspector`, `#zoomControls`, `#ticker`, `#toasts`, `#hoverTip`, `#modalRoot`; static copy carries `data-i18n*` attributes |
| `1. Helpers` | `clamp`/`lerp`, preferences (`PREF_KEY`, `loadPrefs`/`savePrefs`), inline `FR` dictionary + `tr`/`trCount`, locale `nf`/`percent`/`money`, cached `shade`/`rgba`, `mulberry32`, `hash2`, `hash3`, largest-remainder `apportion` |
| `2. Game data` | `TOOLS` + inline SVG icons, `ZONES` caps/localized getters, `TIERS`, localized months, `seasonKeyOf`/`seasonOf`, `SEASON_MONTHS`/`SEASON_LABEL_KEYS`, terrain `C` colors, `SEASON_GROUND`, `WEATHER_PRESETS`/`WEATHER_BY_SEASON`, building/car palettes, confetti colors |
| `3. State & world generation` | Constants (`W/H/HW/HH`, `LABOR_RATIO`, `SKY_CYCLE`, `DAY_SECONDS`, `INITIAL_SEED`), module-level state/camera/input vars (`env` derived cosmetic environment), tile helpers, `weatherKindFor`, `updateEnvironment`, `seasonGround`, `generateWorld`, `computeWaterDistances`, `buildStarterTown`, `resetGame`; **City save** block: `SAVE_KEY`/`SAVE_VERSION`, whitelist serializers (`serializeDeco`, `serializeDev`, `buildSaveData`), `validateSavedGame`, `readSavedGame`, `saveInfoFrom`, `formatSavedAt`, `saveGame`, `loadGame`, `deleteSavedGame`, `showSaveNotice`, `saveUi` |
| `4. Economy & simulation` | `updateLandValues`, `recomputeStats`, `updateOccupancy`, `growCity`, `computeBudget`, `settleMonth`, `advanceCalendar`, `simulateDay`, `checkMilestones`, `getAdvice`, `maybeAutoNews`; structured news/toast keys and audio triggers |
| `5. Camera & drawing utilities` | `w2s`/`s2w`/`screenToTile`, `makeP`, polygons/lines/circles, diamond helpers, `computeSky`, light collectors, `pushWindowLight`/`pushGlow` |
| `6. Ground, roads, zones & nature` | `drawSnowCover`/`drawSnowDrifts`, `drawGround` (seasonal grass/sand/water/foam), `drawRoad` (wet/snow overlays + grid-space paint), `drawZone`, `SEASON_FOLIAGE`, seasonal tree/bush/rock/flower drawing, `drawSmoke`, `drawCylinder` |
| `7. Building geometry helpers` | Face math (`fpt`, `faceQuad`, `faceBand`, `faceLine`), shadow/walls/roof helpers, window grids, doors, awnings, balconies, AC, roof signs, beacons |
| `8a. Houses & apartments` | `drawHouse`, chimney, `drawCottageTile`, `drawApartmentTile` |
| `8b. Shops, offices & towers` | `drawShopTile`, `drawOfficeTile`, `drawTowerTile` |
| `8c. Industry, parks, lamps & traffic` | `drawFactoryTile`, `drawLampAt`, park helpers, `drawParkTile`, `drawBldg` dispatch + cut-off badge |
| `9. Vehicles` | `carPos`, `pickNextRoad`, `spawnRoadTiles`, `targetCarCount`, `syncCars`, `updateCars`, `convexHull`, `drawVehicle` |
| `10. Scene rendering` | Cloud sprite/backdrop, `drawWeatherBackdrop`/`drawWeatherVeil`/`drawWeatherFx`, `applyCamera`, `drawMapSlab`, hover preview/selection, `buildDrawables`, `renderScene` pipeline |
| `11. HUD, ticker, tools & tools application` | DOM cache (`btnMute`, `btnFullscreen`, `btnOptions`), `buildToolbar`/`syncToolButtons`, HUD sync, time UI, fullscreen toggle (`fullscreenElement`, `fullscreenSupported`, `toggleFullscreen`, `refreshFullscreenUI`), structured ticker (`newsFeed` objects), toasts (`activeToasts`), floaters/confetti, hover pill, `canApply`/`warnNoFunds`/`applyTool`/`afterWorldChange` with localized reasons and SFX hooks |
| `12. Inspector & modals` | Localized inspector rendering, modal infrastructure, Budget/Help/Options/New City/resume HTML, `updateBudgetModal`, Options controls, Saved city box (`savedSummaryHtml`, `saveBoxInner`, `updateSaveBox`, `focusSaveAction`, `openResumeModal`), modal action dispatch, `startNewCity` |
| `13. Camera, input & main loop` | `computeLayout` (also positions `#toasts` below topbar, sets `--ui-top`, reserves mobile dock), `computeFit`/`fitView`/`minZoom`/clamp, `resizeCanvas`, pointer handlers (incl. deferred touch/pen Inspect tap and tap cancellation), pinch/pan/stroke, keyboard incl. `M`, event binding incl. gesture unlock/visibility and `fullscreenchange`/`webkitfullscreenchange`, `init` refresh of fullscreen UI |
| `14. Main loop` | `updateCameraKeys`/`updateCameraTarget`/`updateAmbient`, `frame`, `init`, `window.Hamlet` debug API |
| `15. Audio, preferences & localization` | lazy AudioContext/compressor/analyser, music scheduler (`MUSIC_CHORDS`/`MUSIC_PATTERNS`, pads/plucks/bass/bells), SFX synth map + throttles, gain/mute/visibility lifecycle, Options preference helpers, `translateStaticDom`/`applyLanguage` (incl. `refreshFullscreenUI`)/`setLanguage`, debug audio/language/fullscreen hooks |

DOM lookups are centralized in `cacheDom()` (an IDs array). If you add or
rename an element in the markup, update that list and any modal IDs used by
`updateBudgetModal` / handlers.

## Non-negotiable invariants & gotchas

### File, network and runtime

- **Single file, single strict IIFE, no dependencies, no build.** No modules,
  imports, frameworks, external fonts, external images, audio files, analytics or
  network calls. System font stacks and inline SVG only. The favicon is an inline
  `data:image/svg+xml` URI; keep it so `/favicon.ico` is never requested.
- **Bounded local persistence: preferences + one manual city save.** There is no
  autosave. `localStorage` may be used only through `loadPrefs`/`savePrefs` for
  `hamlet.prefs.v1` (`lang, musicOn, sfxOn, musicVol, sfxVol, muted`) and through
  the guarded city-save helpers for `hamlet.save.v1`. Never put game state in
  prefs, never make the save key an array/multi-slot/import surface, and wrap
  every access in `try/catch`. Blocked or full storage must leave the live town
  and any existing save unchanged while showing a localized error. With no valid
  save, startup is the seeded starter town; with one, startup opens the quiet
  `resume` prompt. New and Start fresh never erase the slot.
- **Audio is synthesized, lazy and optional.** Use only Web Audio
  (`AudioContext || webkitAudioContext`); no audio files/URLs. Do not create a
  context at load: `ensureAudio()`/`onUserGesture()` run from the capture-phase
  first `pointerdown`/`keydown`; unsupported/blocked audio must leave the game
  silent without errors. Keep the master/music/SFX gain graph, compressor,
  look-ahead scheduler, SFX throttle and `visibilitychange` suspend/resume
  contracts in §6.11/AGENTS source map. Defaults: music on 55, SFX on 70,
  unmuted; quick mute + `M` toggle `prefs.muted`.
- **Bilingual UI is mandatory.** Every player-visible string resolves through
  `tr(key, params)` / `trCount`; English source keys are the fallback and `FR`
  holds the French catalog. Static markup uses `data-i18n*` attributes; new HUD
  nodes must be covered by `translateStaticDom()` or regenerated in
  `applyLanguage()`. Use `percent`/`money`/`nf`/`monthShort`/`monthFull` instead
  of hardcoded `%`, `$`, month names or `toLocaleString('en-US')`. Keep the
  English output identical to baseline.
- RequestAnimationFrame loop; frame `dt` capped at **0.05 s**; up to **4**
  simulation-day steps per frame. No adaptive quality/FPS governor exists.
- Canvas backing store is `round(innerWidth × dpr) × round(innerHeight × dpr)`
  with `dpr = min(devicePixelRatio, 2)`. All drawing uses CSS pixels under
  `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)` at the start of `renderScene`.

### Geometry and camera

- Grid `22 × 22`, `HW = 32`, `HH = 16`; tile centre world
  `(x − y) × 32, (x + y + 1) × 16`; local point `P(dx,dy,z)` adds
  `((dx − dy) × 32, (dx + dy) × 16 − z)`.
- **`screenToTile` must use `Math.round`, not `Math.floor`.** The inverse
  coordinates `u = x/32`, `v = y/16 − 1`, `fx = (u+v)/2`, `fy = (v−u)/2` place
  tile centres on integers while each diamond spans `[x−0.5, x+0.5] × [y−0.5, y+0.5]`.
  `floor` shifts the hotspot by half a tile and breaks clicking/hovering near
  tile centres. There is history here: tests caught this via off-by-one tile
  paints.
- Fit bounds are **worldW 1464, worldH 899, centre (0, 310)**;
  `fitZoom = clamp(min(availW / 1464, availH / 899), 0.05, 1.25)`.
  Zoom limits: `min = max(min(0.30, fitZoom), fitZoom × 0.55)`, `max = 2.7`
  (desktop fits ≥ 0.30 keep `max(0.30, 0.55 × fit)`; phones whose fit is below
  0.30 use the fit itself as the minimum). Camera clamps
  `x ∈ [−884, 884]`, `y ∈ [−200, 834]`. Manual pan/zoom cancels `cam.target`
  and sets `cam.userMoved = true`; recenter clears it and animates via
  `fitView(true)`. Layout anchors come from live `topbar`/`ticker`/`toolbar`/
  `demandCard` rects: safe-area top = `topbar.bottom + 10`, desktop bottom =
  `ticker.top − 10` with margins 82/18; at **≤ 760 px** width margins are 12/12,
  `bottom = max(top + 50, min(toolbar.top, demandCard.top, ticker.top) − 10)`
  so the fit view clears the whole bottom dock, and `availH` floors at 50. The
  desktop path must stay identical (fit 0.8236 at 1442 × 902 DPR 1.25); re-measure
  desktop and mobile when touching `computeLayout`/`computeFit`/`minZoom`.
  `computeLayout()` also writes `--ui-top` on `<html>` for the mobile inspector
  `max-height` cap.
- Pointer routing: mouse right/middle button pans; left button builds/inspects;
  touch one-finger builds/inspects, two pointers pinch/pan. **Never open the
  inspector on touch/pen `pointerdown` in Inspect mode:** hold a pending
  `tapCandidate {id, x, y}` instead, clear it when a second pointer arrives,
  movement exceeds `TAP_SLOP` (10 CSS px), `pointercancel` fires or window blur
  clears pointers, and call `showInspector`/`hideInspector` only on matching
  `pointerup`. This prevents the mobile inspector sheet from appearing under the
  first finger and stealing the second finger from the canvas during pinch
  (issue #1); mouse Inspect still opens on pointerdown and touch build tools
  still paint immediately. Off-map drag resets `stroke.last = null` so re-entry
  doesn't connect a long line; Bresenham fill covers skipped tiles.
  `setPointerCapture` is wrapped in try/catch for synthetic events.
- Wheel zoom and pinch must keep the world point under the cursor/midpoint
  fixed. Wheel events with `deltaMode === 1` multiply `deltaY` by 18 before
  clamping.

### World, state and simulation

- `INITIAL_SEED = 20260421`. `resetGame(seed)` rebuilds the world, starter town,
  clears cars/floaters/confetti/feed/selection/stroke/pointers, resets sky phase
  to 0.36, runs land+stats+occupancy twice, sets `tierIndex` silently, spawns
  cars, seeds feed, closes modal/inspector, resets tool to Inspect, fits camera
  and syncs HUD. Keep this ordering when editing init/reset.
- **City save contract (`SAVE_KEY = 'hamlet.save.v1'`, `SAVE_VERSION = 1`).**
  Save only whitelisted fields: version, savedAt, seed, dayTimer, summary.pop,
  state (money, taxRate, speed, paused, calendar, dayCount, tipIndex, tierIndex,
  history, eight flags, seed, built, bulldozed, upgraded) and 484 tiles
  `{ground, tone, seed, deco, dev}`. Strip derived `lv/poll/wdist/shore`, `stats`,
  building `x/y/noRoad`, and all UI/runtime state (camera, cars, feed, toasts,
  selection, sky, modal). Prefs, audio and audio settings are never in the save.
  Validate the entire parsed payload into detached objects before touching the
  live game; corrupt/wrong-version/truncated/structurally invalid data must leave
  the current town and save untouched. On load rebuild tiles, restore paused/
  speed/state, recompute water distances → land values → stats → land values →
  stats, call `checkMilestones(true)` (no grants/toasts/confetti), respawn cars
  with `syncCars(true)`, reset tool/camera/inspector, seed one welcome-back news
  item and show the loaded toast. **Do not call `updateOccupancy()` on load**:
  stored `dev.fill` is the saved occupancy and must be preserved. Never grant
  occupancy from apportionment just because time passed. A save loaded and
  simulated N days must match an uninterrupted N-day run exactly.
- Starter town must keep baseline: 18 streets, 2 parks, 23 buildings (13 R1,
  2 R2, 4 C1, 3 I1, 1 I2) → after initial settle **110 pop, 60/64 jobs, 70%
  happy, demand 31/80/43, 11 cars, land-value avg 48**. Broken starter coords
  or capacities shift every fixture and screenshot.
- **Zone keys vs demand keys:** zones are `'R'|'C'|'I'`; `stats.demand` keys are
  lowercase `r/c/i`. Every lookup from a zone/building must use
  `demand[d.zone.toLowerCase()]` (growCity, inspector note, tile summary). A
  mismatched key yielded `undefined` and silently stopped all growth in an
  earlier build — check this first if buildings never develop.
- Per-day order in `simulateDay` matters: recompute stats → update occupancy →
  update land values → recompute stats → grow/upgrade → recompute on change →
  `dayCount++` → advance calendar → recompute → settle month if closed → sync
  cars → check milestones → maybe auto-news → refresh inspector/HUD.
- **Growth and upgrades are hash-deterministic**, keyed on `dayCount`/`dayCount+1`,
  tile coordinates and zone/seed. Do not swap in `Math.random` or change hash
  inputs without re-measuring the fixtures in `PROMPT.md` §3/§9 and README's
  verification notes. `Math.random` is only for vehicles, park seed/variant
  choice, New City seed and similar non-economic choices.
  - New development: `p = (0.018 + 0.115 × (dem − 24)/76) × (0.82 + lv/280)` for
    adjacent-road zones with demand > 24; hash
    `hash3(dayCount + 1, x×131 + y×17, zone.charCodeAt(0)×7)`.
  - Upgrades: L1→L2 needs demand > 46, lv ≥ 36, fill ≥ 0.70; L2→L3 needs demand
    > 56, lv ≥ 58, fill ≥ 0.78, pop ≥ 100; hash
    `hash3(dayCount×3 + 11, x×197 + y×29, seed & 0xffff)`. Seeds re-roll via
    LCG `(seed×1664525 + 1013904223) >>> 0`.
- Fixtures pinned by tests (reset immediately followed by `simulateDays`, no
  real-time ticks in between):
  - Expansion scenario (11 roads + 14 R + 8 C + 4 I zones; $480): after 30 days
    buildings 42, pop 210, jobs 115/170, caps [244, 98, 72], happy 67%, demand
    46/100/63, tier 2, money $10,837, ledgers [817]; after 90 days buildings 49,
    pop 304, jobs 167/204, caps [304, 132, 72], happy 65%, demand 40/100/94,
    tier 2, money $13,288, ledgers [1251, 1200, 817].
  - Untouched starter after 30 simulated days: 5 upgrades, caps [130, 48, 40],
    pop 116, jobs 63/88, happy 70%, demand 46/71/49, money $10,422.24, one ledger
    (revenue $558, expenses $135, net +$422).
  If you change formulas/constants, either update these exact fixtures (and all
  three docs) or restore behavioral parity.
- Occupancy uses largest-remainder `apportion`: residents move 24%/day toward
  `min(resCap, floor(jobCap/0.55) + 4)` (leave 8%/day if above); jobs fill
  32%/day toward `min(jobCap, floor(pop×0.55))` (cut 10%/day if above). Active
  buildings only; `noRoad` buildings keep stored `fill` but are excluded from
  capacity, pop, jobs and tax. `s.buildings` (expense base) counts **all**
  buildings including cut-off ones; `activeBuildings` does not.
- Land values/pollution: base 41, sand −3, water `+2.4×(4−wdist)`, parks
  `min(26, Σ26×(1−d/5))` for Chebyshev d ≤ 4, wild oaks/pines within Chebyshev 2
  `+min(4, 0.8×n)`, industry pollution as spec, adjacent road +2, clamp 6–100.
  Call `updateLandValues()` after every tile-dev mutation (via
  `afterWorldChange()`) and in `simulateDay` before/after growth. `t.poll` feeds
  happiness and inspector.
- Budget factors **32 / 44 / 36** (R pop, C staff, I staff) and tax-rate math
  appear in `computeBudget()` **and** the inspector building "City tax" estimate
  in `renderInspector()` — change together. Upkeep **$1.80** road and **$10**
  park likewise appear in budget and inspector rows. Services expense is
  `24 + pop×0.35 + allBuildings×0.8`.
- Months are always 30 days; `advanceCalendar` closes the previous month when
  day increments past 30. `settleMonth` uses the current stats/budget; keep
  `history` newest-first capped at 6 (the modal reverses it for display).
- Milestones: `tierIndex` is monotonic and silent at reset (starter = Settlement,
  index 1, no grant). Each played tier-up loops, adds `250 × tierIndex`, fires
  150 confetti, shows a gold toast and pushes news. `checkMilestones(true)` only
  updates `tierIndex`. Tier thresholds: 0/50/160/350/750/1400.
- Advisor double duty: `getAdvice()` is called from `syncHUD` and uses
  `S.tipIndex`/`dayCount` for rotating tips. Auto-news every 9th day increments
  `tipIndex`. Keep demand/happiness priority logic and docs in sync.

### Tools, money and world changes

- `canApply(tool, x, y)` is the single validity source for hover previews, hover
  pills, click handlers and debug calls. `applyTool` re-checks, checks funds and
  only then mutates. Rules: land only; road/park can replace an undeveloped
  zone; zones can repaint a different undeveloped zone; buildings/roads/parks
  cannot be overwritten; bulldoze removes development $4 or wild deco $2.
- `warnNoFunds` sets `stroke.blocked = true` and throttles a toast to 1.6 s.
  Keep this so dragging doesn't spam toasts or mutate after money runs out.
- `afterWorldChange()` runs `updateLandValues → recomputeStats → syncCars →
  refreshInspector → syncHUD`. Use it for every tile mutation outside
  `simulateDay` (which recomputes in its own order). Skipping it leaves stale
  stats, cars, inspector and HUD.
- Tool button switching: `setTool(id, silent)` updates `.active`,
  `aria-pressed`, ends an active stroke, hides inspector if not Inspect, updates
  cursor and hover preview. Toolbar buttons are built in `buildToolbar()` from
  `TOOLS`; do not hard-code a second copy of the tool list in markup.

### Rendering

- `renderScene` order is fixed: DPR transform + clear → deep-sky/dusk backdrop
  fill → `drawWeatherBackdrop` → `drawBackdrop` (stars + cloud sprite) →
  save + camera → slab shadow and sides → ground/water/road/zone pass
  back-to-front → `drawSnowDrifts` → sorted drawables (buildings, parks, decos,
  lamps, cars; sort by `d` then `sx`) → restore → dusk/night full-screen
  overlays → `drawWeatherVeil` → save + camera + lighting pass (lit-window
  polygon fills with globalAlpha then additive `screen` glow gradients) →
  restore → `drawWeatherFx` (rain/snow/fog particles) → save + camera for
  selected tile & hover preview → restore → floating labels → confetti.
- `frameLights` is cleared at the top of each frame, **after** `computeSky()`
  and before world drawing. `pushWindowLight`/`pushGlow` are no-ops outside
  night, so moving these calls or `computeSky` changes what lights up. Lit
  windows use `hash3(seed, windowId, 77) < litProbability`; keep hashes
  deterministic and stable so seeds keep their look.
- Drawable depth: tile content = `x + y + 1`; decorations = base + local
  `ox + oy`; cars = continuous `px + py` (from `carPos`). Park draw depth is
  base + 0.03, road lamps base + 0.05 (only road tiles where
  `(x*3 + y*5) % 4 === 0`). Do not draw cars or buildings in ground pass.
- Ground pass loops diagonals `s = 0..W+H−2`; structures use the `drawables`
  sort. Ground tile fill is expanded slightly + stroked to hide diamond seams.
- `drawRoad` paints in tile-local grid coordinates
  (`P(u,v) = [cx + (u−v)·HW, cy + (u+v)·HH]`, `u,v ∈ [−0.5,0.5]`) so
  sidewalks, white edge lines, dashed centre lines and zebra crossings are
  axis-aligned in grid space and continuous across tile boundaries. Sidewalk
  strips use width `SW = 0.16` on open edges (`RH = 0.5 − SW`), white edge lines
  sit at `LINE = RH − 0.03`, centre dashes are 0.10 grid units with 0.10 gaps
  (`s = −0.45 + 0.2k`), trimmed to `±0.27` before a crosswalk. Crosswalks are
  five white bars on `connCount ≤ 2` tiles whose connected neighbour has ≥3
  road connections; 3- or 4-way junctions omit centre dashes, and isolated
  tiles draw a small white centre diamond. Keep the car lane offset `0.135`
  inside `RH` and the whole routine inside one `ctx.save()/restore()`.
- **Cosmetic seasons/weather (`env`)** are derived runtime state, never saved
  and never economic. `seasonKeyOf(month)` maps 2–4 spring, 5–7 summer, 8–10
  autumn, else winter; weather is chosen in 5-day blocks by
  `hash3(seed>>>0, block·131+7, month·17+3)` with `WEATHER_BY_SEASON` weights
  and `WEATHER_PRESETS` targets (`cloud/rain/snow/fog/wet/snowCover`), plus
  winter non-rain minimum `snowCover .16`. `updateEnvironment(dt, snap)` runs
  every frame in `updateAmbient`, after `advanceCalendar` in `simulateDay`
  (targets only), and snaps on `resetGame`/`loadGame`; `setWeather(kind)` is a
  debug override (`'auto'` clears it) and resets on reset/load. Keep seasonal
  palettes frozen tables (`SEASON_GROUND`, `SEASON_FOLIAGE`) and weather code
  off `Math.random`, growth hashes and save validation (`SAVE_VERSION` stays
  1). `drawWeatherVeil` must stay before the lighting pass and `drawWeatherFx`
  after it; particles are stateless hashed loops with capped counts, no arrays.
- `computeSky` formulas: 175 s loop, phase 0.36 start, `night = 1 −
  smoothstep(−0.30, 0.14, sun)`, `dusk = clamp(1 − |sun|/0.34, 0, 1)`. World
  night overlay and sky gradients are applied **after** world drawing; window
  re-lighting happens after that. Don't apply overlays before windows or lights
  will dim to nothing. Never overwrite `sky.night` for weather; mask stars and
  modulate clouds/overlays separately.
- Backdrop cloud sprite (`getCloudSprite`) is a baked 420×170 offscreen canvas
  with `filter = 'blur(14px)'`; drawing without re-blurring each frame is
  intentional. `drawMapSlab` does use one per-frame `ctx.filter = 'blur(16px)'`
  shadow pass — note this if profiling performance.
- Procedural architecture relies on `makeP` closures passed to draw helpers;
  tile-local coordinates are in tile units (`±0.5` edge). Keep shadow, walls,
  top/roof, windows, roof clutter drawing order as existing functions do.
- `drawVehicle` projects a rotated local box via `Q(a,b,z)` and `convexHull`
  because vehicles travel in both grid axes. Windscreen overlay uses
  `faceQuadLocal`; depth order must be preserved or vehicles will z-fight with
  buildings.
- Cloud/stars use `hash2`, not state; avoid adding mutable per-frame allocations
  in hot loops unless measured.

### UI/state coupling

- **Modals freeze simulation and cars; ambient time, sky and music do not
  stop.** `frame()` checks `!modalMode` before day ticks and calls
  `updateCars(dt)` only when no modal is open; `updateCars` returns early when
  `state.paused`. Sky, water, sway, floaters, confetti and audio keep running.
  `modalMode` is `null | 'resume' | 'budget' | 'help' | 'options' | 'newcity'`.
  Keep this contract; tests rely on modals opening without immediately changing
  stats. The `resume` prompt is opened quietly after `init()` resets/binds when a
  valid save exists; it has no ×, ignores backdrop clicks and `Esc`, and only
  closes via Start fresh (closeModal on the already-built starter town) or
  loading the save. It must never create an audio context at load.
- `openModal(html, mode, quiet)` replaces `#modalRoot` content, adds `.open`,
  sets `aria-hidden=false`, ends strokes, hides hover pill, focuses
  `[data-autofocus]` → `.modal-close` → first button, and plays the `open` SFX
  unless `quiet`. The resume prompt marks **Continue saved city** with
  `data-autofocus`. `closeModal()` sets
  `modalMode = null` **before** calling `syncHUD(true)` — preserve this to avoid
  `syncHUD → updateBudgetModal` touching a closed DOM. It plays `close` only when
  a modal was actually open; reset/New flows call it while closed or after
  language re-renders, so quiet rebuilds must pass `quiet=true` to the
  `open*Modal` functions.
- `syncHUD` updates localized stat/date/demand/season/tier text via `tr`,
  `nfInt`/`percent`/`money`, caches `_txt`, demand bar heights, time button
  states, advice HTML, hover pill and calls `updateBudgetModal()` whenever
  `modalMode === 'budget'`. Tax slider handler: set `state.taxRate` →
  `recomputeStats()` → `refreshInspector()` → `syncHUD(true)` →
  `updateBudgetModal()`. Keep budget `bm*` element IDs and `updateBudgetModal`
  selectors in sync with the modal HTML.
- `resetHudCache()` clears cached `_txt`/`_html` on elements so reset/language
  switches repaint text even when values repeat. Static DOM copy is updated by
  `translateStaticDom()` through `data-i18n`, `data-i18n-html`,
  `data-i18n-title`, `data-i18n-aria`; add those attributes to new static
  elements or include them in `applyLanguage()`. Add new HUD text IDs to
  `cacheDom`, `syncHUD` and the cache-reset list.
- **Saved city UI:** Options includes `#saveBox` built by `saveBoxInner()` from
  `saveUi = {confirm, notice}` and `readSavedGame()`. `saveUi` resets only on a
  non-quiet `openOptionsModal`; language-switch quiet rebuilds and debug updates
  preserve an open load/delete confirmation or notice and retranslate it.
  Actions are delegated `[data-action]` values (`save-game`, `save-load-ask`,
  `save-load-confirm`, `save-delete-ask`, `save-delete-confirm`, `save-cancel`,
  `resume-continue`, `resume-fresh`, `new-confirm`) inside the existing
  `#modalRoot` click handler. After in-place save box updates, restore focus
  (`focusSaveAction`) because the clicked button node was replaced. Save/delete
  errors show inline notices in Options and toasts outside it; load replaces the
  town only after validation and closes the modal, with inline confirmation from
  Options. `loadGame` clears old toasts, feed and transient arrays, seeds one
  welcome-back news item and does not reuse `resetGame` because reset would
  rebuild the world and wipe saved fills.
- **Language switch (`setLanguage`/`applyLanguage`) must never reset game
  state.** It updates `<html lang>`, title/meta, static DOM, rebuilds toolbar +
  active tool state, clears HUD caches, calls `computeLayout()` (topbar wrap can
  change toast offset), reopens any active modal with `quiet=true` (including
  `resume`), then runs
  `syncHUD(true)`, `updateTickerText(true)`, `refreshInspector()`,
  `refreshToastLanguage()`, `refreshAudioUI()` and updates the hover pill.
  Ticker entries are `{key, params}` and active toasts hold `titleKey/textKey +
  params`; never store only rendered strings or they stay in the old language.
- **Audio UI/state:** `refreshAudioUI()` syncs `#btnMute` `.muted`, title,
  `aria-label` and `aria-pressed` with `prefs.muted`. `toggleMute()` saves
  prefs, calls `updateAudioSettings()` and reopens Options if open. Options
  toggles/sliders write `prefs`, call `savePrefs()` + `updateAudioSettings()`;
  language buttons call `setLanguage(next)`. Keep `updateAudioSettings()` as the
  single source for gains/scheduler across ensure/resume/visibility/settings.
- **Fullscreen button:** `#btnFullscreen` calls the browser Fullscreen API on
  `document.documentElement` (standard `requestFullscreen`/`exitFullscreen` with
  `webkit*` fallbacks), returns boolean from `toggleFullscreen()`, and catches
  rejected promises so a denied request leaves the town and UI state unchanged
  with no console error. `refreshFullscreenUI()` toggles `hidden` when
  `fullscreenSupported()` is false (no `hidden`/`display:none` spacing),
  toggles `.is-fullscreen`, `aria-pressed`, swaps `.fs-enter`/`.fs-exit` SVGs,
  and sets localized `title`/`aria-label` (`Enter fullscreen` / `Exit fullscreen`
  ↔ `Passer en plein écran` / `Quitter le plein écran`). It runs in `init()`,
  `applyLanguage()`, on `fullscreenchange`/`webkitfullscreenchange`, and after
  failed/request catches. Do not add `data-i18n-title`/`data-i18n-aria` to the
  button (the label is state-dependent, like mute), and never persist
  fullscreen state in prefs or saves; the browser owns it.
- Inspector shows/hides via `.hidden` class (`visibility:hidden` + fade/slide).
  Zoom controls rely on DOM order and the CSS sibling rule
  `#inspector:not(.hidden) ~ #zoomControls`; keep `#inspector` before
  `#zoomControls` in the markup and hidden class semantics intact.
- Pointer/keyboard events: `Escape` priority = dismiss modal (ignored for
  `resume`) → inspector → reset tool to Inspect. Backdrop clicks close modals
  except `resume`; `[data-close]` buttons still close. Shortcuts are disabled
  while modal open or when focus is an input/textarea/select. `H`/`?` opens Help; `M` calls `toggleMute()` (ignored
  while a modal is open); `Space` toggles pause even after clicking buttons
  (Enter still activates focused buttons for keyboard users). Capture-phase
  `pointerdown`/`keydown` listeners call `onUserGesture()` to unlock audio.
- Ticker new items show immediately (`pushNews(key, params, show)` stores
  objects) and fade via `.swap` + 175 ms timeout; auto-rotate every 8.5 s in
  `frame()`. Toasts are DOM nodes with `titleKey/textKey` params, removed after
  5.2 s + 0.3 s exit; max 3. `activeToasts` is updated so a language switch can
  retranslate visible toasts. Floaters/confetti are canvas arrays updated in
  `updateAmbient(dt)`; `addFloater(..., isKey=true)` resolves localized keys
  (e.g. upgrade label) at draw time.
- `syncCars` is called after world changes, on reset (with `initial = true`) and
  every simulated day; it is not called every frame. Cars on removed roads are
  filtered/culled; `updateCars` walks segments with a 6-iteration guard.
- Modal copy references exact localized labels (`Back to the city` / `Retour à
  la ville`, `Got it, Mayor` / `Compris, Maire`, `Keep my city`, `Found a new
  city`, etc.) and cost/tax strings through `money`/`percent`. Help, Budget and
  Options text are documentation-of-record for players; update both languages
  and docs when mechanics change.
- Gameplay messages must be full templates keyed by `tr`/`trCount` rather than
  concatenated translated fragments, so French word order/plurals stay natural.
  After adding a key, add its French entry in `FR`; never allow raw `{token}`
  placeholders or English copy to leak into `fr`.

### Mobile and responsive gotchas

- Breakpoints: 1280 (compact top bar/icon-only Budget/Help/Options/New buttons; mute and fullscreen are always icon-only; stat labels hidden, goal card narrower, fewer hints, toolbar top 92), 860 (hide goals/advisor, hide season, ticker hints hidden), 760 (mobile: wrapping top bar, bottom horizontal toolbar, compact demand card, recenter-only zoom panel, bottom-sheet inspector, two-line ticker, single-column modals, tool tooltips disabled, dock-aware fit), 420 (demand card stacks above the toolbar at bottom 125 px; recenter panel and inspector bottom 202 px), height 740 & ≥761 (advisor hidden, smaller controls), height 650 & ≥761 (demand card left 78, hide hints; **must stay scoped to ≥761** or the demand card stretches full-width on 320×640 / landscape phones), `prefers-reduced-motion` (CSS only).
- The top bar has **six** action buttons (Budget, mute, fullscreen, Help, Options, New). At 390 px width it wraps to three rows (brand + time, action row, stats row) and measures **138 px** tall; the French action row measured **229.6 px** wide with no child overlap. Around 500 px it fits in two rows. `computeLayout()` sets `#toasts.style.top = max(92, topbar.bottom + 12)px` so toasts clear whichever height results (158 px at 390 px) — do not revert to a hardcoded mobile toast top. With the Saved city box, Options measures **346 × 808** at 390 × 844 after its animation settles (inner scroll ~72 px; all controls including Back to the city reachable); the startup resume prompt measures **346 × 417** and fits without scrolling. Document width stays 390.
- Phone-layout invariants (measured 2026-12-26 in 390 × 844 DPR 2 `mobile, touch` French):
  - `computeFit()` yields **fitZoom 0.250**, map spans **x = 12–378** (previously
    cropped ~30 px per side at the old 0.32 floor) and y ≈ 285–509; safe area
    `left/right 12`, `top 156`, `bottom 637.9`, `availW 366`, `availH 481.9`.
  - Bottom toolbar is 296.6 × 48.6 at y 725.4–774; demand card is 91.6 × 71.1 at
    x 290.8–382.4, y 647.9–719 (bottom 125 px at ≤420) → **6.4 px gap, no
    overlap**. Do not put demand back on the toolbar row below 420 px.
  - The recenter panel (47.6 × 47.6, bottom 202 px at ≤420 / 147 px above it)
    sits 5.9 px above the demand card; `#zoomIn`/`#zoomOut` are `display:none`
    at ≤760 (pinch still zooms). The inspector bottom sheet (bottom 202 px at
    ≤420, 166 px above) uses
    `max-height: min(42vh, calc(100vh - var(--ui-top) - bottom))` and the
    existing `#inspector:not(.hidden) ~ #zoomControls` rule fades/hides
    recenter; verify short landscape too (inspector clears top bar and scrolls).
  - Other measured fits: 360 × 740 → 0.2295; 320 × 640 → 0.2022; 420 × 844 →
    0.2705 (stacked); 421/422 × 844 → 0.2719 (side-by-side, 17.4 px gap);
    740 × 360 → 0.1112; 568 × 320 → 0.0588; 760 × 700 → 0.4815 with mobile
    margins (the JS breakpoint is now `w <= 760`, matching CSS); desktop 1442 ×
    902 stays 0.8236 and desktop 1440 × 640 keeps demand left 78.
- Remaining caveats: the top bar stays 138 px / three rows at 390 px; very short
  landscape windows fit the whole map only as a tiny plan until pinched; no
  physical phone / notch safe-area testing yet.
- Touch has no one-finger camera pan; two-finger pinch/pan is the only way to
  move the camera. Touch/pen Inspect is tap-on-release with a 10 px slop so
  pinching never opens the inspector (see pointer routing above); tooltips and
  toolbar labels are hidden under 760 px, so tool cost information is only in
  Help/Budget copy on phones.
- Layout fit reads live DOM rects of topbar/ticker/toolbar/demand, so wrapping
  topbar height or the mobile dock automatically updates the safe area; don't
  hardcode desktop pixel positions in `computeLayout`.
- `prefers-reduced-motion` currently only neutralizes CSS transitions; canvas
  ambience (water, clouds, stars, smoke, sway) still runs. Any improvement
  should be documented in README's limitation list and verified visually.

### Debug API & persistence

- `window.Hamlet` is assembled at the end of the script after `init` is
  defined. Getters return live objects (`state`, `tiles`, `cars`, `camera`,
  `layout`); `modalMode` returns `null | 'resume' | 'budget' | 'help' |
  'options' | 'newcity'`. `TOOLS`/`ZONES`/`TIERS` expose localized getters
  (`name`, `tip`, `levelNames`, `blurb`) reading `currentLang`.
- Debug methods now include `openOptionsModal`, `openResumeModal`,
  `setLanguage(lang)`, `getLanguage()`, `getPreferences()`,
  `setAudioPrefs(partial)`, `getAudioState()`, `playSfx(name)`,
  `getEnvironment()`, `setWeather(kind)`, `toggleFullscreen()`,
  `isFullscreen()` and `isFullscreenSupported()`. `getEnvironment()` returns rounded
  derived `{season, weather, override, cloud, rain, snow, fog, wet, snowCover}`;
  `setWeather('clear'|'cloudy'|'rain'|'snow'|'fog'|'auto')` sets the debug
  override, snaps smoothed values and returns boolean (reset on
  `resetGame`/`loadGame`).
  `toggleFullscreen` requests entry/exit on `document.documentElement` and
  returns boolean (false when unsupported or the call throws; async rejection
  only refreshes the button); `isFullscreen`/`isFullscreenSupported` query the
  browser API and never touch prefs, state or saves.
  `setLanguage` saves prefs and calls `applyLanguage()` without touching town
  state; `setAudioPrefs` updates only audio keys (not `lang`), clamps volumes and
  applies/saves; `getAudioState` returns analyser RMS/peak for automated
  non-silence checks; `playSfx` obeys unlock/enabled/muted/throttle and returns
  boolean. `resetGame` keeps prefs and never deletes the save.
- Save debug hooks `saveGame()`, `loadGame()`, `deleteSavedGame()`,
  `getSaveInfo()` bypass confirmation UI (same validation and storage guards as
  buttons) and return boolean / info-or-null. `loadGame()` closes any modal and
  replaces the current town on success, leaves state untouched on failure;
  `getSaveInfo()` returns `{savedAt, day, month, year, pop, money}` or null.
  `openResumeModal()` returns boolean. These are documented in all three docs and
  must not grow into a multi-slot/import surface.
- `simulateDay()` has all side effects of a real tick (feed, toasts, confetti,
  milestone grants, daily car sync, inspector/HUD refresh, audio cues).
  `simulateDays(n)` calls `simulateDay()` n times and then `syncHUD(true)`.
  Synchronous batches can stack toasts whose dismissal timers are real-time, and
  confetti launches can build up; that is expected in debug fixtures. News/toasts
  use keys/params, so they follow the current language at render time.
- `applyTool` via the API still charges money, calls `afterWorldChange` and
  triggers a throttled build SFX (audible only if audio is already unlocked).
  Fixture tests expect `resetGame(20260421)`, then manual `applyTool` calls, then
  `simulateDays` with no real-time ticks in between (pause or call promptly).
- `resetGame(seed)` uses `seed >>> 0 || INITIAL_SEED`; `startNewCity()` picks
  `(Math.random() * 0x7fffffff) | 0`, resets and shows the "A fresh start" toast
  (localized). Neither writes or deletes `hamlet.save.v1`; neither is autosave.
  `setMoney(v)` only updates money + HUD. `setSpeed` unpauses. `togglePause`
  respects modals. `localStorage` has exactly two app keys: `hamlet.prefs.v1`
  (language/audio, saved on change) and optional `hamlet.save.v1` (explicit
  save/delete only). `init()` opens `resume` only when a valid save validates.
- The API is intentionally not a security boundary. Do not expose new mutators
  casually; if you add one, document it in all three docs and the README table.

## When you change X, update Y

| Change | Required companions |
| --- | --- |
| Tool cost/validity/hotkeys/tool order | `TOOLS`, `canApply`/`applyTool`, `buildToolbar`, Help copy + controls, Budget footnote, README tool table, PROMPT §5, this file |
| Zone caps/names/colors | `ZONES`, starter capacities baseline, growth/demand fixtures, inspector text, PROMPT §3/§6/§7, README tables, AGENTS fixtures |
| Land-value/pollution/happiness/demand formulas | `updateLandValues`/`recomputeStats`/`growCity`, `getAdvice`, inspector, fixtures in PROMPT §3/§9 + README verification log, palette/labels in docs |
| Budget revenue/expense factors or tax behavior | `computeBudget`, `settleMonth`, inspector tax estimate + upkeep rows, Budget modal copy, README "Monthly ledger", PROMPT §3/§6.7, verification numbers |
| Growth/upgrade probabilities or hash inputs | `growCity`, both fixtures (expansion + untouched starter), PROMPT §6.6/§9, README verification notes, AGENTS fixtures |
| Tier thresholds/grants/names/icons | `TIERS`, `checkMilestones`, status card, localized tier names in `FR`, PROMPT table, README table, fixtures (tier index/money) |
| Starter town layout/counts/seeds | `buildStarterTown`, baseline stats in PROMPT §3, README at-a-glance/verification, AGENTS invariants; re-verify screenshots |
| Road visual style (asphalt palette, sidewalks, white edge/centre markings, zebra crossings) | `C.roadTone`/`C.curb`, `drawRoad`, PROMPT §7.1, README visual checks + captures, this file; keep lane offset inside `RH` and refresh road screenshots |
| Seasons/weather palette, schedule, overlays, debug env hooks | `SEASON_GROUND`/`SEASON_FOLIAGE`, `WEATHER_PRESETS`/`WEATHER_BY_SEASON`, `env`/`updateEnvironment`/`weatherKindFor`, `drawWeatherBackdrop`/`Veil`/`Fx`, `getEnvironment`/`setWeather`, PROMPT §6.1/§7.1/§8/§9, README day/night & debug & verification, this file; keep cosmetic, deterministic, SAVE_VERSION 1, snap on reset/load |
| Car target/types/speeds | `targetCarCount`/`syncCars`/`updateCars`/`drawVehicle`, README traffic section, PROMPT §6.10, verification baseline cars count |
| Sky cycle/lighting/overlay order | `computeSky`/`renderScene`/`drawBackdrop`/light collectors, PROMPT §6.1/§7.1, README day/night section, visual screenshots; music night variation reads `sky.night` |
| Audio engine / music / SFX triggers / gains / defaults | Section 15 audio (`MUSIC_*`, `audioPad/Pluck/Bass/Bell`, `SFX`, `playSfx`, `updateAudioSettings`, gesture/visibility hooks), SFX calls in `applyTool`/`warnNoFunds`/`growCity`/`settleMonth`/`checkMilestones`/`openModal`/`closeModal`/`startNewCity`/global button click, Options audio controls/copy, README "Sound, music and language", PROMPT §6.11/§7.2–7.4/§8/§9, AGENTS invariants + audio verification step |
| Copy, translations, locale formatting | `FR` dictionary + every `tr`/`trCount` caller, `data-i18n*` static attrs, `TOOLS`/`ZONES`/`TIERS` getters, `MONTH_KEYS`/`MONTH_FULL_KEYS`, `nf`/`percent`/`money`/`signedMoney`, `translateStaticDom`/`applyLanguage`, modals/ticker/toasts/inspector/aria, README, PROMPT §3/§6.12/§7/§9, this file; verify EN baseline + FR with zero `{placeholders}`/English leaks |
| Preference schema / defaults / storage | `PREF_KEY`, `PREF_DEFAULTS`, `detectLanguage`, `loadPrefs`, `savePrefs`, `setAudioPrefs`, `setLanguage`, `toggleMute`, Options controls, README persistence/API/verification, PROMPT §2/§6.12/§8/§9, this file; reload test with no save → starter town, prefs preserved; never add game fields to prefs |
| City save / startup resume / save storage | `SAVE_KEY`/`SAVE_VERSION`, `SAVE_*` whitelists, `buildSaveData`, `validateSavedGame`, `readSavedGame`, `saveGame`, `loadGame`, `deleteSavedGame`, `formatSavedAt`, `saveUi`, `saveBoxInner`/`updateSaveBox`/`focusSaveAction`, `openResumeModal`, save/resume CSS + FR copy, `init`/`applyLanguage`/Escape/backdrop/action dispatch, debug hooks, README "Saving a city"/persistence/API/verification, PROMPT §2/§6.13/§7.2–7.4/§8/§9, this file. Re-run save→reload→load fidelity, corrupt/blocked-storage cases, New/Start-fresh preservation, exact 30-day continuation, mobile Options scroll (346 × 808) and resume fit (346 × 417), and refresh `french.webp` when the Options modal changes |
| Top-bar buttons / Options modal / mute UI / modal plumbing | HTML `#btnMute`/`#btnOptions`, CSS `.icon-only`/`.muted`/options/save styles, `cacheDom`, `bindEvents`, `modalMode='options'`, `openOptionsModal`, `toggleMute`, Help controls grid (`M`) + save note, README controls/interface/screenshots, PROMPT §6.11/§6.12/§7.2–7.4, this file |
| Fullscreen button / browser Fullscreen API | HTML `#btnFullscreen` + `.fs-enter`/`.fs-exit` icons, CSS `.is-fullscreen`/`[hidden]`/icon swap, `fullscreenElement`/`fullscreenSupported`/`toggleFullscreen`/`refreshFullscreenUI`, `cacheDom`, `bindEvents` (`fullscreenchange`/`webkitfullscreenchange`), `init`/`applyLanguage` refresh, FR labels `Passer en plein écran`/`Quitter le plein écran`, debug hooks `toggleFullscreen`/`isFullscreen`/`isFullscreenSupported`, README controls/interface/API/verification/screenshots, PROMPT §5.2/§7.2/§7.4/§8/§9/§10, this file; keep hidden-when-unsupported behavior and no prefs/save fields, re-verify desktop 1280/1300/1440 and 390×844 French topbar |
| UI markup/IDs/events | matching CSS + `cacheDom` + handlers + modal IDs, `data-i18n*` attrs, Help/README controls, responsive checks |
| Responsive CSS/layout | `computeLayout`/`computeFit`/`minZoom` (incl. dynamic `#toasts.top`, `--ui-top`, dock-aware mobile bottom), CSS breakpoints (≤760 recenter-only zoom panel, ≤420 stacked demand dock, height 650 scoped ≥761), README breakpoint table + known limits, PROMPT §4.3/§7.4/§9, AGENTS mobile gotchas; re-measure 390×844 (fit 0.250), 420/422 boundary, short landscape (740×360, 568×320) and desktop fit 0.8236 at 1442×902 |
| Debug API members or reset flow | end-of-file `window.Hamlet` (incl. language/audio/save hooks), README API table + verification, PROMPT §8/§9, this file |

## Browser verification checklist

Use the global `chrome-devtools` MCP server backed by `wsl-chrome-bridge`
(Windows Chrome). The Chrome WebGPU verification skill describes the bridge and
preflight:

1. **Preflight** (in WSL):
   `~/.config/opencode/skills/chrome-webgpu-verify/scripts/preflight.sh`.
   All checks must be `ok` (PowerShell mount, bridge, MCP connected, Windows
   Chrome). If the PowerShell mount is missing after a WSL restart, run
   `scripts/mount-powershell.sh`; don't work around it with another browser and
   claim real-Chrome results.
2. **Serve** the repo over HTTP on a known free port (`python3 -m http.server
   8123` from `/home/deimos411/workspace/thincity`). Use a port not owned by
   another project; confirm via the page title and `window.Hamlet` that the
   served app is this project, not another app on a busy port. Stop leftover
   servers you started when done.
3. **Get a fresh page id** with `list_pages` immediately before browser actions;
   bridge restarts invalidate old ids. Use `navigate_page` with an explicit
   `pageId`, then wait inside `evaluate_script` (page timers) — Code Mode
   `execute` has no `setTimeout`/sleep. If testing mobile, clear overrides with
   `emulate({pageId})` afterwards.
4. **Load check:** poll inside the page until `window.Hamlet?.state` exists;
   wait ~1 s for the loop. Verify title, no console messages/errors via
   `list_console_messages`, viewport, DPR, layout, camera zoom, seed and stats.
   A `fr*` browser language may auto-select French: check that, or call
   `Hamlet.setLanguage('en')` / clear `hamlet.prefs.v1` before comparing English
   baseline copy. Baseline stats: pop 110, jobs 60/64, happy 70, demand 31/80/43,
   cars 11, money 10000, buildings 23, roads 18, parks 2. Before any gesture
   `getAudioState()` must report `contextState: "none"`, `unlocked: false`,
   `playingMusic: false`. Freeze time (`state.paused = true`) for deterministic
   fixtures.
5. **Interaction checks** via `evaluate_script` (synthetic `PointerEvent`s on
   `#game` work; compute tile centres from `Hamlet.layout`/`camera`:
   `sx = layout.ax + (worldX − cam.x) × cam.zoom`, same for y, and keep in mind
   synthetic `clientX` is rounded — target the exact tile centre math, and the
   handler rounds inverse coordinates):
   - select tools via toolbar click and number keys; drag roads/zones; check
     deducted money and tiles; inspect a tile; bulldoze; verify localized hover
     pill reasons/validation strings when in French.
   - open Budget/Help/Options/New; check labels and slider update (13% → happy
     62, demand 27/77/41, net +$630; back to 9% → baseline). Verify modal open
     freezes cars/day timer, closing resumes, and unlocked music keeps playing
     (not paused/suspended) while a modal is open.
   - **Fullscreen:** bring the Chrome window to the foreground
     (`select_page(bringToFront:true)`) and click `#btnFullscreen` with MCP
     `click`; verify `isFullscreen()`/`document.fullscreenElement`, `.is-fullscreen`,
     swapped `.fs-enter`/`.fs-exit` icons, `aria-pressed`, and localized
     `Enter fullscreen`/`Exit fullscreen` ↔ `Passer en plein écran`/`Quitter le
     plein écran` labels (also after live language switches while fullscreen).
     Click again to exit. Simulate unsupported (fullscreenEnabled/
     webkitFullscreenEnabled false + request methods undefined) and verify the
     button hides and `toggleFullscreen()` returns false without console errors;
     a rejected request must leave the town/UI state untouched. Do not expect
     plain JS `requestFullscreen()` without a trusted click to succeed.
   - Options: toggle Music/SFX, drag both volume sliders, click Mute all sound,
     verify `getPreferences()`, localStorage JSON, disabled row styling, focus
     retention and that quick-mute `.muted` + title/aria stay in sync.
   - Saved city (Options → Saved city): with no save verify the empty copy and
     Save button; save and verify `hamlet.save.v1` appears separately, the
     summary date/population/treasury/local time update and focus stays on Save.
     Load/Delete each show an inline confirmation; Cancel restores focus, Load
     replaces the current town, Delete removes only the slot. Language switch
     while a confirmation/notice is open preserves and retranslates it. Reload
     with a valid save opens the quiet `resume` prompt (not dismissible by
     backdrop/Esc/×, Continue auto-focused, no `AudioContext`); Start fresh and
     New leave the save byte-for-byte intact. Cover `loadGame()` with corrupt
     JSON, wrong version, truncated tiles, road on water, fill over cap, unknown
     deco, bad state and bad history (all return false and leave the live town
     unchanged), plus thrown `setItem`/`getItem`/`removeItem` (localized error,
     existing save preserved).
   - Touch pinch vs Inspect regression (issue #1): dispatch synthetic touch
     `PointerEvent`s over a building in Inspect mode. After the first
     `pointerdown` the inspector must still be hidden; adding a second pointer
     and moving both changes `camera.zoom` with the inspector hidden during and
     after release. A matching single `pointerup` opens the right tile; movement
     > 10 px, `pointercancel` or window blur opens nothing; mouse pointerdown
     still opens immediately; a touch build-tool drag still paints both tiles.
6. **Audio checks** (real Windows Chrome; use MCP `click` on a snapshot uid or
   `press_key`, because `AudioContext` needs a trusted gesture — synthetic JS
   `dispatchEvent` does not count):
   - Before gesture: no context. Click a real button (e.g. Options), wait
     ~0.6–1.5 s; expect `contextState: "running"`, `unlocked: true`,
     `playingMusic: true`, advancing `barIndex`, non-zero RMS (~0.02–0.06) and
     peaks under 1.0. `playSfx(name)` after disabling music should return true
     for all 12 names and produce short non-silent peaks (~0.05–0.11) with no
     clipping.
   - Press `M` (or click speaker): `muted: true`, `playingMusic: false`, RMS/peak
     fall to 0, button title/aria become unmute text and `aria-pressed=true`;
     press again → scheduler resumes and RMS returns. Toggle Music/SFX off/on in
     Options; verify gains/scheduler stop/start and prefs persist across reload.
     With no saved city the town resets to the starter village; with a valid
     save, reload shows the resume prompt and prefs are unaffected.
   - Simulate visibility hidden (override `document.hidden` or switch page) +
     dispatch `visibilitychange`: context `suspended`, scheduler stopped; visible
     again → `running` and scheduler restarted. No uncaught errors if
     `AudioContext` is absent (code-check fallback).
   - Record RMS/peak ranges in README; do not claim human listening.
7. **Localization checks:** with fresh storage and a French locale, confirm
   `fr` auto-selection (`document.title`, `<html lang="fr">`, HUD `10 000 $`,
   `70 %`, `1 mars · An 1`, `Bourgade`, `Le Héraut d’Hamlet`). Switch
   `fr → en → fr` via `setLanguage` and via real Options buttons; also switch
   while Options/Help/Budget/New City or the startup resume prompt is open.
   Scan all modal `innerText` (including Saved city empty/saved/confirm/notice
   states, Help save note, New City save note and resume prompt) for
   `/\\{\\w+\\}/` placeholders (must be zero); inspect tooltips, toolbar, hover
   pills, inspector rows, ticker history, visible toasts, validation reasons and
   title/aria attributes for English leaks in French. Verify English formatting
   (`$10,000`, `70%`, `Mar 1 · Year 1`, `Settlement`, `Hamlet Herald`) after
   switching back. Reload confirms saved language; with no save the city resets,
   with a valid save the resume prompt appears (language/audio prefs kept).
8. **Deterministic simulation fixtures** (fresh `resetGame(20260421)` +
   `simulateDays(n)`, no real-time ticks in between) — see exact values in
   PROMPT §3/§9 and README verification log. Compare programmatically against
   expected numbers rather than eyeballing HUD; run at least once in English and
   spot-check the same numeric state in French (money/formatting must not alter
   gameplay).
9. **City save fidelity and determinism:** from a paused extended town (extra
   roads/zones/park, 30 simulated days, 13% tax, speed 2), save and capture all
   state fields, stats, history, and canonical tiles. Reset/mutate, then
   `loadGame()`: money, tax, calendar, tier, flags, counters, history, stats and
   canonical tiles must match; derived `x/y/noRoad` are allowed on loaded
   building dev; `dev.fill` must be preserved (no occupancy update), cars
   respawn, tool becomes Inspect, no grant/confetti, welcome-back news + toast
   appear. Compare an uninterrupted 30-day continuation with load + 30 days:
   state, stats, money, history and tiles must be identical. Record the actual
   checkpoint size/money/pop in README and PROMPT.
10. **Visual screenshots:** real Windows Chrome screenshots must be non-blank and
   visually plausible. Capture at least the desktop fit view, a zoomed daytime
   town, dusk and deep-night (`setSkyPhase(0.8)`, verify navy sky + stars + lit
   windows + lamps), Budget modal, Help modal, Options modal (French too),
   inspector + hover pill/preview, and one narrow emulated viewport. Refresh
   `docs/screenshots/*.webp` whenever HUD buttons/layout change. Check for layout
   collisions (topbar including new buttons, floater/cloud overlap, modal scroll
   and controls inside the sheet) and no console errors. Update README gallery
   alt text/captions and AGENTS capture list for added/removed images.
11. **Mobile emulation check:** `emulate({pageId, viewport:"390x844x2,mobile,touch"})`,
    reload, wait, verify responsive rules: center/width 390, no horizontal body
    scroll, top-bar children have no overlap (3 rows / 138 px in French,
    six-button action row ~229.6 px wide with the fullscreen button visible),
    toasts top below topbar (158 px via `computeLayout`), single-column
    modals/toolbar dock/two-line ticker intact. Confirm the map fits
    (fitZoom 0.250, x = 12–378) and is clear of the top bar and dock; toolbar
    296.6 × 48.6 and demand card 91.6 × 71.1 are stacked with a 6.4 px gap;
    recenter panel (47.6 × 47.6) sits above demand with zoom +/− hidden; opening
    the inspector (bottom 642, 5.9 px above demand) fades recenter to opacity 0;
    recenter returns zoom to 0.250 after pinch; touch pinch 0.250 → 0.500 keeps
    the inspector hidden; tap opens Cottages; touch road drag paints 2 tiles for
    $40. With the Saved city box, Options at 390 × 844 measures about 346 × 808
    after its animation settles and scrolls internally (~72 px) so Back to the
    city is fully visible after scrolling; the resume prompt fits (~346 × 417).
    Confirm load/delete confirmation buttons remain reachable. Spot-check
    360 × 740, 320 × 640 (demand not stretched), 420 × 844 and 422 × 844 (stacked
    vs side-by-side), 740 × 360 / 568 × 320 landscape (map fits strip; inspector
    clears top bar and scrolls), and desktop 1442 × 902 / 1302 / 1280 (fit
    0.8236 / 0.8210 / 0.8060, no top-bar overlap; desktop 1440 × 640 keeps
    demand left 78). Record remaining caveats (3-row 138 px topbar, tiny
    landscape map, physical phones unverified) rather than treating desktop
    screenshots as phone verification. Clean up with `emulate({pageId})`
    (recheck page/modals afterwards: clearing emulation can reload and reopen
    the resume prompt when a save exists).
12. **Update docs:** if behavior or numbers changed, edit README/PROMPT/AGENTS
    together, including the verification date/browser/measured values. Refresh
    `french.webp` when Options changes (it now includes Saved city). Run the JS
    syntax check and the two grep checks (external requests, storage/audio
    surface) after script edits and inspect `list_console_messages` before
    declaring success.
13. **Cleanup:** close test pages you opened (`close_page` if available) or
    leave only the user's original tab; stop local servers you started if they
    are no longer needed. Don't kill the user's normal Chrome profiles.

Last verified with this checklist: **2026-12-26**, Windows Chrome
**159.0.8154.108** via `wsl-chrome-bridge`, fresh load at 1442 × 902 CSS
(DPR 1.25) and emulated 390 × 844 DPR 2 mobile/touch (touch pinch regression
measured desktop zoom 0.824 → 1.647 and mobile zoom 0.250 → 0.500 with
inspector hidden, recenter returned 0.250, tap opened Cottages); mobile polish
pass (390 × 844 fitZoom 0.250 map x = 12–378 clear of topbar/dock, toolbar
296.6 × 48.6 and demand 91.6 × 71.1 stacked with 6.4 px gap, recenter-only panel
47.6 × 47.6 above demand, inspector bottom 642 fading recenter, 360/320 portrait
and 740×360/568×320 landscape fits, 420/422 stack boundary, desktop 1442/1302/1280
fit 0.8236/0.8210/0.8060 and topbars unchanged, desktop 1440×640 demand left 78,
Options 346 × 808 and resume 346 × 417, baseline and both fixtures unchanged,
no console messages or errors); audio
unlock/music/SFX, mute, visibility suspend/resume, live English/French switching, preference
persistence, both fixtures, manual city save/resume (validation, blocked
storage, New/Start-fresh preservation, exact 30-day continuation, desktop/mobile
layout), touch Inspect/pinch regression (issue #1), road styling pass (issue
#2: asphalt/sidewalk/white markings/zebra crossings inspected at fit, 2.4×,
4.2× and 5.6× in day and night plus a synthetic straight/curve/junction/isolated
road pattern, baseline and 30-day fixture unchanged), cosmetic seasons/weather
pass (clear/cloudy/rain/snow/fog override snapshots and visuals at fit, zoomed
town and deep night, 270-day spring→summer→autumn→winter schedule,
save→load environment fidelity with no weather fields in save JSON, mobile
390 × 844 rain check, baseline/starter 30-day fixture unchanged, no console
errors), fullscreen pass (issue #3: top-bar `#btnFullscreen` enter/exit via
trusted clicks in real Windows Chrome with `.is-fullscreen`/aria/icon/title
updates in English and French including live language switches while
fullscreen, unsupported fallback hides the button and `toggleFullscreen()`
returns false, rejected request leaves state untouched, desktop 1442/1302/1280
CSS topbar no overlap and 390 × 844 French mobile topbar 138 px / six-button
action row 229.6 px with no overlap, Options with save still 346 × 808,
baseline and both fixtures unchanged, only the HTML document requested) and
refreshed screenshots over a new deterministic 120-day demo town (418
citizens, Town, 229/306 jobs, 62% happy, $15,030, 67 buildings, four ledgers)
passed with no console messages or errors.
Not yet
verified: human listening on speakers/headphones, physical touch hardware,
screen-reader traversal, FPS/long-session performance, non-Chrome browsers,
notches/safe-area insets on real phones.

## Known limitations and follow-ups

- **Mobile polish follow-ups (core layout fixed 2026-12-26):** the 390 px map now
  fits (0.250 zoom), demand stacks above the toolbar at ≤420 px, the recenter
  button shows above the dock, and short landscape fits the whole map. Remaining:
  add a physical-phone check (touch hardware, notch safe areas, iOS/Android
  browsers), consider trimming the 390 px top bar from three rows / 138 px, and
  note that very short landscape windows fit the map as a tiny plan until
  pinched. Reduced-motion canvas gating and performance telemetry are still
  open; see the bullets below.
- **Fullscreen needs browser support.** `#btnFullscreen` hides itself when the
  Fullscreen API is unavailable, and browser/OS policies (embedded frames, kiosk
  mode, some mobile browsers) can reject a request; the game stays in place
  without errors. Fullscreen state is browser-owned and never saved.
- **Manual single-slot save only.** One city per browser profile lives in
  `localStorage['hamlet.save.v1']`, separate from prefs; no autosave, named
  slots, export/import, cloud sync, save history or undo. Clearing site data
  removes it. Start fresh and New preserve the slot, so later launches keep
  offering the old save until Save city overwrites it or Delete save removes it.
  New City confirms and immediately replaces the current unsaved town without
  offering to save it first.
- **Audio is procedural and partially unverified.** Web Audio only (no files);
  signal levels and non-silence are checked programmatically, but human listening
  on physical speakers/headphones and mix/timbre tuning remain. Browsers without
  Web Audio stay silent.
- **Two languages only.** English + French (`fr-FR`) inline dictionaries; docs
  are English with French captures. Adding locales means extending FR-style
  catalogs and formatting helpers.
- **No performance telemetry.** No adaptive quality, no FPS sampling in-game, no
  measured low-end benchmark. The per-frame slab shadow blur, full-scene redraw
  and audio synthesis are the first profile targets. Do not claim FPS results
  without a foreground-window measurement.
- **Reduced-motion** only covers CSS; canvas ambience and audio keep running.
- **Chrome-only verification.** Desktop checks are real Windows Chrome; other
  engines and screen readers are untested.
