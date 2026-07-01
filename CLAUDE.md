# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project overview

**AC Wisdom Engine** ("Assassin's Creed — The Wisdom Engine") is a self-contained,
mobile-first **Progressive Web App game prototype**. The player roams a stylized
Venice (1486), talks to NPCs, and makes philosophically-tagged dialog choices that
push one of four "paths" toward toppling the Doge. All text is in **French**.

It is **vanilla JavaScript with no build step and no runtime framework**. The whole
game is one IIFE in `js/game.js` rendered to a `<canvas>`. Node/npm exist only to run
the Jest test suite; the game itself ships as static files.

## Repository layout

```
index.html          Main entry point (game shell + all screen markup + SW registration)
play.html           Alt entry that nukes service workers/caches first (cache-buster for testing)
debug.html          Standalone milestone/debug harness (green on-screen log overlay)
manifest.json       PWA manifest (standalone, portrait)
sw.js               Service worker — network-first caching (CACHE_NAME bumped per release)
css/style.css       All styling (screens, HUD, dialog, joystick, iOS safe-area handling)
js/game.js          ENTIRE game: state, data, rendering, input, systems (~2000 lines)
icons/              SVG app icons (192, 512)
tests/              Jest test suites (jsdom) + setup.js
SPECS.md            Testable behavior spec — the source of truth for game rules
.github/workflows/  ci.yml (test + lint), deploy.yml (GitHub Pages on main)
```

There is no `src/`, no bundler, no transpiler. Edit `js/game.js` directly.

## How `js/game.js` is organized

The file is a single `(function(){ "use strict"; ... })()` IIFE divided by banner
comments (`// ===...`). In rough order:

1. **Constants & configuration** — `WORLD_W`/`WORLD_H` (2400×2400), `TILE` (40),
   `PLAYER_SPEED` (2.8), colors.
2. **DOM references** — `const $ = id => document.getElementById(id)` and cached `el*` handles.
3. **Game state** — the single `state` object (player, camera, factions, philosophy,
   paths, notoriety, influence, journal, screen).
4. **Data** — `locations` (7), `npcs` (6), `dialogs` (dialog trees keyed by NPC id),
   plus `canals`/`bridges`/`buildings`.
5. **Systems** — map generation, collision (`isWater`, `isBuilding`, `canMove`),
   rendering (map + radar chart), notifications, journal, HUD, dialog engine
   (`openDialog`/`showDialogNode`/`handleChoice`), contextual action buttons,
   ending logic (`getLeadingPath`, `checkEnding`), touch/mouse/keyboard input,
   screen management, and the main `requestAnimationFrame` loop.
6. **Export shim** (bottom) — the module exports for tests vs. browser auto-init:

```js
if (typeof module !== "undefined" && module.exports) {
  module.exports = { state, locations, npcs, dialogs, /* ... */ };
} else {
  // Browser: auto-init on DOMContentLoaded
}
```

When you add a function or datum that a test needs, **add it to the `module.exports`
object** or the test cannot reach it.

## Development workflow

```bash
npm ci            # install (jest + jest-environment-jsdom only)
npm test          # jest --verbose  (currently 189 tests across 4 suites, all passing)
npm run test:ci   # jest --ci --coverage  (what CI runs)
```

There is **no dev server and no build**. To run the game, open `index.html` in a
browser (or serve the directory statically, e.g. `npx serve .`). Use `play.html`
when a stale service worker is serving old assets — it unregisters SWs and clears
caches before loading. Use `debug.html` for the on-screen milestone log.

### Testing model

- Environment is **jsdom** (`testEnvironment: "jsdom"`, roots `tests/`).
- Tests load `index.html` into the jsdom document, then mock
  `HTMLCanvasElement.prototype.getContext` (jsdom has no canvas) and
  `requestAnimationFrame`, **then** `require("../js/game.js")`. Ordering matters:
  the DOM must exist before `game.js` runs because it caches DOM references at load.
- The four suites map to concern areas:
  - `game.test.js` — constants, state, locations, NPCs, dialog trees, collision,
    missions, journal, choice effects, endings, philosophical balance.
  - `qa-flows.test.js` — end-to-end dialog/path/ending/journal flows.
  - `qa-systems.test.js` — rendering safety, map generation, spawn, collision, state integrity.
  - `qa-ios.test.js` — CSS iOS compatibility, canvas sizing, touch events, meta tags.
- Prefer asserting against exported data/functions rather than pixels. Canvas draw
  calls are `jest.fn()` mocks — you can assert they were called but not what they drew.

## Key conventions & invariants

- **`SPECS.md` is authoritative.** It enumerates testable game rules (world size,
  the 7 locations, 6 NPCs, 5 factions, 6 philosophy axes, 4 paths, ending triggers,
  touch-control rules, PWA behavior). Before changing gameplay, check SPECS.md and
  keep it, `game.js`, and the tests in sync. If you change a rule, update all three.
- **Single source of state.** All mutable game data lives in the `state` object.
  Clamp ranges as specified: factions `[-100,100]`, notoriety `[0,100]`, influence `[0,100]`.
- **Data integrity for dialogs.** Every NPC needs a `start` node with ≥2 choices;
  every `choice.next` must reference a valid node id in the same tree or be `null`
  (null closes the dialog). Every philosophy axis and every path must be reachable
  from at least one choice — tests enforce this.
- **Rendering safety.** Reset `globalAlpha` to 1 after use; set `fillStyle` before
  `fillText`. Never let `resizeCanvas` produce a zero-size canvas (there are explicit
  fallbacks to `window.innerWidth/Height`).
- **Touch/input.** Touch handlers use `{ passive: false }` and `preventDefault()`;
  track touch identifiers to avoid multi-touch conflicts; disable the joystick while a
  dialog is open. Movement supports joystick + WASD/ZQSD/arrows, tested per-axis for wall sliding.
- **Language.** UI strings and dialog content are French. Match existing tone/spelling.
- **Style.** No semicolTON police, but match the file: `const`/`let`, arrow helpers,
  `"double quotes"`, banner comments for sections, no external dependencies in shipped code.

## PWA / caching gotcha

The service worker is **network-first** and aggressively clears old caches on activate.
When you ship asset changes, bump `CACHE_NAME` in `sw.js` (currently `ac-wisdom-v3`).
If testing shows stale content, load `play.html` once to purge SWs/caches.

## CI & deployment

- **`ci.yml`** runs on every push and PRs to `main`:
  - `test` job: `npm ci` → `npm run test:ci` → upload `coverage/` artifact.
  - `lint` job: checks `index.html` has a closing tag, validates `manifest.json` and
    `package.json` parse, and runs `node --check js/game.js` for JS syntax.
- **`deploy.yml`** deploys the repo root to **GitHub Pages** on push to `main`
  (and via `workflow_dispatch`). Because the site is static, the whole directory is the artifact.

Keep `js/game.js` syntactically valid and the JSON files parseable, or CI's lint job fails
even when tests pass.

## Working agreements

- Make changes directly in `js/game.js` / `css/style.css` / the HTML files — no scaffolding.
- Run `npm test` before considering a change done; add/adjust tests for new behavior.
- When adding gameplay, update `SPECS.md` and remember the `module.exports` list.
- `node_modules/`, `coverage/`, and `.DS_Store` are gitignored — never commit them.
