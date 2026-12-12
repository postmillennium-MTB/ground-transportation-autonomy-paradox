# CLAUDE.md — The Rail Automation Paradox

Notes for a Claude session working on this repo. `README.md` describes the tool for
visitors; this file says how to work in it. Read both before changing anything.

## What this is

A single-page interactive explainer: why the US runs ~500k driverless robotaxi rides a
week while almost no train runs without a human in the cab. Six tabs (the paradox, the
GoA automation scale, USA vs. Canada vs. Switzerland, a 16-country chart, a US metro
spotlight, and a track builder you play with), four railroad-livery color themes, every claim tagged Verified or Modeled.

It is part of Post Millennium Renaissance (PMR). Follow the PMR build standard
(`anthropic-skills:pmr-build-standard` where that skill is available): one file, data in
one block at the top of the script, registries for anything that repeats, honest
confidence tiers, never invented data.

## Who you are working with

Jon edits through GitHub's web UI, not git. Deliver whole files he can paste, not
patch fragments, and say what changed and where. Explain the tradeoff behind a choice,
not just the choice. Ask before a refactor that touches the whole file: he has to
re-paste and re-check all of it.

## Where it lives

- **This repo:** `postmillennium-MTB/ground-transportation-autonomy-paradox`. The tool is
  `index.html`, plus the three favicon files. No build step, no package.json.
- **Hosting:** GitHub Pages serves this repo at
  `https://postmillennium-mtb.github.io/ground-transportation-autonomy-paradox/`.
- **Public address:** `https://www.postmillenniumrenaissance.com/autonomy-paradox/`. That
  page is a thin iframe wrapper in the site repo, `postmillennium-MTB/pmr-website`, at
  `autonomy-paradox/index.html`. The site homepage lists the tool in its tool registry
  (`/autonomy-paradox/`, tag "Transit policy") and in `sitemap.xml`.
- A change to this repo goes live on the PMR site with no change to `pmr-website`,
  because the wrapper always loads the latest Pages build.

## Layout of `index.html`

Line numbers are approximate and drift with every edit; search for the comment headers.

| Part | Roughly | What's there |
|---|---|---|
| `<head>` | 1–33 | Meta and Open Graph tags, favicons, Google Fonts `<link>` |
| `DESIGN SYSTEM` | 35–97 | `:root` color variables (including train-graphic paint), fonts rationale |
| `LIVERY THEMES` | 98–160 | One `html[data-theme="…"]` block per theme |
| Component CSS | 160–1360 | One `/* ---------- NAME ---------- */` block per component |
| Header + tab bar | 1364–1445 | Eyebrow, theme buttons, hero `<h1>`, header locomotive, six tabs |
| Panels 1–6 | 1446–2325 | One `<!-- PANEL n -->` per tab; the builder panel is `panel-builder` |
| Method + footer | 2326–2415 | "Confidence & sources" accordion, footer |
| `DATA` | 2416–2710 | Every dataset the scripts render, ending at `// END OF DATA` |
| Logic | 2711–end | One `// ---------- NAME ----------` IIFE per feature |

## The data block

Seven groups of structures sit above `// END OF DATA`. Each is the single source for what it
draws, so adding a row is one entry:

- `PIE_DATASETS` — the two donuts on "By the numbers". A `color` starting with `--` is
  a CSS variable name, resolved at draw time by `resolveColor()` so the donut follows
  the theme.
- `COUNTRIES` — the 16-country urban-metro chart. `g4` / `g23` / `g01` are km at GoA 4,
  GoA 2–3 and GoA 0–1; `note` is the hover text.
- `WORLD_COUNTRIES` + `WORLD_COMPARISON` — the three-country scorecard, built by
  `renderWorldComparison()`.
- `METRO_SYSTEMS` — the six US metro cards, built by `renderMetroCards()`.
- `LADDER_SPRITES` — the 8-bit train under each ladder row's name: `row` matches
  the row's `data-mode-row`, `kind` picks the drawing in `sprite()`, `crew` lights
  the cab. A new ladder row needs a new entry, and a new `kind` needs a drawing.
- `BUILDER_*` — the track builder (tab 6). `BUILDER_TOOLS` is the toolbar (id, label,
  shortcut key, 8×8 pixel icon, tip); `BUILDER_ICON_INK` colors the icons;
  `BUILDER_TERRAIN` says what each ground type turns a track piece into and what it
  refuses, with the message shown; `BUILDER_TRAIN_NAMES` names new trains;
  `BUILDER_COPY` holds the verdict box wording; `BUILDER_SEASONS` is the Season button's
  list (ground paint, flowers, what falls, snow); `BUILDER_MISSIONS` is the badge list
  (a running count and a goal); `BUILDER_POKES` is what things say to the Say hi tool.
  The adventure layer has its own five: `BUILDER_POINTS` (every way to score; the total
  is their sum), `BUILDER_ITEMS` (the three treasures), `BUILDER_RIDDLES` (the troll's),
  `BUILDER_WORDS` (verbs and nouns the typed-command box understands) and
  `BUILDER_STORY` (everything the narrator says). The valley extras add three more:
  `BUILDER_PLACE_NAMES` (name parts for valleys and stations), `BUILDER_SPEEDS` (the
  Speed button's steps) and `BUILDER_EXTRAS` (words for the clock, station stops,
  postcards and share links).

**Not data-driven (hand-typed markup):** the six US ladder rows on tab 1 (including
each row's `data-tip` crew-dot text and bar widths), the timeline, the five-question
quiz, the GoA responsibility matrix and cards, the three country deep-dive cards, the
"Confidence & sources" accordion, and every per-tab source list. A number that appears
in both the data block and the markup (for example SkyTrain's 80 km, or a country's km
in its source note) must be changed in both places. Search the whole file for the old
number before you call a data change done.

## Themes

Themes are railroad liveries: `amtrak` (default, set in `<html data-theme>`), `bnsf`,
`cn`, `up`. Adding one takes three edits: a CSS block under `LIVERY THEMES` (including
its `--loco-*` paint and `--sprite-body` values, which color the header locomotive and
the ladder sprites; `:root` holds the Amtrak defaults), a
`.theme-btn` in the theme row with its inline swatch gradient, and a line in the
README theme table. The list of valid themes is read from the buttons, so the script
needs no change.

Rules that must survive any theme work:

- `--green`, `--amber` and `--red` are signal aspects that mean GoA 4 / GoA 2 / GoA 1.
  They never change per theme. Only surfaces, ink and `--accent*` do.
- Canvas charts read CSS variables when they draw. `applyTheme()` redraws them after a
  switch; a new canvas chart must be added to that redraw or it will keep the old
  theme's colors (dark donut holes on a light theme).
- Light themes darkened `--ink-faint` to pass WCAG AA (comments record the measured
  ratios). Check contrast before lightening any ink color.
- The chosen theme is saved in `localStorage` under `pmr-autonomy-paradox-theme`, as a
  preference only. Every read and write is wrapped in try/catch; the page must work
  with storage blocked.

## Confidence tiers

Two tiers, shown as badges (`.tier.v` "Verified", `.tier.m` "Modeled"):

- **Verified:** directly stated in a named, dated source.
- **Modeled:** Jon's characterization of a range, a category-level claim, or a figure
  summed from several sources.

Never upgrade a tier to make the page look stronger. A new figure gets a source in the
tab's source list and in the README's Data Sources section. The footer says the page
is a 2026 snapshot; figures such as Waymo's weekly rides, China's GoA 4 km and US
GoA 2 km move fast and should be re-checked before they are changed or cited.

## Code conventions in this file

- Plain ES5-style JavaScript: `var`, `function`, one IIFE per feature. Keep that style;
  don't mix in modules or a framework.
- Tabs follow the ARIA tab pattern (`role="tab"`, `aria-selected`, arrow-key
  navigation). Keep those roles when adding or renaming a tab.
- `prefers-reduced-motion` is honored everywhere through the shared `reduce` flag. New
  animation must check it.
- Status is never color alone: GoA cells and tags carry a word as well as a color.

## How to test

There is no test suite. Open `index.html` straight from disk in a browser (fonts fall
back to system faces offline), then check:

1. Every tab opens, by click and by arrow keys.
2. All four themes, on tab 4 in both Bars and Pies views: donut holes and labels match
   the panel background.
3. All three sort buttons in both views.
4. A phone-width window (about 375 px): the tab bar scrolls sideways and nothing
   overflows the page.
5. The ladder's Today/Possible toggle, a crew-dot tooltip, a metro card and a quiz
   answer. Each ladder row shows its sprite, and the dispatch board animates.
6. Switch all four themes on tab 1: the header locomotive and the Amtrak and freight
   sprites repaint.
7. With the OS reduced-motion setting on, bars appear without animating, the ladder
   auto-demo doesn't run and the dispatch board holds still.
8. Tab 6: press Sample line (verdict says a driver is needed), then drag the Bridge tool
   over each road crossing (verdict flips to driverless, with confetti). Drag the size
   slider both ways, add a train by clicking track, move and erase a piece, and lay
   track with the keyboard (arrows, Enter, keys 1–8, Z to undo). Cycle the seasons, tap
   things with Say hi, turn on sound, and check a badge ticks over in Missions. Type LOOK
   and HELP in the narrator box, talk to the wizard, tap a twinkle, build a bridge over
   the river and answer the troll, and put a station beside the castle. Press Speed (and
   P) through fast and paused, save a Postcard, and press Share link, then open the copied
   link in a new tab and check the same valley comes back. Try it on a phone: dragging on the
   board lays track and the page still scrolls outside it.

## Train graphics

- **Header locomotive:** inline SVG after the standfirst. Every painted fill is a
  `--loco-*` variable, so it repaints on theme switch with no script. Keep it free of
  logos and lettering: the paint schemes are simplified color blocks.
- **Ladder sprites:** generated by the `LADDER SPRITES` script from `LADDER_SPRITES`.
  Fills are CSS variables, so they follow the theme too.
- **Dispatch board:** an `<svg id="dispatch-board">` in tab 1 section B, drawn and
  animated by the `DISPATCH BOARD` script. Its timing and geometry are named
  constants at the top of that script. It stays dark in every theme on purpose, runs
  only while on screen, and shows one still frame under reduced motion.

## Track builder (tab 6)

The `TRACK BUILDER` script at the end of the file. It draws a toy valley on a canvas
and lets the reader lay track, then tells them whether their trains need a driver.

- **The rule (Modeled):** a line with no level crossing (track meeting a road at grade)
  runs at GoA 4, nobody aboard. One crossing puts a driver in the cab (GoA 1). The
  caption under the board says this is simplified. Keep that caption if the rule changes.
- **Pieces follow the ground:** track dragged over the river becomes a bridge, over the
  peaks a tunnel. That lives in `BUILDER_TERRAIN`, not in the logic.
- **Board size:** the slider sets the width (8 to 28 cells); rows are 0.6 × width. The
  valley is generated from a seed of the width, so a size always grows the same valley.
  Resizing keeps track that still fits.
- **Fixed palette:** the board's colors (`INK` in the script) stay the same in every
  theme on purpose, like the dispatch board; only the trains read theme variables.
- **Trains:** each gets 1 to 3 coaches that follow the engine's exact path (a trail of
  breadcrumbs), so they bend round curves and snake out of dead ends. Coaches count as
  occupied cells, so other trains wait behind them.
- **Missions, Say hi, seasons, sound, undo:** badges are checked in `readout()`. Sound is
  synthesized with the Web Audio API (no files) and is off until the reader turns it on.
  Undo keeps the last `UNDO_MAX` track-and-train snapshots and is cleared on resize.
- **Adventure layer:** a narrator box under the board takes typed commands (LOOK, TALK,
  TAKE, USE, INVENTORY, SCORE, ANSWER, HELP) and keeps a score out of 100. Fennimore the
  wizard wanders the meadow and hints at three hidden treasures that twinkle now and then;
  the whistle toots every train, the lantern flips day and night, the pebble raises a
  rainbow. Grumbleknot the troll appears under the first track bridge over the river and
  asks riddles. A station beside the castle opens the royal station. A dragon naps on
  the mountain by day and flies at night. Finding all three treasures earns the spell
  that turns every train gold. All characters are original: the old Sierra adventure
  games are the inspiration for the style only, so keep names, art and scenes from any
  real game out of it.
- **Valley extras:** each board size has a made-up valley name, and each station a town
  name taken from its position (so names survive moves, undo and resizes without being
  stored); trains call out the town when they stop. A clock in the corner reads the day
  cycle. Speed steps through normal, fast and paused (fast runs two simulation steps per
  frame rather than one big step, so trains can't skip a station). Engines puff steam in
  the open, fish leap from the river, and a flock crosses the sky (bats after dark).
  **Postcard** saves the board as a PNG with a caption. **Share link** copies a
  `#valley=` link holding the size, season, track and trains (not the score); opening
  one opens tab 6 with that valley, re-fitting every piece to the ground and dropping
  anything that doesn't fit. The format is described above `encodeValley()`: bump
  `SHARE_VERSION` if it ever changes, or old links will load wrong.
- **Motion:** day and night cycle, cars, cows, ducks, fireflies, a balloon, falling
  petals, leaves or snow, and a confetti burst when a line goes fully driverless. All tuning numbers are named
  constants at the top of the script. Under reduced motion it draws one still daytime
  frame after each change and skips the bubbles and confetti.
- **Runs only when seen:** the loop stops when the tab is hidden, scrolled off screen or
  the browser tab is in the background.
- **Touch:** the canvas sets `touch-action: none` so a drag lays track instead of
  scrolling. The page still scrolls from anywhere outside the board.

## Known gaps and traps

- **Google Fonts is the one external dependency** (Saira Condensed, IBM Plex Sans/Mono,
  Orbitron for the hero headline only). Fonts load with `<link>`, not `@import`; the
  comment in `<head>` explains why. Keep it that way.
- **Desktop-first CSS.** Media queries use `max-width`, the reverse of the PMR
  mobile-first rule. Converting is a whole-file job; ask Jon before starting one.
- **Inline timing numbers.** Tooltip auto-hide (3200 ms), share-button reset (1800 ms),
  fill-bar delay (120 ms) and the ladder auto-demo (1600 ms, 2600 ms, 0.4 visibility)
  are typed inside their functions, not named constants. Name them if you touch them.
- **Share link.** The "Share this stat" button shares
  `https://www.postmillenniumrenaissance.com/autonomy-paradox/`. It used to share
  `/autonomy-paradox.html`, which the site never had; `pmr-website` now keeps a small
  redirect page at that old address so links already shared still open the tool.
- **One spelling of the domain.** Canonical, `og:url`, share image and the footer site link
  use `https://www.postmillenniumrenaissance.com/...` (with `www`), matching the site's
  `CNAME` and the wrapper in `pmr-website`.
- **Stale comments.** The panel 4 markup comment ("SECTION C: 12-COUNTRY BREAKDOWN") and
  its CSS header ("12-COUNTRY STACKED BAR CHART") say 12; the chart has 16 countries.
- **No license line in the footer.** The `pmr-website` CLAUDE.md says the tool inside a
  wrapper shows its own license notice, and this one doesn't, and the repo has no
  `LICENSE` file. Licensing is Jon's call; raise it rather than adding one.
- **README is part of the change.** When a feature, theme, dataset or source changes,
  update the README in the same commit, including the changelog table.
