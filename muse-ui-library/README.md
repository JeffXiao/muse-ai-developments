# Muse UI Library

Jeff's shared icon + style library, v1 — Dec 9, 2026. One sprite, one
stylesheet, reused by every game and app. New work takes icons and buttons
from here; it does not draw its own.

Home (Mac copy of record): `/Users/hongxiao/Documents/muse-ai-developments/muse-ui-library/`

## What's in it

- `icons/sprite.svg` — all 23 icons as `<symbol>` elements. Inline this once
  per page (or reference it), then use any icon with
  `<svg><use href="#sound-on"/></svg>`.
- `icons/<name>.svg` — each icon as its own file (same paths as the sprite),
  for places that need a standalone file.
- `icons/provenance.json` — which game each icon came from. Where the same
  icon differed between games, the Cross Math game's version is canonical
  (Jeff picked its look over the Chess game's rendering, Dec 9, 2026).
- `styles/muse-ui.css` — the shared tokens (light + dark) and button styles:
  `.btn`, `.icon-btn`, `.sound-btn`, `.lang-btn`, `.lang-menu`,
  `.difficulties`.
- `index.html` — the review catalog. Open it in a browser to see every icon,
  every button, and the difficulty pills, in light and dark mode.

## Icons (23)

back, calendar, check, clock, close, flip, fullscreen, fullscreen-exit,
globe, grid, hint, new, notes, pause, person, play, reset, share, solve,
sort, sound-off, sound-on, undo.

## The rules

- **Reuse, don't redraw.** If a game needs a sound, language, reset, undo,
  or hint button, it takes the icon and the button style from this library.
- **The button is part of the icon.** Icon buttons are the `.btn` box with a
  1px border, 10px radius, 40px minimum height, a 20px glyph in
  `--sort-ink` blue (`#3355c4` light / `#93aef5` dark). The button itself
  never highlights or dims — only the glyph changes (sound on/off,
  pause/play, fullscreen in/out).
- **Sound toggle:** one button, both glyphs inside, `aria-pressed="false"`
  (muted) shows `sound-off`, otherwise `sound-on`. Never swap emoji text.
- **Language button:** blue globe + the current language code
  (`EN` / `中文`) as a text label next to it.
- **Difficulty pills:** segmented control; the selected pill gets the
  `given` (yellow) fill.

## How to reuse in a project

1. Copy `icons/sprite.svg` and `styles/muse-ui.css` into the project.
2. Include the stylesheet.
3. Inline the sprite once per page (it is `display:none`, so it takes no space).
4. Use icons: `<button class="btn icon-btn" aria-label="Reset"><svg><use href="#reset"/></svg></button>`
5. Sound toggle markup (copy exactly):
   `<button class="btn sound-btn" aria-pressed="true" aria-label="Sound"><svg class="icon-sound-on"><use href="#sound-on"/></svg><svg class="icon-sound-off"><use href="#sound-off"/></svg></button>`

## Adding an icon

1. Add the `<symbol>` to `icons/sprite.svg` and a matching individual file
   in `icons/`. Icons are 24×24 viewBox, `fill="currentColor"`, single-colour
   Material-style paths.
2. Record its source in `icons/provenance.json`.
3. Add it to the catalog grid in `index.html` and bump the version below.

## Version history

- v1 (Dec 9, 2026): built from the Cross Math, Chess, and Sudoku games at
  Jeff's request ("not just cross math game, you need to build your own icon
  libraries and style library"). 23 icons, shared tokens + buttons, review
  catalog.
