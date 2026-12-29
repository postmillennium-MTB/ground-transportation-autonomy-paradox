# The Rail Automation Paradox
### *Why a robotaxi will drive you across a city while the train still needs a human*

**Author:** Jon (redfoxrun / PostMillennium Renaissance MTB)
**Live:** [postmillenniumrenaissance.com/autonomy-paradox](https://www.postmillenniumrenaissance.com/autonomy-paradox/)
**File:** `index.html` — single self-contained HTML file, no build step, no dependencies beyond Google Fonts
**Lines:** ~3,350
**Working on the code?** Read [`CLAUDE.md`](CLAUDE.md) first — file layout, what is and isn't data-driven, how to test, known gaps.

---

## What This Is

An interactive data visualization exploring the counterintuitive gap between autonomous car technology and rail automation in the United States — and why the "simpler" problem (trains on fixed rails) has fallen further behind than the "harder" one (cars in chaotic traffic).

Built for two audiences simultaneously:
- **Technical readers** (MTB engineering audience, Pinkbike) who will scrutinize the methodology and want honest confidence tiers
- **Municipal/civic stakeholders** (Castle Rock Town Council, transit advocates) who need accessible, persuasive arguments

The central thesis: the US gap is not a technology limitation. BART was built driverless-capable in 1972. The bottleneck is **Section 13(c)** of the Federal Transit Act — a labor protection clause that makes removing rail jobs from federally funded projects legally very difficult. Automation happens precisely where that clause doesn't apply.

---

## Header

Under the headline sits a flat, geometric **locomotive side profile** painted in the active theme's livery. Switching themes repaints it (Amtrak silver with a red/white/blue band, BNSF orange and black, CN red, Union Pacific armour yellow). It's decorative, with simplified color blocks and no logos or lettering.

## Tabs

### 01 · The Paradox
The core argument. Two verdict panels establish the inversion immediately: ~500k driverless car rides per week (Waymo) vs. ~0% of US trains running without a human. Includes:
- **Automation ladder** — six US train modes (automated guideway, light rail, subway, commuter, Amtrak, Class I freight) plotted on the GoA 0–4 scale with animated bars
- **Today vs. technically possible toggle** — striped "could reach" ghost bars extend each mode to its realistic ceiling, making the deployment gap visible at a glance. The subway bar extending to 100% GoA4 (tech has existed since 1972, barely deployed today) is the key visual argument
- **8-bit train sprites** — each mode row carries a small pixel train: a lit amber cab with a driver where a human is aboard, a dark empty cab for GoA 4. The Amtrak and freight sprites wear the active livery's colors
- **Expandable mode rows** — tap any mode for the real story: what automation it has, why the human is still there, and a color-coded tag (green = the exception, amber = technical limit, red = legal barrier)
- **Crew-dot tooltips** — hover/tap the ● markers for the specific reason the human's legally required at each point on the ladder
- **Why it's stuck** — Section 13(c) explainer, BART/DC Metro history, and why cars leapt ahead (no labor protection equivalent, no legacy workforce, deep capital)
- **Dispatch board** — an animated signal-panel track diagram: a green driverless train circles a sealed guideway loop with no crossings, while a red crewed train runs an open mainline past three road crossings. The closed-vs-open argument as one moving picture. It stays dark in every theme, like real panel hardware, animates only while on screen, and holds still under reduced motion
- **Kicker, live counter and share button** — "BART could drive itself in 1972", a running count of days since BART opened (Sept 11, 1972), and a "Share this stat" button that uses the phone's share sheet or copies the text
- **One-time ladder demo** — the first time the ladder scrolls into view, the toggle flips to "possible" and back on its own so nobody misses the gap (skipped if you've already touched the toggle or prefer reduced motion)
- **Timeline strip** — 1972 (BART opens driverless-ready), 1985 (Vancouver SkyTrain), 2023 (Honolulu Skyline), 2025 (first crewless freight pilot)
- **Quiz: which is harder to automate?** — five real-world scenarios (a child chasing a ball, a stalled truck at a crossing, and so on); pick car or train, get the explanation and a running score. The misses carry the argument: trains really are easier on navigation and closed guideways, and harder on stopping distance and grade crossings

### 02 · What Is GoA?
Plain-language explainer of the international Grades of Automation standard (IEC 62290-1 / UITP).

- **Interactive GoA selector** — buttons GoA 0–4 highlight the matching column in the responsibility matrix and scroll to the matching card below, dimming everything else. Lets a non-expert walk up the ladder and watch the human's jobs hand off to the system one at a time
- **Responsibility matrix** — five rows, five columns. Who owns: setting the train in motion, stopping it, closing doors, handling disruption — and the critical fifth row: *Can the system override a human mistake?* GoA 0 gets a dark crimson "No" (no ATP, nothing intervenes if the driver misses a signal). GoA 1–4 all get green "Yes" — this is the row that visually answers the "GoA 0 and GoA 1 look the same" question
- **Five plain-language cards** — color-graded red (GoA 0) to green (GoA 4), each with the operating mode name (STO / DTO / UTO), a plain description, and a US example

### 03 · USA vs. Canada vs. Switzerland
Three-country scorecard across six transport modes (automated metro/guideway, light rail/tram, urban subway, commuter/regional, intercity, freight).

- **Country selector** — clicking a country button (or the column header) highlights that country's column and dims the others to ~25% opacity
- **Canada as the perfect internal control** — Vancouver SkyTrain GoA4 since 1985 (80+ km, 427k daily rides) vs. Toronto TTC GoA1 throughout, because the Scarborough RT kept operators aboard by labor agreement in 1985. Same country, same decade, opposite outcomes. Clearest proof the constraint is institutional
- **Switzerland's whole-network approach** — SBB smartrail 4.0 targets GoA4 across the entire national network by 2027–2038, including mainline IC. No Section 13(c) equivalent, but facing the genuine engineering challenge of open mixed-traffic mainline track
- **Country deep-dive cards** — three cards with narrative text, flagged stats (80 km, 1985, 2031), and pull quotes

### 04 · By the Numbers
Three chart sections, all interactive.

**Section A — US transit operating cost donut**
Animated donut showing labor at 59% of US transit operating costs (APTA / FTA National Transit Database 2025). The largest slice dominates visually before a word is read. Callout: Paris cut costs 30% converting Metro Line 1 to GoA4; one study estimates 46% savings possible on US systems.

**Section B — Canada's internal divide**
Donut showing the 80/99 km split (SkyTrain GoA4 / TTC GoA1) across Canada's 179 km total rapid transit. The amber/red vs. green split makes the labor-agreement story immediate.

**Section C — 16-country urban metro comparison**
Stacked bar chart (and pie grid) comparing urban metro km by GoA across 16 countries. Urban metro only — no mainline, commuter, or freight — because that's the cleanest apples-to-apples comparison where the technology is proven and only deployment differs.

**View toggle:** ▬ Bars / ◉ Pies — switches between the stacked bar chart (best for seeing total network scale vs. GoA split) and a 16-card pie grid (best for at-a-glance pattern recognition). Both views respect all three sort modes.

**Sort buttons (work in both views):**
- `% GoA 4` — Saudi Arabia and UAE lead (100% GoA4 greenfield builds), USA and Switzerland near the bottom
- `Total km` — China leads at ~10,976 km with a barely-visible green sliver; shows deployment gap at scale
- `Country` — alphabetical for direct lookup

**The 16 countries:** Saudi Arabia, UAE, Qatar, Singapore, Denmark, Australia, Canada, France, Germany, Japan, UK, Spain, USA, Mexico, China, Switzerland

### 05 · US Metro Spotlight
Six expandable system cards showing automation grade and percentage across major US systems, with animated progress bars and three verified facts per system on expansion. Cards auto-collapse when another is opened.

| System | GoA Today | Key fact |
|--------|-----------|----------|
| NYC Subway | ~15% GoA2 (CBTC), ~85% GoA1 | Fixed-block signals from the same era as the 1904 opening still run 85% of the system |
| DC Metro (WMATA) | 100% GoA2 | Built for ATO in the 1970s; ran manual for 15 years after 2009 crash; ATO restored system-wide June 2025 |
| Chicago 'L' | 100% GoA1 | Largest US rapid transit with zero CBTC deployment; no program funded or contracted |
| BART (SF) | ~5% GoA2 live, ~95% GoA1 | Built ATO-capable 1972; $798M Hitachi CBTC contract underway; GoA2 full rollout targets 2030–32 |
| Boston MBTA | PTC 100% (GoA1), subway GoA1 | PTC complete across all 12 commuter rail lines January 2025; no CBTC program |
| PATCO Speedline ★ | 100% GoA2 | **First ATO line ever built in the USA, opened February 1969** — 57+ years of continuous ATO, predates BART by three years |

### 06 · Build a line
A toy valley you build a railroad in. Lay track by dragging, add bridges, tunnels and stations, move or erase pieces, and click the track to add a train. Track dragged over the river becomes a bridge and through the peaks a tunnel on its own. The size slider makes the grid smaller or larger (8 to 28 cells wide).

The point is the verdict box beside the board. A line where track meets a road at grade (a level crossing) needs a driver, because cars and cows can wander onto the rails; a line with every road bridged over runs with nobody aboard. Bridge the last crossing and the trains get the day off, with confetti. The valley has cars that stop at the gates, cows that wander onto crossings, ducks, fireflies, a hot air balloon and a day-to-night cycle with lit windows and headlights.

Trains pull one to three coaches, with riders in the windows after a station stop. A **Missions** list hands out badges (lift a level crossing, give a driver the day off, toot three cows off a crossing, build a line 50 pieces long). The **Say hi** tool makes things talk when tapped: trains toot their name, cows moo and hop, houses wave, the mountains echo. A **Season** button cycles spring petals, summer, autumn leaves and winter snow. **Undo** takes back the last change, and **Sound** (off by default) adds little synthesized toots and moos.

There's a small adventure game in the valley too, in the spirit of the old point-and-click classics, with all-original characters. A **narrator box** under the board takes typed commands (LOOK, TALK TO WIZARD, USE WHISTLE, INVENTORY, HELP) and keeps a **score out of 100**. Fennimore the wizard has lost three **treasures** that twinkle somewhere in the valley: a golden whistle that makes every train toot, a star lantern that flips day and night, and a rainbow pebble. Grumbleknot the **troll** lives under your first bridge over the river and asks riddles. Put a station beside the **castle** to open the royal station. A friendly **dragon** naps on the mountain by day and flies at night. Return all three treasures and the wizard turns every train gold.

Every valley has a name, and every station gets its own town name that trains call out when they stop. A clock in the corner keeps the valley's time (type TIME to ask the narrator). **Speed** runs the valley fast or pauses it, and P does the same from the keyboard. Engines puff steam, fish leap from the river, and a flock of birds crosses the sky (bats after dark). **Postcard** saves a picture of your valley with a caption, and **Share link** copies a link that opens your exact valley (its size, season, track and trains) for anyone you send it to.

This rule is **Modeled**, not a law: real driverless lines also need fenced track, platform doors, signaling approval and labor agreements. The caption under the board says so.

---

## Theme Switcher

Four named color themes ("liveries," after railroad paint schemes), selectable via pill buttons at the top of every page. GoA chart colors (green/amber/red for GoA4/GoA2/GoA1) never change between themes — they carry semantic meaning that must remain consistent. Only UI chrome (tabs, headlines, active buttons, focus rings, borders) shifts with the theme.

| Theme | Background | Accent | Notes |
|-------|-----------|--------|-------|
| **Amtrak Phase III** | Dark charcoal steel (default) | Phase III blue `#3a7bd5` | Keeps the "dispatch board" dark aesthetic |
| **BNSF** | Deep cascade-green-tinted black | Heritage orange `#f47b20` | Warmest and most visually distinct dark theme |
| **CN** | White / light grey | CN noodle red `#b30f26` | Full light theme; print-friendly |
| **Union Pacific** | Harbor-mist grey | Armour yellow / gold `#8a6b00` | Full light theme, warmer accent than CN |

Your theme choice is remembered in the browser (`localStorage`) as a preference only; the page works the same with storage blocked. The hero headline uses Orbitron, a one-off sci-fi display face; every other heading stays on Saira Condensed.

Canvas charts (donuts, pie grid) redraw automatically on theme switch so donut holes and center labels match the active panel background color rather than showing as dark holes in a light theme.

---

## Confidence Tiers

Every data point is labeled honestly. This is non-negotiable for the engineering and civic audiences this tool targets.

| Tier | Label | Meaning |
|------|-------|---------|
| ✅ Verified | Badge in the theme's accent color | Directly stated in a named, dated source |
| 🟡 Modeled | Amber badge | My characterization of a range, category-level claim, or figure summed from multiple sources — not a single published number |

The distinction matters most in Tab 04 Section C: GoA4 km for deployed systems like Riyadh, Vancouver, Copenhagen, and Sydney are Verified. National totals for countries with many systems (China, Japan, UK, USA) are Modeled from summed line-length data.

---

## Data Sources

### Tab 01 — The Paradox
- Waymo driverless rides/fleet size: thedriverlessdigest.com, cnbc.com (Dec 2025), carboncredits.com
- Honolulu Skyline GoA4: hitachi.com, railwayage.com, masstransitmag.com
- Section 13(c) analysis, BART/WMATA design history: ifp.org — "Close America's Transit Automation Gap"
- Parallel Systems crewless pilot (Georgia): railwayage.com, FRA

### Tab 02 — What Is GoA?
- IEC 62290-1 / UITP grade definitions: railjournal.com, questglobal.com (IEC 62290-1 function allocation), rail-kn.com
- STO/DTO/UTO operating mode names: Wikipedia, en.wikipedia.org/wiki/Automatic_train_operation
- 70+ GoA4 metro lines worldwide, 1920s driverless history: railwaynews.net

### Tab 03 — World Comparison
- SkyTrain (80 km, GoA4, 1985): Wikipedia
- Toronto TTC (99.4 km, GoA1, union opposition): Wikipedia, Toronto Star
- Ontario Line GoA4 (~2031): metrolinx.com, toronto.ca
- Waldenburgerbahn GoA2 (Jan 2026): urban-transport-magazine.com, railwaypro.com
- SBB smartrail 4.0 (GoA4 target 2027–2038): railtech.com
- SBB no plans for driverless mainline: railjournal.com

### Tab 04 — By the Numbers
- US transit labor = 59% of operating costs: APTA via IFP.org analysis of FTA National Transit Database 2025
- Riyadh Metro 176 km GoA4: Gulf News, Guinness World Records 2025
- Dubai Metro+Tram 101 km GoA4: Railway Technology
- Copenhagen Metro 43 km GoA4: Wikipedia
- Sydney Metro 52 km GoA4: Wikipedia, Sydney Metro official
- Singapore NEL/DTL/TEL GoA4, NSL/EWL/CCL GoA2: Wikipedia, SGTrains
- France Lines 1,4,14 GoA4: Paris Metro Wikipedia, railwaypro.com
- Qatar (Doha Metro 76 km GoA4): Wikipedia, Doha Metro official
- Spain (Barcelona L9/L10 GoA4, Madrid Line 6 GoA4 upgrade): Barcelona Metro Wikipedia, railwaypro.com
- Mexico (Lines 1 & 12 CBTC GoA2): railway-technology.com (Dec 2025)
- China (~900 km GoA4 estimate): Shanghai Metro Wikipedia, Railway Gazette China metro report (Mar 2025), Grokipedia urban rail China
- Germany Nuremberg GoA4: Wikipedia

### Tab 05 — US Metro Spotlight
- NYC CBTC status: MTA capital plan documentation, Railway Age
- DC Metro ATO restoration timeline: WMATA press releases Dec 2024 – Jun 2025
- Chicago L Red/Purple modernization: CTA press release Jul 2025
- BART CBTC contract ($798M, Hitachi): BART press release 2020, railwayage.com
- Boston MBTA PTC completion: MBTA press release Jan 2025
- PATCO first ATO line in USA (Jan 1969): DRPA/PATCO official history, Wikipedia

---

## Technical Notes

### Deployment
Single self-contained HTML file. No npm, no build step, no server-side code. All CSS and JavaScript is inline. Google Fonts loads via `<link>` tags in `<head>` (not CSS `@import`, which delays the font by a round trip). Drop the file anywhere — GitHub Pages, a local server, a Pinkbike `[IFRAME]` embed — and it works; offline it falls back to system fonts.

GitHub Pages serves this repo at `postmillennium-mtb.github.io/ground-transportation-autonomy-paradox/`. The public address, [postmillenniumrenaissance.com/autonomy-paradox/](https://www.postmillenniumrenaissance.com/autonomy-paradox/), is a thin iframe wrapper in the [`pmr-website`](https://github.com/postmillennium-MTB/pmr-website) repo, so a merge here goes live there with no second change.

### Interactive features
- **6 tabs** with keyboard arrow navigation and ARIA roles
- **Expandable rows** (accordion) on the ladder and metro spotlight cards
- **Today/possible toggle** on the ladder — ghost bars animate to capability width
- **Crew-dot tooltips** on hover and tap (3.2s auto-dismiss on mobile)
- **GoA selector** on the reference tab (highlights matrix column + scrolls to card)
- **Country selector** on the world comparison tab
- **Sort buttons** (% GoA4 / Total km / Country) — work in both bar and pie view modes
- **Bar ↔ Pie view toggle** on the 16-country chart
- **Theme switcher** (4 named themes with live canvas redraws, choice remembered between visits)
- **Live day counter** since BART opened, and a **Share this stat** button (share sheet, or copy to clipboard)
- **Five-scenario quiz** with per-answer explanations and a running score
- **One-time auto demo** of the ladder toggle when it first scrolls into view
- **Track builder** (tab 6) — canvas toy valley; draw with mouse, touch or keyboard; grid size slider; coaches, missions, seasons, Say hi, undo, optional sound; a typed-command adventure with a score, treasures, a wizard, a troll, a castle and a dragon; town names, a clock, speed control, steam, wildlife, postcards and share links; day/night cycle; verdict on whether the line needs a driver
- **Train graphics** — livery locomotive in the header, 8-bit sprites on the ladder, animated dispatch board in "Why it's stuck"
- `prefers-reduced-motion` respected throughout — all animations skip or reduce when the OS setting is active

### CSS architecture
Color system built on CSS custom properties (`--steel`, `--steel-2`, `--accent`, `--accent-dk`, etc.) defined on `:root` and overridden per theme via `html[data-theme="..."]`. Chart-semantic colors (`--green`, `--amber`, `--red` for GoA4/GoA2/GoA1) are intentionally separated from the `--accent` variable so they never change between themes.

### Canvas charts
The three donut pies and the 16-country pie grid draw to `<canvas>` elements using the 2D Canvas API (no charting library). At draw-time, each function reads live CSS custom properties via `getComputedStyle(document.documentElement)` so donut holes, gaps, and center labels always match the active theme's panel background color.

### Data model
All content data lives in one block at the top of the script, ending with an
`// END OF DATA` marker — everything below that line is rendering logic, not
content. These arrays/objects live there:

- **`PIE_DATASETS`** — the two donut charts on the "By the numbers" tab. A
  `color` value starting with `--` (e.g. `'--green'`) is a CSS custom
  property name, resolved live off the active theme at draw time
  (`resolveColor()`), so the donuts and the theme switcher can never show
  numbers that disagree — there's only one copy of each chart's data.
- **`COUNTRIES`** — the 16-country urban-metro dataset:
  ```js
  {flag:'🇨🇦', name:'Canada', g4:80, g23:0, g01:99,
   note:'SkyTrain GoA4; TTC GoA1'}
  ```
  `g4`/`g23`/`g01` are km of urban metro at each GoA band; `note` surfaces as
  a hover tooltip. Add a country by appending one entry.
- **`WORLD_COUNTRIES`** + **`WORLD_COMPARISON`** — the USA/Canada/Switzerland
  scorecard on the World Comparison tab. `WORLD_COUNTRIES` is the three
  countries (code, flag, label); `WORLD_COMPARISON` is one entry per
  transport mode with a `cells` object keyed by country code. A cell is
  either `{grade, cls, why, whyCls}` or, for a mode that splits by
  city/system (Canada's subway), `{grade, cls, split:[{tag, tagCls, text}]}`.
  `renderWorldComparison()` builds the whole table from these two arrays —
  adding a fourth country means adding one entry to `WORLD_COUNTRIES` and one
  cell per mode in `WORLD_COMPARISON`, not re-typing table markup.
- **`LADDER_SPRITES`** — one entry per ladder row (`row`, `kind`, `crew`)
  picking which 8-bit sprite to draw and whether its cab is lit with a
  driver. Matches rows by their `data-mode-row` attribute.
- **`METRO_SYSTEMS`** — the six US Metro Spotlight cards, each with `bars`
  (progress-bar rows), `paragraphs`, and `facts`. `renderMetroCards()` builds
  the whole accordion from this array. Adding a seventh system (LA Metro,
  MARTA, etc.) is one new array entry.
- **`BUILDER_TOOLS`**, **`BUILDER_TERRAIN`**, **`BUILDER_TRAIN_NAMES`**,
  **`BUILDER_COPY`**, **`BUILDER_SEASONS`**, **`BUILDER_MISSIONS`**,
  **`BUILDER_POKES`**, **`BUILDER_POINTS`**, **`BUILDER_ITEMS`**,
  **`BUILDER_RIDDLES`**, **`BUILDER_WORDS`**, **`BUILDER_STORY`**,
  **`BUILDER_PLACE_NAMES`**, **`BUILDER_SPEEDS`**, **`BUILDER_EXTRAS`** — the track
  builder on tab 6: its toolbar, what each kind of ground does to a track
  piece, the names given to new trains, the verdict wording, the seasons, the
  badges, what things say when tapped, and the adventure (scoring, treasures,
  riddles, the words the narrator understands and everything it says), plus
  place names, the Speed steps and the words for the clock, postcards and links.
  Adding a tool, a season, a mission, a riddle or a train name is one entry.

---

## Scope Boundaries

**What this tool covers:**
- Urban rapid transit (closed, grade-separated metro systems) for international comparisons
- US national rail network for the paradox and mode ladder

**What is intentionally excluded:**
- Mainline rail, commuter rail, freight, and light-rail-in-mixed-traffic from the international comparisons (included in Tab 01 US ladder but not in the cross-country charts, because the comparison would be misleading without consistent scope)
- Airport people-movers excluded from country km totals (included in the US mode ladder as an example of GoA4, but too small and structurally different for cross-country comparison)
- Future/planned systems — the charts show deployed reality today, not announced targets (smartrail 4.0, Ontario Line, Madrid Line 6 upgrades are mentioned in text but not reflected in km figures)

---

## Known Confidence Limitations

**China's GoA4 total (~900 km)** is a 2025 estimate that moves quickly — China opens hundreds of km of new metro annually, some of it GoA4. The figure is grounded in confirmed systems (Shanghai's Lines 10/14/15/18/Pujiang = ~169 km confirmed) but the national total requires estimation across dozens of cities. Treat as directional.

**Japan's GoA breakdown** — Toei Oedo's GoA4 status is confirmed. The ~190 km GoA2 attribution to Tokyo Metro lines is based on ATO being present on all lines, though the GoA2 vs GoA1 classification of some lines is disputed in the literature. The total km are verified; the grade assignments are modeled.

**US GoA2 km (~60 km)** — covers confirmed CBTC lines in NYC (L, 7, Queens Blvd), DC Metro (full system ATO restored 2025), and BART (early CBTC section). Approximate; the DC ATO restoration alone increased this figure significantly in 2025.

**Mexico Lines 1 & 12** — CBTC deployment on Line 1 confirmed December 2025 (Siemens Mobility press release). Line 12 km is an estimate based on reported Alstom Urbalis contract scope.

---

## Changelog

| Version | Changes |
|---------|---------|
| v1.0 | Initial build: paradox tab, US ladder, today/possible toggle, expandable rows, crew-dot tooltips |
| v1.1 | Added GoA reference tab with interactive responsibility matrix and GoA selector |
| v1.2 | Added world comparison tab (USA / Canada / Switzerland) with country selector |
| v1.3 | Added "By the Numbers" tab (pie charts A & B) and US Metro Spotlight tab (6 system cards) |
| v1.4 | Added ATP protection row to responsibility matrix (GoA 0 vs GoA 1 distinction) |
| v1.5 | Added 16-country GoA chart (stacked bars + pie grid, 3 sort modes, bar/pie toggle) |
| v1.6 | Expanded to 16 countries: added Qatar, Spain, Mexico, China |
| v1.7 | Fixed sort-in-pie-mode bug (sort buttons now work in both bar and pie views) |
| v1.8 | Added 4-theme color switcher (Amtrak Phase III, BNSF, CN, Union Pacific liveries) with full CSS variable architecture and live canvas redraws |
| v1.9 | Data cleanup pass: World Comparison table and Metro Spotlight cards converted from hand-typed markup to data-driven registries (`WORLD_COMPARISON`, `METRO_SYSTEMS`); donut chart data de-duplicated into `PIE_DATASETS` (was defined twice — once for first paint, once for theme-switch redraw — with real risk of the two drifting apart); removed a dead no-op branch in the country bar-chart animation; added missing `og:image`/`twitter:image` tags; synced this README's theme table and line count to the shipped file |
| v1.10 | Sept 2026 fixes: Google Fonts moved from `@import` to `<link>` with preconnect; theme choice persists between visits; `--ink-faint` darkened on all themes to pass WCAG AA contrast; `og:url` matched to the canonical URL; tab bar no longer overflows on phones (scrolls sideways under 768px); track-crossing icon beside the footer site link; hero headline switched to Orbitron |
| v1.12 | Train graphics: livery locomotive under the headline (repaints per theme from new `--loco-*` variables), 8-bit sprites on each ladder row from a `LADDER_SPRITES` registry, animated dispatch board (sealed loop vs open mainline) in "Why it's stuck" |
| v1.13 | Tab 06 "Build a line": a track builder with drag-to-draw track, automatic bridges and tunnels, stations, move and erase, click-to-add trains, a grid size slider, cars, cows, ducks, fireflies, a balloon and a day/night cycle; a verdict box says whether the line needs a driver (level crossings) or runs driverless, with confetti when it flips; keyboard and touch support, reduced-motion still frame |
| v1.16 | Track builder valley extras: valley and station names (trains call out each town), a clock, Speed (fast and paused, P on the keyboard), steam puffs, leaping fish, birds by day and bats by night, a Postcard button that saves a PNG, a Share link button whose `#valley=` link reopens the same valley, and a postcard badge |
| v1.15 | Track builder adventure: a narrator box with typed commands and a score out of 100, three hidden treasures (golden whistle, star lantern, rainbow pebble), Fennimore the wizard, a riddling troll under the first river bridge, a castle with a royal station, a dragon that flies at night, and gold trains as the reward |
| v1.14 | Track builder extras: trains pull 1–3 coaches with riders in the windows, a Missions badge list, a Say hi tool (tap trains, cows, ducks, houses, the balloon, mountains), a Season button (spring petals, autumn leaves, winter snow), Undo (button and Z key), optional synthesized sound |
| v1.11 | Docs: added `CLAUDE.md`; README brought up to date (file name, font loading, live link, kicker/counter/share, quiz, ladder auto-demo, tier badge color) |
| v1.15 | Dec 2026 fix: "Share this stat" now shares `/autonomy-paradox/` (it shared `/autonomy-paradox.html`, which the site does not have, so shared stats landed on the 404 page); canonical, `og:url`, share image and footer site link now use `www.postmillenniumrenaissance.com`, matching the site |

---

*Built by redfoxrun / PostMillennium Renaissance · Castle Rock, CO · 2026*
*"There are no solutions, only tradeoffs." — Thomas Sowell*

## License

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Code, data, studies and images by others stay with their owners, under their own licenses. See [LICENSE](LICENSE).
