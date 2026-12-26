# Hamlet — A Tiny City Builder

**A cozy, single-file isometric city builder that runs entirely in your browser.**

Hamlet starts as a small **Settlement** on a bay shoreline: a cross-shaped Main
Street, 23 buildings, two parks and 110 citizens. Lay streets, paint residential,
commercial and industrial zones beside them, and watch the town grow from
cottages to glass towers while demand, land value, happiness and the monthly
ledger push back.

Everything is drawn and simulated procedurally in one `index.html` — **Vanilla
JavaScript, Canvas 2D, CSS and Pointer Events**, with no build step, no
dependencies, no external images or fonts, no network requests and no audio
files (sound is synthesized with Web Audio).
The game also has a live day/night cycle (about three minutes long), four
cosmetic seasons with deterministic weather (clear, cloudy, rain, snow and fog),
animated traffic, lit windows and street lamps at night, an inspector, an
advisor, a monthly budget with an adjustable tax rate, milestone titles and a
seeded map generator for starting a new city.

A gentle, fully procedural soundtrack and sound effects are synthesized live
with the Web Audio API (no audio files), and the whole interface is playable in
**English or French** with localized dates and number formatting. Open
**Options** to change language, music, effects and volume, or to save one city
on the device. Language, audio and the optional saved city are remembered
locally; with a save present, opening the page asks whether to continue it or
start fresh.

[**Play online**](https://niuqsoj.github.io/hamlet/) · [Run locally](#run-it) · [Screenshots](#screenshots) · [Controls](#controls) · [How the city works](#how-the-city-works) · [Sound, music and language](#sound-music-and-language) · [Debug API](#debug-and-test-hook)

[![A summer afternoon in an expanded Hamlet: a Town of 418 citizens with houses, shops, offices, glass towers and parks beside a bay.](docs/screenshots/hero-day.webp)](https://niuqsoj.github.io/hamlet/)

*A summer afternoon in an expanded demo Hamlet — a Town of 418 citizens after 120 simulated days.*

> [!NOTE]
> **Desktop is the primary target.** A responsive touch layout is included
> (one-finger build/inspect, two-finger pinch zoom, a fit-to-width map with a
> mobile recenter button and a stacked demand/toolbar dock), but physical
> phones are not verified yet. See [Known limitations](#known-limitations).

## Contents

- [Run it](#run-it)
- [At a glance](#at-a-glance)
- [Screenshots](#screenshots)
- [First five minutes](#first-five-minutes)
- [Controls](#controls)
- [How the city works](#how-the-city-works)
- [Sound, music and language](#sound-music-and-language)
- [Interface](#interface)
- [Architecture](#architecture)
- [Debug and test hook](#debug-and-test-hook)
- [Verification notes](#verification-notes)
- [Known limitations](#known-limitations)
- [License](#license)

## Run it

**Play online:** [https://niuqsoj.github.io/hamlet/](https://niuqsoj.github.io/hamlet/) — served from `main` by GitHub Pages, no install needed.

To run locally from this folder:

```bash
python3 -m http.server 8123
```

Open **http://localhost:8123/** in a modern browser.

That is the whole setup. The repository is `index.html`, these three Markdown
documents, the MIT [`LICENSE`](LICENSE) and the screenshots in
[`docs/screenshots/`](docs/screenshots/). The page has no fetch calls and no
module imports, so opening `index.html` directly usually works too; serve it
over HTTP when in doubt and for reproducible browser checks.

On a first visit the interface picks French when the browser language starts
with `fr`, otherwise English. Use **Options** to switch language, tune sound or
save one city. Preferences are always remembered locally. If a saved city
exists, the next visit opens with a **Continue your Hamlet?** choice between
restoring it and starting fresh from the starter town; starting fresh leaves
the save intact.

## At a glance

| | |
| --- | --- |
| **Deliverable** | `index.html` (HTML + CSS + one strict-mode IIFE; ~318 KiB, no dependencies) |
| **Map** | 22 × 22 isometric tiles (64 × 32 px diamonds) with a procedural bay and woodland |
| **Starting city** | "Hamlet", a Settlement on **March 1, Year 1**, with **$10,000**, **9%** tax, **110 citizens**, **60 / 64 jobs**, **70% happiness** |
| **Calendar** | All months are 30 days; a simulation day lasts 1.05 s / 0.52 s / 0.30 s at 1× / 2× / 3× |
| **Day/night** | Independent 175-second ambient cycle; simulation pause does not freeze the sky |
| **Seasons & weather** | Calendar seasons recolor ground/park/foliage/flowers; deterministic five-day cosmetic clear/cloudy/rain/snow/fog derived from seed + date; never saved or economic |
| **Audio** | Procedural Web Audio music + SFX, on after the first interaction; quick mute, `M`, and per-channel volume in **Options** |
| **Languages** | **English** and **Français** (`fr-FR`); auto-detects French browsers, switches live in Options, localizes dates/numbers |
| **Fullscreen** | Top-bar button enters/leaves browser fullscreen; hidden automatically when the browser doesn't support it |
| **Persistence** | Manual single-slot city save in `localStorage['hamlet.save.v1']`, separate from language/audio preferences in `hamlet.prefs.v1`. A saved city is offered on startup; **New** never erases it. No autosave |
| **Debug surface** | `window.Hamlet` (state, tools, simulation, camera, audio, language and save helpers) |

## Screenshots

Every image is a real Windows Chrome capture of the shipped game at a 1440 × 900
CSS viewport target (measured 1442 × 902 CSS, DPR 1.25; 1803 × 1127 WebP). The
demo town is the deterministic starter map extended through the public
`window.Hamlet` test hook; images are only WebP-compressed.

| Night falls | Monthly budget |
| :---: | :---: |
| [![Hamlet at night, with lit windows, glowing street lamps, headlights and stars over the bay.](docs/screenshots/night.webp)](docs/screenshots/night.webp) | [![The Monthly Budget modal showing revenue and expenses, a projected balance, a 9% tax slider and four recent monthly ledgers.](docs/screenshots/budget.webp)](docs/screenshots/budget.webp) |
| *Stars, lit windows, street lamps and headlights at deep night.* | *Revenue and expense lines, the 5–15% tax slider, projected balance and recent ledgers.* |

[![The tile inspector for a level-3 commercial Glass tower beside the hover pill over a neighbouring Office block.](docs/screenshots/inspector.webp)](docs/screenshots/inspector.webp)

*The tile inspector for a level-3 commercial Glass tower, with the hover pill over another building.*

[![The Options panel in French, showing language, music and sound effect controls and the Saved city section over a blurred town.](docs/screenshots/french.webp)](docs/screenshots/french.webp)

*The bilingual **Options** panel in French (`fr-FR`): language, audio controls and the **Saved city** section.*

## First five minutes

1. **Extend Main Street.** Pick **Road** (`2`) and drag across the grass. Streets
   cost $20 per tile. The starter town already has an 18-tile cross of Main
   Street and Cross Street to build on.
2. **Paint zones along a street.** Pick **Residential** (`3`), **Commercial**
   (`4`) or **Industrial** (`5`) and drag across empty land. Zones cost $10 per
   tile; they only grow when at least one of their four edges touches a street.
   A zoned parcel with no street shows a small amber **!**.
3. **Follow the demand bars.** The bottom-left **Demand** card shows R (green),
   C (blue) and I (amber) demand. At the start, shops are in high demand (80%),
   industry is moderate (43%) and housing is mild (31%). New buildings break
   ground as demand stays above 24%, and they upgrade when demand, land value
   and occupancy are strong.
4. **Watch the advisor.** The bottom-right **City status** card shows the next
   population title and a contextual hint (missing streets, high demand,
   unemployment, a need for parks, steep taxes, and so on). The **Hamlet
   Herald** ticker along the bottom rotates town news and tips automatically.
5. **Open Budget.** See the monthly breakdown, drag the property tax rate between
   5% and 15%, and check recent ledgers. Taxes are collected when the 30-day
   month closes.

The town climbs through **Outpost → Settlement (50) → Village (160) → Town
(350) → City (750) → Metropolis (1,400)**. Reaching a new tier awards a one-time
development grant equal to **$250 × the tier index** (Village +$500, Town +$750,
City +$1,000, Metropolis +$1,250; the starter town begins as a Settlement with
no grant) and plays a short confetti celebration.

## Controls

### Desktop

| Input | Action |
| --- | --- |
| **Left click** | Use the active tool on a tile; in **Inspect** mode, open the tile inspector |
| **Left-drag** | Paint streets, zones, parks or bulldoze continuously (line-interpolated across tiles) |
| **Right-drag / middle-drag** | Pan the camera |
| **W A S D** / **arrow keys** | Pan the camera (540 px/s at the current zoom) |
| **Mouse wheel** | Zoom at the cursor (up to 2.7×; the lower limit follows the fitted view, about 0.45× on a desktop fit and down to the fitted width on narrow phones) |
| **+ / −** | Zoom in/out around the view centre |
| **Space** | Pause / resume the simulation |
| **1 – 7** | Select Inspect, Road, Residential, Commercial, Industrial, Park, Bulldoze |
| **B / I** | Bulldoze / Inspect shortcuts |
| **F** | Smoothly recenter and refit the map |
| **H** or **?** | Open the in-game handbook |
| **M** | Mute / unmute all sound (when no modal is open) |
| **Fullscreen button** | Enter / leave browser fullscreen (top-bar icon beside mute; hidden if the browser doesn't support it) |
| **Esc** | Close a modal; else close the inspector; else return to Inspect |

While a modal is open (Budget, Help, Options, New City or the startup
saved-city prompt), simulation, traffic and shortcuts are paused. For Budget,
Help, Options and New City, clicking the dimmed backdrop, the close button or
pressing `Esc` closes the modal. The saved-city prompt requires an explicit
**Continue saved city** or **Start fresh** choice; backdrop clicks and `Esc` do
not dismiss it. Selecting a build tool automatically closes the inspector.

### Tools

| Key | Tool | Cost | What it does |
| --- | --- | --- | --- |
| `1` | **Inspect** | Free | Hover for a summary pill; click for the inspector card |
| `2` | **Road** | $20 | Street tile. Can replace an undeveloped zone parcel; cannot replace buildings, parks or another street |
| `3` | **Residential zone** | $10 | Green housing parcel. Can repaint a different undeveloped zone; cannot overwrite buildings or roads/parks |
| `4` | **Commercial zone** | $10 | Blue shops/offices parcel (same rules) |
| `5` | **Industrial zone** | $10 | Amber workshops/factories parcel (same rules) |
| `6` | **Park** | $55 | Pocket park, pond garden or fountain plaza. Can replace an undeveloped zone; not buildings or roads |
| `7` | **Bulldoze** | $4 / $2 | Clears any development for $4, or wild trees/flowers/rocks for $2. Water cannot be cleared |

All builds require land (water is invalid) and enough money. One tile per
click; drag to paint a row. If the preview or hover pill turns red, it says why
("Can't build on water", "Bulldoze this first", "Already zoned", …). If the
treasury cannot cover a tile, building stops for that stroke and a throttled
"Not enough funds" toast appears. Streets, zones and parks clear wild
decorations automatically.

### Touch

The responsive layout at 760 px and below moves the toolbar to a horizontal dock
above the ticker and compacts the top bar and demand card. At 420 px and below
the demand card stacks above the toolbar so they never overlap, and the fit view
leaves room for the whole bottom dock. Only the recenter button remains in the
zoom panel on touch layouts (zoom in/out stay in pinch/keyboard/desktop controls).

| Input | Action |
| --- | --- |
| **One finger, build tool active** | Paint tiles with the active tool |
| **One finger, Inspect active** | Tap a tile to open the inspector (selection happens on release, not press) |
| **Two-finger pinch / drag** | Zoom and pan the map together; cancels any pending tap so pinch never opens the inspector |
| **Recenter button** | Floats above the demand card; returns to the fitted map after panning or pinching |
| **On-screen buttons** | Tools, time controls, Budget, mute, fullscreen, Help, Options, New, recenter, and modal/save-choice buttons |

There is no one-finger pan on touch (only pinch moves the camera); hover
tooltips and toolbar labels are disabled on narrow screens, so tool costs live
in the handbook and the Help modal. In Inspect mode a touch or pen tap opens the
inspector only after release, provided the finger moved no more than 10 px and no
second pointer or cancellation intervened. This keeps the inspector sheet from
opening under the first finger and intercepting the second finger during a pinch.

## How the city works

### Zones, buildings and growth

Each zone parcel has three levels. New parcels always start at level 1 when
they develop; marginal buildings upgrade themselves in place (re-rolling their
procedural appearance) as the neighbourhood improves.

| Zone | Color | Level 1 → 2 → 3 | Capacity (level 1 / 2 / 3) | Visual families |
| --- | --- | --- | --- | --- |
| **R** Residential | Green `#3f9f65` | Cottages → Apartments → High-rise | 6 / 16 / 34 residents | Gabled cottages; mid-rise blocks with balconies and roof tanks/gardens; slim towers |
| **C** Commercial | Blue `#3f86c9` | Corner shop → Office block → Glass tower | 6 / 14 / 28 jobs | Striped-awning shops; glazed offices; podium-and-shaft glass towers |
| **I** Industrial | Amber `#df9f35` | Workshop → Factory → Industrial works | 8 / 16 / 28 jobs | Low workshops; big factories with smokestacks and monitors; silo complexes with tall striped stacks |

- **Street requirement:** a zoned parcel develops only if a street sits directly
  north, south, east or west of it. Buildings whose last adjacent street is
  bulldozed are marked **cut off** (amber **!** badge); they keep their
  residents/workers in memory but stop contributing population, jobs, capacity
  and tax until a street is restored. The inspector explains both states.
- **Development chance per day:** for a street-connected parcel with zone
  demand above 24%:

  `p = (0.018 + 0.115 × (demand − 24) / 76) × (0.82 + landValue / 280)`

  A deterministic hash of the day, tile and zone decides whether it develops.
  The new building starts empty at level 1 with a fresh procedural seed.
- **Upgrade chance per day** (street-connected buildings only):

  | Upgrade | Demand | Land value | Occupancy | Extra | Daily chance |
  | --- | --- | --- | --- | --- | --- |
  | Level 1 → 2 | > 46% | ≥ 36 | ≥ 70% | — | `0.011 + max(0, lv − 36) / 900` |
  | Level 2 → 3 | > 56% | ≥ 58 | ≥ 78% | city pop ≥ 100 | `0.0065 + max(0, lv − 58) / 1100` |

  A successful upgrade shows a floating "Upgraded!" label and increments the
  seed. Level 3 is the cap.
- **Occupancy:** residents and workers fill gradually rather than instantly.
  Residential capacity targets `min(resCap, floor(jobCap / 0.55) + 4)` citizens;
  each day up to 24% of the unfilled gap moves in (or 8% of residents leave if
  there are too few jobs). Jobs target `min(jobCap, floor(pop × 0.55))`; up to
  32% of vacancies fill per day, or 10% of staff are cut if the workforce
  shrinks. Moves are apportioned across active buildings by largest remainder.
  The labour-force participation ratio is **0.55**.
- **Land value (0–100 per tile):** base 41, −3 on sand, `+2.4 × (4 − waterDistance)`
  for tiles within three steps of the bay, parks add up to 26
  (`26 × (1 − d/5)` for Chebyshev distance `d ≤ 4`, capped at 26), nearby wild
  trees add up to +4 (0.8 per oak/pine within two tiles), road adjacency +2,
  and industrial pollution subtracts up to 2 × 22. Each industrial building's
  pollution strength is `(0.55 + 0.28 × level) × (1 − d / 5.2)^1.25` within
  5.2 tiles (capped at 2). Final value is clamped to 6–100.
- **Happiness (5–99):**

  `round(clamp(64 + parkScore − avgPollution × 30 − unemployment × 120 − (taxRate − 9) × 2.2 − (money < 0 ? 8 : 0), 5, 99))`

  where `parkScore = min(16, parks × 8.5 / max(0.45, pop / 120))` and
  `avgPollution` is the mean pollution on active residential tiles.
- **Demand (0–100):** when there are no residential or job buildings at all,
  R = `48 + round((happy − 64) × 0.3)`, C = 46, I = 46. Otherwise:

  - **R** = `18 + jobVacancy × 95 − unemployment × 170 − residentialVacancy × 55 + (happy − 55) × 0.45 − (jobCap = 0 ? 12 : 0)`
  - **C** = `20 + pop × 0.62 − comCap × 0.55 + (happy − 55) × 0.35`
  - **I** = `27 + pop × 0.27 + comCap × 0.16 − indCap × 0.55 + (happy − 55) × 0.30`

  All are rounded and clamped to 0–100. The demand card animates bar heights to
  these percentages.

### The monthly ledger

A month is 30 days. When day 30 rolls over, the ledger closes and the net is
added to the treasury; the newest six months are kept for the bar chart in the
Budget modal.

| Revenue (per month) | Formula |
| --- | --- |
| Residential tax | `pop × (taxRate / 100) × 32` |
| Commercial tax | `commercialStaff × (taxRate / 100) × 44` |
| Industrial tax | `industrialStaff × (taxRate / 100) × 36` |

| Expense (per month) | Formula |
| --- | --- |
| Streets | `roads × 1.8` |
| Parks & recreation | `parks × 10` |
| City services & upkeep | `24 + pop × 0.35 + allBuildings × 0.8` (counts cut-off buildings too) |

- The tax rate is adjustable from **5% to 15%** in 1-point steps (default 9%).
  Each point above 9% costs 2.2 happiness (and each point below cheers citizens
  by the same amount), which feeds back into demand. Opening a new building or
  adding a resident updates the tax base immediately.
- The starter town projects **+$528 revenue** (residential $317, commercial $95,
  industrial $117) against **−$133 expenses** (streets $32, parks $20, services
  $81): **+$395 / month** at 9% tax.
- The treasury can go negative; when it is below zero, happiness takes an extra
  −8 and the ticker warns you. Building is blocked whenever `money < cost` —
  there is no loan mechanic and no bankruptcy game-over.
- The first closed ledger triggers a toast with the revenue − expenses = net
  equation. Later ledgers update the ticker and flash the treasury chip.

### Titles, advisor and news

| Tier | Citizens needed | One-time grant if reached in play |
| --- | --- | --- |
| Outpost | 0 | — |
| Settlement | 50 | $250 (starter town starts here with no grant) |
| Village | 160 | $500 |
| Town | 350 | $750 |
| City | 750 | $1,000 |
| Metropolis | 1,400 | $1,250 |

The tier is based on the highest population tier ever reached — losing
population does not demote the title or re-award a grant. The City status card
shows the current title, "Next: …" target, a progress bar from the current tier
threshold to the next, the literal population fraction, a percentage, and a
"N to go" chip. The advisor picks one prioritized hint (missing street, no
roads, low funds, unemployment, strong demand, vacant homes, little green
space, steep taxes, or a rotating tip). The Hamlet Herald ticker shows the
latest event immediately and rotates through up to seven recent items every
8.5 s; every ninth day a contextual or flavor news line is generated.

### Inspector

Click any tile with **Inspect**. The top-right card shows:

- **Water / sand / meadow / wooded meadow:** tile type, land value, road
  adjacency, and (for water) its land-value bonus.
- **Street:** how many of its four sides connect to another street, land value
  and monthly upkeep.
- **Undeveloped zone:** zone blurb, current zone demand, land value, road
  access, and a status note ("needs a street", "demand is soft", or "ready to
  build").
- **Park:** variant name (Pocket park, Pond garden, Fountain plaza), land value,
  the city-wide happiness bonus, and upkeep.
- **Building:** family and level, description, occupancy meter (residents or
  workers), land value, road access, estimated monthly city tax, and either a
  cut-off warning, a "prime for an upgrade" note, or the thresholds for its next
  upgrade.

### Day/night, traffic and ambience

- The sky loops through a full day every **175 real seconds** (starting at phase
  0.36, late morning). Dusk adds a warm gradient; night deepens the sky into a
  navy gradient with twinkling stars, then tints the world and re-lights
  hundreds of hash-selected windows, shop spill lights, street lamps, park
  lamps, tower beacons and car headlights. Pausing the simulation does not
  pause this ambient cycle, water drift, tree sway or cloud drift.
- **Traffic** is driven by `clamp(round(pop / 20) + round(jobs / 24) + 2, 3, 30)`
  vehicles when a street network exists (starter: **11**). Vehicles wander the
  connected streets, preferring to go straight 50% of the time at junctions,
  U-turning at dead ends, and despawning if their street is removed. Cars
  travel 0.86–1.28 tiles/s, trucks 0.66–0.88 and buses 0.72–0.92, multiplied by
  1 / 2 / 2.7 at 1× / 2× / 3×. Trucks appear once industrial staffing exceeds 8;
  buses appear once population reaches 240. Cars never collide with each other.
- **Seasons and weather** are cosmetic and deterministic, derived from the
  saved `seed` and calendar (`month`/`day`/`year`) without touching growth,
  budget or save format. March–May is Spring, June–August Summer,
  September–November Autumn and December–February Winter; ground, sand, park
  lawns, oaks, pines, bushes and flower beds use seasonal palettes (spring is
  the baseline look; winter frosts the map, mutes oaks and suppresses flowers).
  Weather is chosen in deterministic five-day blocks by a hash of seed and
  calendar: Spring `clear 40% / cloudy 24% / rain 26% / fog 10%`, Summer
  `54 / 20 / 21 / 5`, Autumn `30 / 26 / 26 / 18`, Winter
  `clear 24% / cloudy 28% / snow 32% / fog 16%`. `env` smoothly blends cloud
  cover, rain, snow, fog, wetness and snow cover in real time: overcast dims the
  sky and masks stars, rain darkens/wets roads with streaks, snow adds white
  ground/road drifts plus caps on trees, roofs and chimneys with falling flakes,
  and fog adds haze and drifting low banks. Weather particles and transitions
  keep running while paused or when a modal is open, like the sky and water.
  `window.Hamlet.getEnvironment()` reports it and `setWeather(kind)` previews a
  kind (`clear|cloudy|rain|snow|fog|auto`) for debugging; there is no weather
  audio and no gameplay effect yet.
- Each building seed chooses palette and silhouette variants deterministically.
  Factories animate smoke puffs; trees and bushes sway; water sparkles and
  pulses foam at the shoreline. Sound and music are synthesized separately; see
  below.

## Sound, music and language

### Procedural audio

Everything you hear is generated in the browser with the Web Audio API — there
are no audio files, samples or network requests. The engine is lazy: no
`AudioContext` exists until the first click, tap or keypress, which respects
browser autoplay rules. Music fades in after that gesture; hiding the tab
suspends the context and returning resumes it.

- **Cozy acoustic soundtrack.** A look-ahead sequencer plays a soft D-major
  progression at 78 BPM: plucked arpeggios (triangle + sine plus a quiet pick
  transient), a warm detuned pad, round bass plucks and occasional high bells.
  Daytime is a little brighter and busier; at night the pad darkens, the plucks
  thin out and bells come forward. Music keeps playing while the simulation is
  paused or a modal is open, and stops cleanly when muted/disabled or hidden.
- **Sound effects.** Subtle UI ticks and modal opens/closes, distinct short
  cues for road, zone, park, bulldoze and invalid/no-funds actions, plus upgrade,
  ledger-coin, tier-fanfare and new-city chimes. Build-paint sounds are throttled
  so dragging a long street does not machine-gun. A compressor/limiter catches
  peaks before the destination.
- **Controls and defaults.** Music is on at 55%, sound effects on at 70%, master
  unmuted. Both levels are 0–100 sliders in **Options**; music and effects can
  be toggled separately, and **Mute all sound** mirrors the top-bar speaker
  button (`M`). Language and audio preferences are stored under
  `hamlet.prefs.v1` in `localStorage`; an explicitly saved city lives separately
  under `hamlet.save.v1`, so changing sound settings never touches it.
- **Graceful fallback.** If Web Audio is unavailable or blocked, the game runs
  normally and simply stays silent.

### English and French

- **Full interface coverage.** Every label, tooltip, modal, advisor line,
  ticker story, toast, inspector row, help step, aria-label and document title
  is translated. `Français` also localizes months/seasons, dates, currency and
  percent formatting: `10 000 $`, `+1 842 $ / mois`, `31 %`, `1 mars · An 1`.
  English keeps `$10,000`, `31%`, `Mar 1 · Year 1`. The newspaper becomes
  `Le Héraut d’Hamlet`; tiers are `Avant-poste → Bourgade → Village → Bourg →
  Ville → Métropole`.
- **Choosing a language.** On a first visit the browser language decides:
  anything starting with `fr` starts in French, otherwise English. **Options**
  has an `English / Français` selector; switching applies immediately to the
  HUD, toolbar tooltips, open modal, inspector, hover pill, ticker history and
  active toasts without resetting the town. The language choice is saved for
  the next visit.
- **One offline file.** Both dictionaries live inline; numbers use the
  browser's built-in `Intl`/`toLocaleString` support. No network requests,
  translation service or font dependency is involved.

## Interface

The HUD is a set of DOM panels layered over the canvas while the town is drawn
procedurally below, keeping labels crisp at any zoom.

| Region | What it holds |
| --- | --- |
| **Top bar** | Brand and "Mayor's Desk", four live stats (Treasury, Citizens, Jobs filled/capacity, Happiness), date + season, pause and 1×/2×/3× speed, Budget / mute / fullscreen / Help / Options / New buttons |
| **Left toolbar** | Inspect, Road, Residential, Commercial, Industrial, Park, separator, Bulldoze; hotkey badges; hover tooltips with costs |
| **Demand card** (bottom-left) | Vertical R / C / I bars with hover titles; compact on mobile and stacked above the toolbar at ≤ 420 px |
| **City status card** (bottom-right) | Current tier, next milestone, progress bar, "N to go" chip, advisor avatar + hint |
| **Inspector** (top-right) | Context card for the selected tile; hides zoom controls while open; bottom sheet on mobile; dismissed with ×, Esc, or choosing a tool |
| **Zoom controls** (right-centre) | +, −, recenter; on mobile only the recenter button remains, floating above the demand card |
| **Ticker** (bottom) | "Hamlet Herald" badge (localized), rotating single-line/2-line news, desktop shortcut hints |
| **Toasts** (top-centre) | Up to three stacked notices (first ledger, tier-ups, not enough funds, new city, save/load feedback); auto-dismiss after 5.2 s |
| **Hover pill** | Follows the cursor over the map: tile summary in Inspect mode, or tool name + cost / reason / "Not enough funds" |
| **Modals** | Startup saved-city choice, Budget, handbook (Help), Options and New City confirmation; blurred backdrop, focus on the primary action or close button |

The visual language is warm cream paper panels over a deep forest-green
top/ticker (`#173f35` family), golden-amber primary buttons (`#f4c15d` /
`#f0b143`), serif display headings (Iowan Old Style / Palatino / Book Antiqua /
Georgia) and a rounded UI sans stack (Avenir Next / Segoe UI / Helvetica Neue /
Nunito Sans / Arial). Zone and demand colors stay consistent everywhere:
residential `#3f9f65`, commercial `#3f86c9`, industrial `#df9f35`, park
`#3d8d59`, streets `#5b666d`, danger coral `#dd6d4c`.

### Budget modal

Shows revenue and expense line items, projected monthly balance, the property
tax slider (5–15%) with a mood hint, and the recent-ledger bar chart. Slider
changes apply immediately to the live simulation state, so the top-bar
happiness, demand card and advisor update behind the modal before you close it.
All numbers are rounded only for display.

### Options modal

Holds the `English / Français` language selector, separate Music and Sound
effects toggles with 0–100 volume sliders, a **Mute all sound** toggle that
mirrors the top-bar speaker button, and the **Saved city** section. Language and
audio changes apply live and persist in `localStorage`; closing with **Back to
the city** or `Esc` resumes the simulation. See
[Sound, music and language](#sound-music-and-language).

### Saving a city

Hamlet has **one manual save slot** per browser/device; there is no autosave.

- **Save city** in **Options → Saved city** writes the current town: seed,
  terrain tiles, decorations, development (including building occupancy),
  money, date, tax rate, speed/paused state, tier, flags, counters, monthly
  ledgers, tip position and partial-day progress. Camera, selection, vehicles,
  particles, audio and open panels are not saved. Options freezes simulation, so
  the snapshot is taken from a still town. The section then shows the saved
  date, population, treasury and local save time.
- **Load saved city** asks before replacing unsaved progress in the current
  town. The load rebuilds tiles from the save, recomputes land values, water
  distances, road access and statistics, preserves building occupancy and
  ledgers, respawns traffic, resets the camera and tool to Inspect, and shows a
  "Welcome back" news line. It does not replay milestones or grants.
- **Delete save** asks for confirmation and removes only the save; the current
  town is untouched. **New** and **Start fresh** also leave the save alone.
- On launch, a valid save opens **Continue your Hamlet?** with its summary.
  **Continue saved city** restores it; **Start fresh** starts the normal seeded
  starter town while keeping the save available in Options. Saving later
  overwrites the slot.
- Saves are versioned (`hamlet.save.v1`, format version 1) and fully validated
  before anything is changed. Corrupt, truncated, wrong-version or structurally
  invalid data is ignored, and load failure leaves the current town untouched.
  Blocked or full browser storage produces a localized inline/toast error.
  Only whitelisted, type-checked fields are restored; saved text is never
  inserted as HTML.

### Responsive breakpoints

| Viewport | Changes |
| --- | --- |
| ≤ 1280 px | Brand subtitle hidden, stat/button spacing tightened, Budget/Help/Options/New labels hide; mute and fullscreen are always icon-only |
| ≤ 1080 px | Stat labels hidden, smaller brand/logo, goals card narrower, fewer ticker hints |
| ≤ 860 px | City status/advisor card hidden, compact date, ticker hints hidden |
| ≤ 760 px | Mobile layout: wrapping top bar (two rows around 500 px, three at 390 px), horizontal bottom toolbar, compact demand card, recenter-only zoom panel above the dock, 2-line ticker, inspector as a bottom sheet that clears the map/top bar/dock, single-column modals, touch-friendly hit areas, and a fit view computed above the whole bottom dock |
| ≤ 420 px | Demand card stacks above the toolbar (bottom 125 px); recenter button and bottom-sheet inspector sit above the demand card (bottom 202 px), so the dock never overlaps |
| ≤ 740 px height (≥ 761 px wide) | Advisor hidden on desktop, tighter toolbar/demand card |
| ≤ 650 px height (≥ 761 px wide) | Demand card shifts beside the toolbar, ticker hints hidden; mobile layout is unaffected |

`prefers-reduced-motion` collapses CSS animations and transitions to near-zero.
The canvas day/night, traffic, water and confetti motion are not yet gated by
that preference.

## Architecture

`index.html` is a single strict-mode IIFE inside one `<script>` tag at the end
of the body. Its banner comments number the major sections:

1. **Helpers** — clamping, preferences (`hamlet.prefs.v1`), the inline `FR`
   dictionary and `tr()`/plural helpers, locale-aware money/percent formatting,
   cached color shading, seeded PRNG (`mulberry32`), coordinate hashes
   (`hash2` / `hash3`), largest-remainder apportionment.
2. **Game data** — tool definitions and inline SVG icons, zone caps/names,
   milestone tiers, months, season keys, terrain colors, seasonal ground /
   foliage palettes, weather presets and season weights, and building/car
   palettes, with language-aware getters for displayed names.
3. **State and world generation** — 22 × 22 tiles, seeded coastline, BFS water
   distances, decoration scatter, starter town, `resetGame(seed)`, the derived
   cosmetic `env` (season/weather/cloud/rain/snow/fog/wetness/snow cover) with
   `weatherKindFor`/`updateEnvironment`, and the versioned city-save
   validator/serializer, loader, delete helpers and startup resume prompt.
4. **Economy and simulation** — land value, stats, occupancy, growth/upgrades,
   budget, month settlement, tier milestones, advisor, auto-news, cars.
5. **Camera and drawing utilities** — world/screen transforms, ISO inverse,
   primitives, seasonal ground/nature palettes, road rendering (slate asphalt,
   pale sidewalks, white markings, zebra crossings, wet/snow overlays), snow
   drifts, trees, smoke, cylinders.
6. **Building geometry and architecture** — windows, doors, awnings, balconies,
   chimneys, roof signs, beacons; houses, apartments, shops, offices, towers,
   factories.
7. **Industry, parks, lamps and traffic** — park variants, lamp posts, smoke
   stacks, silos, vehicle spawning/routing/hulls.
8. **Scene rendering** — backdrop sky/stars/cloud sprite, weather sky wash/veil/particles,
   night sky, slab shadow and earth sides, ground pass, sorted structure/traffic
   pass, dusk and night overlays, light pass, selection/hover previews, floaters
   and confetti.
9. **HUD, tools and input glue** — DOM cache, toolbar, stat/demand/tier syncing,
   ticker, toasts, hover pill, tool validation/application (`canApply`,
   `applyTool`), inspector, modals, camera controls, Pointer Events, pinch,
   keyboard, main loop, init.
10. **Debug API** — `window.Hamlet`, including language and audio test hooks.
11. **Audio, localization & preferences** (section 15) — lazy Web Audio graph,
    look-ahead cozy music sequencer, throttled SFX synths, mute/volume/settings
    handling, visibility suspend, static-DOM translation, live language
    re-rendering and `localStorage` preferences.

### Rendering pipeline (Canvas 2D only)

- One full-viewport `<canvas id="game">` with a backing store sized
  `round(innerWidth × dpr) × round(innerHeight × dpr)`, `dpr = min(devicePixelRatio, 2)`,
  drawn in CSS-pixel coordinates under a base DPR transform. All HUD, panels,
  modals and toasts are DOM elements layered above it.
- Projection: tile centre `x = (gx − gy) × 32`, `y = (gx + gy + 1) × 16`. The
  inverse maps a world point back through `u = x/32`, `v = y/16 − 1`,
  `gx = round((u + v)/2)`, `gy = round((v − u)/2)`. (`round`, not `floor`: tile
  centres sit on integers.)
- Each frame: clear → optional night/dusk sky backdrop → weather sky wash and
  baked-soft cloud sprite/stars → camera transform → slab shadow/sides →
  back-to-front ground, water, road and zone pass → snow drifts → depth-sorted
  pass of buildings, parks, decorations, lamps and vehicles → screen-space
  dusk/night overlays → weather veil → lighting pass (re-fill lit window
  polygons, then additive `screen` glow gradients for lamps, spill light,
  headlights and beacons) → rain/snow/fog particles → selected tile and tool
  hover preview → floating cost and upgrade labels → confetti.
- Depth for tile contents is `x + y + 1`; decorations add their local offset;
  vehicles use continuous `px + py` so they interleave correctly with buildings.
- Map slab has a 17-unit soil edge and a per-frame blurred drop shadow; water,
  shore foam, cloud drift, roof smoke, tree sway, weather transitions and
  particles are time-driven. Weather particles are stateless hashed loops with
  capped counts (~150 rain, ~120 snow, 4 fog bands) and no particle arrays.
- Render is `requestAnimationFrame`-driven; frame `dt` is capped at 0.05 s. The
  simulation advances by whole days with up to four catch-up steps per frame.
  No adaptive quality or performance governor exists.

### Determinism and seeds

- The default map uses `INITIAL_SEED = 20260421`, which deterministically fixes
  the shoreline, water distances, tree/flower placement, starter building seeds
  and therefore palette/variant choices and window lighting.
- **New** generates a random seed and rebuilds the world and starter town.
  Simulation day rolls for growth/upgrades and window lighting are hash-based;
  vehicle spawning/routing, park variants, free-tree bulldozing and new-city
  seeds use `Math.random`. Seasonal palettes and the five-day weather schedule
  are also pure functions of saved seed/calendar (`hash3`, no `Math.random`),
  so a saved town reloads with the same season and weather and never consumes
  RNG state used by simulation or traffic.
- Persistence is explicit and local: interface preferences are stored under
  `localStorage['hamlet.prefs.v1']`, and at most one manually saved city is
  stored under `localStorage['hamlet.save.v1']`. A save captures tile
  decorations/development plus simulation state; static terrain is regenerated
  from each tile's saved ground/tone/seed fields and all derived values are
  recomputed on load. Audio and economy remain deterministic and unaffected by
  sound settings. Nothing is sent over the network; clearing browser storage or
  using another browser/device starts without a save.

## Debug and test hook

`window.Hamlet` is exposed after load for browser checks and the curious.

| Member | Kind | Meaning |
| --- | --- | --- |
| `state` | live object | Full game state (`money`, `taxRate`, `speed`, `paused`, `day`, `month`, `year`, `dayCount`, `tool`, `stats`, `tierIndex`, `history`, `flags`, …) |
| `tiles` | live array | 484 tile objects (`x`, `y`, `ground`, `deco` decoration list, `dev`, `lv`, `poll`, `wdist`, `seed`, …) |
| `cars` | live array | Current vehicle records |
| `camera` | live object | `{ x, y, zoom, fitZoom, target, userMoved }` |
| `layout` | live object | `{ ax, ay, availW, availH, left, right, top, bottom }` safe-area anchors |
| `modalMode` | getter | `null`, `'resume'`, `'budget'`, `'help'`, `'options'` or `'newcity'` |
| `TOOLS`, `ZONES`, `TIERS`, `DAY_SECONDS` | constants | Definitions used by the game; displayed names follow the current language |
| `setTool(id, silent?)` | method | Select a tool (`inspect`, `road`, `R`, `C`, `I`, `park`, `bulldoze`) |
| `canApply(tool, x, y)` | method | Returns `{ ok, cost, reason? }` for a tile |
| `applyTool(tool, x, y)` | method | Validate, charge and apply a tool to one tile; returns boolean |
| `simulateDay()` / `simulateDays(n)` | methods | Advance the simulation synchronously (useful for deterministic growth checks) |
| `recomputeStats()`, `updateLandValues()`, `updateOccupancy()`, `syncHUD(force?)` | methods | Recompute derived state / refresh HUD |
| `fitView(animate)`, `recenterView()`, `zoomStep(factor)` | methods | Camera controls |
| `resetGame(seed)` | method | Rebuild the world and starter town with a seed; resets HUD/camera/modal |
| `startNewCity()` | method | Same as confirming New with a random seed (plus welcome toast); leaves the saved city untouched |
| `openBudgetModal()`, `openHelpModal()`, `openOptionsModal()`, `openNewCityModal()`, `openResumeModal()`, `closeModal()` | methods | Open/close panels; modals pause simulation while open. `openResumeModal()` opens the startup saved-city choice when a valid save exists and returns a boolean |
| `saveGame()` | method | Validate/serialize the current town into `hamlet.save.v1`; bypasses the Options button, returns boolean, and updates/informs the UI |
| `loadGame()` | method | Validate and load the saved city, replacing the current town without a confirmation prompt; returns boolean and leaves state untouched on failure |
| `deleteSavedGame()` | method | Remove the saved city without confirmation; current town unchanged; returns boolean |
| `getSaveInfo()` | method | Return `{savedAt, day, month, year, pop, money}` for a valid save, otherwise `null` |
| `showInspector(x, y)`, `hideInspector()` | methods | Open/close the inspector |
| `setSpeed(1..3)`, `togglePause()` | methods | Time controls (same as top-bar buttons) |
| `toggleFullscreen()`, `isFullscreen()`, `isFullscreenSupported()` | methods | Enter/leave browser fullscreen (same as the top-bar button), query the active state, or test API support; `toggleFullscreen()` returns boolean and swallows browser rejections |
| `setSkyPhase(p)`, `setMoney(v)` | methods | Debug helpers to set the ambient day/night phase or treasury |
| `getEnvironment()` | method | Return derived cosmetic environment `{season, weather, override, cloud, rain, snow, fog, wet, snowCover}` |
| `setWeather(kind)` | method | Debug override for `'clear'`, `'cloudy'`, `'rain'`, `'snow'`, `'fog'` or `'auto'`; snaps the smoothed values and returns boolean; resets on `resetGame`/`loadGame` |
| `setLanguage(lang)`, `getLanguage()` | methods | Switch/query the UI language (`'en'` or `'fr'`); saves preferences and re-renders live |
| `getPreferences()`, `setAudioPrefs(partial)` | methods | Inspect `{lang, musicOn, sfxOn, musicVol, sfxVol, muted}` or update audio fields (`musicOn`, `sfxOn`, `musicVol`, `sfxVol`, `muted`); saves and applies live |
| `getAudioState()` | method | Audio snapshot: `{supported, unlocked, contextState, playingMusic, barIndex, musicOn, sfxOn, musicVol, sfxVol, muted, rms, peak}` |
| `playSfx(name)` | method | Trigger a synthesized effect (`click`, `open`, `close`, `road`, `zone`, `park`, `bulldoze`, `invalid`, `upgrade`, `tier`, `ledger`, `newcity`); returns boolean |

> [!NOTE]
> `simulateDays`, `applyTool`, `setMoney`, `resetGame`, `setLanguage`,
> `setAudioPrefs`, `saveGame`, `loadGame`, `deleteSavedGame`, `setWeather`,
> `toggleFullscreen`, `playSfx` and the camera getter mutate live state, storage,
> preferences or browser presentation; this is a debug surface, not a security
> boundary. See
> [PROMPT.md](PROMPT.md) for the full self-contained build specification and
> [AGENTS.md](AGENTS.md) for maintenance invariants and browser checks.

## Verification notes

Latest full pass on **2026-12-26** in real **Windows Chrome 159.0.8154.108**
through the global `chrome-devtools` MCP bridge (preflight passed), serving
`python3 -m http.server 8123`: 1442 × 902 CSS at DPR 1.25 for desktop and
390 × 844 DPR 2 (`mobile, touch`) emulation. No console messages or errors were
emitted; the only network request was the HTML document.

- **Mobile polish (2026-12-26):** emulated phone layouts were re-measured in
  real Windows Chrome. At 390 × 844 DPR 2 (`mobile, touch`, French) the fit-view
  zoom is **0.250** (was 0.32) and the map spans **x = 12–378** (was clipped
  ~30 px per side), with the safe area `left/right 12`, `top 156`,
  `bottom 637.9`, `availW 366`, `availH 481.9` and map span y ≈ 285–509. The
  bottom toolbar (296.6 × 48.6, y 725.4–774) and the 91.6 × 71.1 demand card
  (x 290.8–382.4, y 647.9–719) are on separate rows with a **6.4 px** gap and no
  overlap; the 47.6 × 47.6 recenter panel sits at y 594.4–642 (5.9 px above the
  demand card), with `#zoomIn`/`#zoomOut` hidden. The top bar stayed 138 px /
  three rows with no child overlap (six-button action row 229.6 px wide), toasts
  stayed at 158 px, and document width stayed 390. Opening the inspector on a
  tapped Cottages tile put the bottom sheet at bottom 642 (5.9 px above the
  demand card) and faded the recenter panel to `opacity: 0` /
  `pointer-events: none`. Smaller and boundary viewports: 360 × 740 →
  fitZoom 0.2295; 320 × 640 → 0.2022 (demand no longer stretched by the old
  `max-height: 650` rule, now scoped to ≥ 761 px); 420 × 844 → 0.2705 with the
  stacked dock; 421/422 × 844 → 0.2719 side-by-side with a 17.4 px gap;
  740 × 360 landscape → 0.1112 and 568 × 320 → 0.0588 with the map inside the
  safe strip; 390 × 480 inspector opened at top 156 with internal scroll; short
  landscape inspectors at 740 × 360 and 568 × 320 cleared the top bar and
  scrolled internally. `resize`/`recenter` at mobile size refit correctly; `F`
  desktop fit was untouched (**0.8236** at 1442 × 902 DPR 1.25, **0.8210** at
  1302, **0.8060** at 1280; desktop 1440 × 640 still shifted demand to left 78).
  Switching `fr → en → fr` on mobile left every rect unchanged. No console
  messages or errors.
- **Fullscreen button (issue #3, 2026-12-26):** the top-bar button beside mute
  reported `isFullscreenSupported() === true`, `title`/`aria-label`
  `Enter fullscreen`, `aria-pressed="false"`, and showed the enter icon (exit
  icon hidden). A real click on the foreground Windows Chrome window entered
  fullscreen on `<html>`: `isFullscreen()` became true, the button gained
  `.is-fullscreen`, `aria-pressed="true"`, `Exit fullscreen` labels and the
  inward icon; clicking again restored the normal view. In French the labels
  were `Passer en plein écran` / `Quitter le plein écran` both on load and when
  switching language live while fullscreen. A simulated unsupported browser
  (fullscreen flags off, request methods removed) hid the button (`hidden`,
  `display:none`, width 0) and made `toggleFullscreen()` return false; a
  rejected request (unfocused window) left state untouched with no console
  error. Desktop top bars at 1442, 1302 and 1280 CSS px had no child overlap or
  overflow (at 1280 all action labels were icon-only); the 390 × 844 French
  mobile top bar stayed 138 px / three rows with a 229.6 px six-button action
  row. Baseline stats and both fixtures were unchanged, Options with a save
  still measured 346 × 808, and only the HTML document was requested.
- **Audio unlock and music:** before any user gesture `getAudioState()` reported
  `contextState: "none"`, `unlocked: false`, `playingMusic: false`. After a real
  window click on **Options**, the context was `running`, unlocked true and the
  music scheduler was advancing bars; analyser readings after settling were
  RMS ≈ 0.033–0.055 and peak ≈ 0.057–0.154 (default music 55%, master unmuted).
  Simulated `visibilitychange` hid the tab → context `suspended`, scheduler
  stopped; visible again → `running` and scheduler resumed. Rechecked after the
  save feature on an English saved city: the resume prompt showed no
  `AudioContext` before interaction; a trusted `Enter` on the auto-focused
  Continue button unlocked audio (`running`, `playingMusic: true`, barIndex 2,
  RMS 0.057, peak 0.120) and loaded the saved town.
- **SFX and mute:** with music off, ten tested synthesized effects
  (`click`, `road`, `zone`, `park`, `bulldoze`, `invalid`, `upgrade`, `tier`,
  `ledger`, `newcity`) played successfully; peak levels were **0.051–0.109**
  and RMS **0.015–0.041**, with no clipping. Real `M` key presses toggled mute:
  muted gave `playingMusic: false`, RMS/peak 0, quick-mute `aria-pressed="true"`
  and label `Rétablir le son (M)`; unmuting resumed music (RMS ~0.057, peak
  ~0.150). Options toggles and sliders update `prefs` and
  `localStorage['hamlet.prefs.v1']`; with no city save, reloading restored
  saved language/audio preferences while the city reset (110 pop, $10,000,
  Mar 1 · Year 1). With a save present, prefs remain separate and the resume
  prompt is shown instead.
- **French localization:** a French browser locale auto-selected `fr`;
  `document.documentElement.lang` was `fr`, title `Hamlet — Un petit
  constructeur de ville`, HUD showed `10 000 $`, `70 %`, `1 mars · An 1`,
  `Bourgade`, `Suivant : Village à 160 habitants` and `Le Héraut d’Hamlet`.
  Switching `fr → en → fr` live and from inside the open Options, Help, Budget
  and New City modals updated every surface with **zero unreplaced `{placeholder}`
  tokens**, and French tooltips, inspector rows, hover pills, toasts, news
  items and validation reasons were verified. English formatting stayed
  `$10,000`, `70%`, `Mar 1 · Year 1`. In the save pass, the French resume
  prompt, Options Saved city box, save notice and load/delete confirmations were
  checked for the same zero-placeholder/no-English-leak result; switching
  language while a load confirmation was open kept the confirmation and
  translated it live, and cancelling returned focus to Load saved city.
- **Fixtures unchanged under both locales:** baseline 110 pop / 60–64 jobs /
  70% happy / demand 31-80-43 / 11 cars / $10,000; untouched starter after
  `simulateDays(30)` → caps 130-48-40, pop 116, jobs 63 / 88, happy 70%,
  demand 46-71-49, money $10,422.24, ledger [422]; painted expansion after 30
  days → 42 buildings, pop 210, jobs 115 / 170, caps 244-98-72, happy 67%,
  demand 46-100-63, tier 2, money $10,837, ledgers [817]; after 90 days → 49
  buildings, pop 304, jobs 167 / 204, caps 304-132-72, happy 65%, demand
  40-100-94, tier 2, money $13,288, ledgers [1251, 1200, 817].
- **Touch inspect/pinch regression (issue #1, re-run 2026-12-26):** synthetic
  touch `PointerEvent`s over the starter Cottages tile in Inspect mode left the
  inspector hidden after the first `pointerdown`; a second touch moved from
  pinch start zoom **0.824 → 1.647** at 1442 × 902 desktop and **0.250 → 0.500**
  at 390 × 844 mobile, with the inspector hidden throughout and after both
  releases. The mobile recenter button returned zoom to **0.250**; a single tap
  then opened Cottages, a 16 px drag and `pointercancel` opened nothing and
  desktop mouse `pointerdown` still opened immediately. A touch build-tool drag
  on two adjacent valid tiles still painted both roads for **$40**. No console
  messages or errors.
- **Manual save and startup resume (added in the 2026-12-26 save pass):**
  - Saved an extended paused town (extra roads/zones/park, 30 days simulated,
    13% tax, speed 2): `hamlet.save.v1` was **44,645 bytes** and showed
    April 1 · Year 1, population 121, treasury $25,307, 1 ledger. After resetting
    and mutating the live town, `loadGame()` restored every captured state field
    (money $25,307.37, tax 13, speed 2, paused, calendar, dayCount, tier, flags,
    counters, history), recomputed stats and canonical tiles including building
    level/fill/seed/upgraded and born fields. Occupancy was preserved,
    `checkMilestones(true)` awarded nothing, 11 cars respawned, tool returned to
    Inspect, and the welcome-back news line plus toast appeared. Derived building
    `x/y/noRoad` were present only on the live loaded dev objects, not in the
    payload.
  - **Exact continuation:** loading the checkpoint and simulating 30 days
    produced identical state, stats, tiles, money and history to continuing
    uninterrupted for 30 days — both **$26,177.60**, dayCount **60**, pop
    **147**, 2 ledgers, tier 1 (Settlement).
  - **Persistence/UI flow:** a fresh load with no save had no prompt and only
    `hamlet.prefs.v1`. Save from Options updated the box in place, preserved
    focus on Save, and wrote only the separate save key. Reload opened the
    focus-on-Continue resume prompt; backdrop click and `Esc` did nothing. Start
    fresh and New City both left the save summary/timestamp unchanged. Options
    Load showed its inline confirmation (Cancel returned focus, confirming
    replaced the town and closed Options); Delete asked first, removed only the
    slot and showed its notice while the current town stayed live.
  - **Validation and storage failures:** eight malformed variants (invalid JSON,
    version 2, 483 tiles, road on water, building fill above cap, unknown
    decoration, non-numeric money, invalid history month) all returned
    `getSaveInfo() === null` / `loadGame() === false` and left the live town
    untouched. Forced `setItem`, `getItem` and `removeItem` failures produced
    localized error notices, preserved the existing save bytes and left the
    current town intact. No console messages or errors were emitted.
- **Mobile 390 × 844 (French):** the six-button action row (Budget, mute,
  fullscreen, Help, Options, New) makes the wrapping top bar 138 px tall (three
  rows: brand/time, actions, stats) with no overlapping children (action row
  229.6 px wide); `computeLayout()` placed toasts at 158 px below it. The
  resume prompt (settled) measured **346 × 417 px** and fit without scrolling.
  The Options modal with the Saved city box measured **346 × 808 px** inside the
  390 × 844 viewport, with 878 px of content in an 806 px client area (~72 px
  internal scroll); after scrolling, Back to the city was fully visible, all
  controls were reachable, and document width stayed 390. The fit-view cropping
  and Demand/toolbar overlap measured earlier in this pass were fixed by the
  mobile polish entry above (fit 0.250, map x = 12–378, demand stacked above
  the toolbar).
- **README captures:** five 1440 × 900 CSS captures (measured 1442 × 902 CSS,
  1803 × 1127 WebP) from the shipped page were refreshed with the new
  fullscreen top-bar button and
  inspected: `hero-day.webp`, `night.webp`, `budget.webp` and `inspector.webp`
  over the deterministic 120-day demo town (418 citizens, 229 / 306 jobs, 62%
  happiness, $15,030, Town, tier 3, 67 buildings, four monthly ledgers), plus
  `french.webp` showing the French Options panel with the Saved city summary
  (Population 418 · Trésorerie 15 030 $). The demo town was extended through
  `window.Hamlet`, saved, reloaded and continued (welcome-back ticker), with
  clear weather and deep night (`setSkyPhase(0.8)`) for the night capture.

Checked on **2026-12-21** in real **Windows Chrome 159.0.8154.59** through the
global `chrome-devtools` MCP bridge (preflight passed), serving this folder with
`python3 -m http.server 8123`. No console messages or errors were emitted.

- **Fresh load** (viewport 2048 × 962, DPR 1.25): title `Hamlet — A Tiny City
  Builder`; API present; seed 20260421; fit zoom 0.8894. Initial HUD stats:
  treasury $10,000, citizens 110, jobs 60 / 64, happiness 70%, demand 31 / 80 /
  43, 18 streets, 2 parks, 23 buildings, 11 cars. Ticker reads the welcome line.
- **Rename re-check** (2026-12-26, Windows Chrome 159.0.8154.108, 1026 × 772,
  DPR 1.25): fresh load confirms title `Hamlet — A Tiny City Builder`, H1
  `Hamlet`, ticker badge `Hamlet Herald`, Help title `How to grow Hamlet`,
  `window.Hamlet` present (no `window.Pocketburg`), starter tier `Settlement`
  (`tierIndex` 1), and baseline stats unchanged (110 pop, 60 / 64 jobs, 70%
  happy, demand 31 / 80 / 43, 18 streets, 2 parks, 23 buildings, 11 cars). No
  console messages or errors.
- **Seasons and weather (2026-12-26, Windows Chrome 159.0.8154.108):** seed
  20260421 on Mar 1 Year 1 derives `spring` / `clear` (`cloud 0.08`, all other
  env values 0) with baseline stats unchanged. `setWeather('rain' | 'snow' |
  'fog' | 'cloudy' | 'clear')` snapped presets and rejected an invalid kind;
  clear/wet/snow/drift/roof/tree overlays and particles were inspected at fit,
  zoomed day, and deep-night zoom. A 270-day run stepped spring → summer →
  autumn → winter with deterministic `weatherKindFor` results (including snow
  in winter); save→load after 95 days restored the same `summer` / `clear`
  environment, and `hamlet.save.v1` contained no weather/season fields. The
  baseline and 30-day fixture (116 pop, 63/88 jobs, 5 upgrades, $10,422.24,
  caps 130/48/40) remained unchanged; the 390 × 844 rain/mobile check and all
  screenshots produced no console messages or errors.
- **Road styling (issue #2, 2026-12-26, Windows Chrome 159.0.8154.108):**
  `drawRoad` was inspected at fit zoom, 2.4×, 4.2× and 5.6× in daylight and deep
  night, plus a synthetic layout with straight, curved, T/cross-junction and
  isolated street tiles. Open edges show pale concrete sidewalks with curb
  shading and paving joints, connected lanes carry white edge lines and dashed
  white centre lines, approaches to 3/4-way junctions show five-bar zebra
  crossings, junctions omit centre dashes, and isolated tiles show a small
  white centre diamond. Starter baseline stats and the 30-day fixture (116 pop,
  63/88 jobs, 5 upgrades, $10,422.24, caps 130/48/40) were unchanged; no
  console messages or errors.
- **Budget:** modal opened successfully with revenue +$528 (R $317, C $95,
  I $117), expenses −$133 (streets $32, parks $20, services $81), balance
  +$395 / month and "Next ledger in 30 days". Moving the slider to 13% changed
  happiness to 62%, demand to 27 / 77 / 41, and the projected balance to
  +$630 / month with the "steep" hint; returning the slider restored 9%.
- **Pointer flow:** after pressing the Road toolbar button, synthetic
  PointerEvents dragged from tile (5,11) to (2,11), spending $80 and creating
  4 road tiles. Pressing `3` and dragging (4,10) → (2,10) spent $30 and created
  3 Residential zones with 0 waiting parcels. `1` + click on (8,10) opened the
  inspector for "Cottages" (Land value 67 / 100, Connected, city tax ~$17 /
  month); `7` + click cleared a zoned tile for $4.
- **Growth fixture:** reset, then 11 extra road tiles and 14 R + 8 C + 4 I zones
  ($480) via `Hamlet.applyTool`; after `simulateDays(30)` → 42 buildings,
  pop 210, jobs 115 / 170, happiness 67%, money $10,837, tier Village, ledger
  [817]. After 60 more days → 49 buildings, pop 304, jobs 167 / 204, happiness
  65%, money $13,288, tier Village, ledgers [1251, 1200, 817]. This confirms
  growth, staffing, upgrades, budget settlement and the tier grant path.
- **Visual checks:** desktop screenshots inspected for the starter town at fit
  zoom, zoomed daytime town, dusk/night lighting with stars and lit windows,
  Budget modal, handbook modal, hover pill/tool preview, inspector card and the
  night sky. No blank canvases or layout collisions were seen on desktop.
- **Mobile emulation:** 390 × 844 at DPR 2 (`mobile, touch`) loads without
  console errors and applies the ≤760 px rules (wrapped top bar, bottom toolbar,
  compact demand card stacked above the toolbar at ≤420 px, recenter-only zoom
  panel, 2-line ticker, dock-aware fit view).
  Known issues measured there are listed below.

**Not verified:** human listening on speakers/headphones, physical touch
devices, screen-reader traversal, frame-rate / long-session performance
profiling, or browsers other than Chrome.

## Known limitations

- **Phone portrait is supported in emulation, not yet on physical devices.**
  At 390 × 844 the map now fits the viewport at **0.250** zoom (x = 12–378,
  clear of the top bar and bottom dock), the compact Demand card stacks above
  the toolbar (≤ 420 px, no overlap), the recenter button sits above the dock,
  and the inspector fits above it while fading the recenter button out. Smaller
  portrait and short landscape viewports fit too in emulation (360 × 740,
  320 × 640, 740 × 360, 568 × 320), though very short landscape windows shrink
  the fitted map to a tiny plan until pinched and the inspector relies on
  internal scrolling. The six action buttons still wrap the top bar to three
  rows (138 px) at 390 px, so portrait phones have less map height; the
  `prefers-reduced-motion` preference still does not gate canvas ambience. Real
  devices (notches/safe-area insets, touch hardware, iOS/Android browsers)
  remain unverified.
- **Phone landscape density.** The ≤760 px rules treat narrow landscape phones
  (e.g. 740 × 360) as mobile: the top bar, bottom dock and ticker leave a short
  vertical strip, so the whole map fits at 0.1112 (and 0.0588 at 568 × 320)
  until pinched. Rotate to portrait or pinch-zoom for comfortable touch
  targets.
- **Fullscreen depends on the browser.** The top-bar button uses the browser
  Fullscreen API (standard with a WebKit-prefixed fallback) and hides itself
  when the API is unavailable; browser or OS fullscreen policies (kiosk mode,
  embedded frames, some mobile browsers) may refuse the request, in which case
  the game stays in its current view without errors.
- **Manual single-slot save only.** One city can be stored per browser profile
  in `localStorage['hamlet.save.v1']`; there is no autosave, named slot,
  export/import, cloud sync or undo history. Clearing site data removes it.
  **Start fresh** and **New** never erase the slot, so a later visit still
  offers the previously saved town until it is overwritten or deleted. Loading
  replaces the current unsaved town after confirmation.
- **One-tile brush only.** There are no drag-rectangle fills or multi-tile
  brushes; changing zone type requires painting over an undeveloped parcel or
  bulldozing it.
- **Procedural audio only.** Music and SFX are synthesized live with Web Audio;
  there are no audio files and no mixer beyond per-channel enable/volume and
  mute-all. Audio starts after the first user gesture and suspends in hidden
  tabs. Signal levels were checked programmatically (no clipping); subjective
  mix, timbre and loudness have not been human-listened on physical speakers or
  phones, and browsers without Web Audio stay silent.
- **Two languages.** English and French (`fr-FR`) are bundled; adding another
  language requires extending the inline dictionary and locale formatting. The
  repository docs stay English apart from the French screenshot.
- **Weather is cosmetic and silent.** Seasons and clear/cloudy/rain/snow/fog
  weather change rendering only (palettes, snow/wet overlays, particles, sky
  dimming); they do not affect growth, demand, happiness, budget or audio, and
  `prefers-reduced-motion` does not gate their canvas animation. Weather never
  enters the save format and is derived from the saved seed and calendar.
- **No performance telemetry or adaptive quality.** The slab drop shadow uses a
  per-frame `ctx.filter = 'blur(16px)'` pass; it looked fine in Chrome desktop
  checks but has not been profiled on low-end hardware or high-DPR screens.
  `prefers-reduced-motion` only disables CSS animations, not canvas ambience
  or weather particles.
- **No security or anti-cheat boundary.** `window.Hamlet` exposes live
  objects and mutation helpers for debugging; single-player only.
- **Total conversion on New.** The New City confirmation replaces the current
  game immediately and does not offer to save it first; only an existing saved
  city in Options survives unchanged.

## License

MIT — see [`LICENSE`](LICENSE). Copyright (c) 2026 niuqsoj.
