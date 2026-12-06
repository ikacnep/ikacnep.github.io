# A2 map editor — web page

The map editor of `assembly/src/editor/` as a static page: open an `.alm`, see its terrain with
every object, structure, bridge, unit and backpack on it, the minimap, the overlay and the time of
day; edit its terrain with the editor's own tools, undo and redo, select, copy and paste; place
and edit its entities; make its checks, instances and triggers, and the settings of its shops, inns
and pointers; change the map's light, its settings and its players; save it. The C++ editor is the
reference and every byte and every frame it produces is reproduced (`tests/`). `DESIGN.md` has the
plan and the state of it, `ORACLE_SPEC.md` the headless oracle the tests run.

Built: milestone M1 (terrain viewer and byte-exact codec), M2 (every entity, the minimap, the
overlay and time of day switches), M3 (terrain editing: the tools, the undo history, the
selection clipboard, the whole-map commands, the new map / light / map settings / players dialogs),
M4 (the entities: structures, bridges, units, items and their sacks, the spells of a tile and of a
structure, music regions, groups, with the editor's placement bars and their dialogs) and M5 (the
scripting: the Trigger Manager with its Check and Instance Managers, the settings of a shop, an inn
and a usable pointer). Not built yet: polish (M6).

## Run

The page loads its tables with `fetch`, so it needs HTTP, from any static file server:

```
python -m http.server 8000 --bind 127.0.0.1 --directory <this directory>
```

then open http://127.0.0.1:8000/ and drop an `.alm` on it (or use Open, or New).

While the page itself is being changed, serve it with caching off (a `Cache-Control: no-store`
handler): the browser may keep an old module across reloads.

## Using it

The tools, the commands and their keys are the editor's (`rom2me.rc`: its menus, accelerator table,
tooltips). The footer's "Keys" lists them in the page too.

- **Tools** (the second bar is the editor's tools bar with its own button pictures): Space draw
  tiles, Shift+R flip tile, Shift+A altitude, Shift+T special tiles (roads), Shift+O objects; the
  terrain brushes are the tiles under the tools bar while Draw is on (Shift+1…9, Shift+0).
  - Draw: the left button paints and autotiles, dragging paints every tile it passes; the right
    button flips a tile's `0x2000` flag; Shift + left shows the tile's numbers.
  - Altitude: drag up to raise and down to lower; drag sideways for a wider brush; the right button
    carries the pressed tile's height to another tile.
  - Objects: pick from the list in the side panel; left click places, Shift + left erases, the
    right button picks the object under it.
- **Entities** (each tool shows its bar in the side panel: the list to pick from, the player, the
  hit points and what else the editor's bar has, with a picture of what is picked):
  - Structures (Shift+S), bridges (Shift+B), units (Shift+U): left click places what the bar has,
    on an entity of that kind replaces it, a drag moves it; Shift + left removes it; the right
    button makes the entity under it the bar's template. With the bridges tool every left click
    adds a bridge and the drag sizes the new one. The unit bar has Human / Monster, the group
    (with its Repop settings) and the four Logic checks.
  - Items (Shift+I): left click places a backpack and opens the Items Manager — the tree of the
    items (a double-click adds one), the sack's items (a double-click takes one out), Wielded, the
    money, and an item's magic in Select Magic. With this tool the right button on a unit gives
    the unit a sack, or edits it.
  - Logic (Shift+G): the right button on a tile opens the Traps Manager (the spells cast from that
    tile), on a structure Cast from structure; on a unit nothing, as in the editor. The left button
    on a tile opens the Trigger Manager on that tile: the triggers with up to three checks each
    (an operator and its two sides), up to four instances and "run once"; Add adds a copy, Delete
    removes the trigger, and the Check Manager and the Instance Manager keep the lists a trigger
    picks from (a template double-clicked adds one, Validate names the unit ids the map has not,
    Done stores the fields). OK keeps the session, Escape and the window's X take it back, and so
    does undo.
  - The structure bar's "Special..." opens the settings of what its list has selected: a
    multiplayer shop's Shop Setup (with each shelf's Shapes & Materials), an inn's Tavern Quests, a
    Usable Altar's Pointer info. They are the defaults the next one placed gets; the right button
    on a placed one makes its data the defaults again.
  - Music (Shift+M): left click places a music region (up to four melodies and a radius), a click
    on it edits it, Shift + left removes it; Ctrl+M is the map's global music.
  - Shift+L Locate Unit/Structure scrolls the view to an id.
- **Edit**: Ctrl+B select an area (two clicks set its corners, the right button cancels), Ctrl+X /
  Ctrl+C / Ctrl+V cut, copy, and paste at the next left click; Ctrl+Z undo, Ctrl+Y or Ctrl+Shift+Z
  redo; Delete removes the unit or structure under the mouse, R turns it.
- **Map**: Alt+N new, Ctrl+O open, Ctrl+S export, Shift+P players (with their diplomacy),
  Ctrl+Shift+G map settings, PageUp / PageDown every altitude up or down 10. The light settings
  (the sun at the end of the tools bar), Randomize tiles and Randomize altitudes (the side panel)
  have no key.
- **The side panel** (the page's own; the editor's bars float): the minimap is its first card and
  stays where it is on every tool. The tool's own card (objects, structures or units), Time of day
  and Settings follow under it and scroll when they are taller than the panel. A click on a card's
  title, or on the triangle in it, folds the card to its title and opens it again; the browser
  keeps which cards are folded.
- **Settings** (the side panel and the tools bar): grid (Ctrl+G), randomize tiles while drawing,
  altitude smoothing (Ctrl+Shift+A), structure leveling (Ctrl+Shift+L), show time of day,
  group/unit ID (Ctrl+Shift+I), view ranges (Ctrl+Shift+V), the side panel (Ctrl+Shift+M), the
  minimap's zooms (its buttons), and what the clipboard carries (tiles, altitudes, objects, empty
  objects too).
- **Keys the page does not take**, so that the browser has them: Ctrl+N (a new window), Ctrl+Shift+T
  (the closed tab again) and Ctrl+1, Ctrl+2, Ctrl+3 (the first tabs) never reach a page in Chrome and
  Edge — Alt+N stands in for the editor's Ctrl+N; and Ctrl+R, Ctrl+Shift+R (reload), Ctrl+L (the
  address bar) and Ctrl+E are left alone on purpose. What they did in the editor is on buttons and
  check boxes. No key is the page's while the focus is in a field of the page.
- **Scroll**: wheel, a drag with the middle button, the arrow keys, Home/End, Shift+wheel sideways,
  the bars, the minimap (click or drag; its buttons are the editor's zooms).
- **Zoom** (the page's own; at the right of the second bar): the slider or the number field scale
  the view from 0.5 to 4 in steps of 0.25 — 1 is the editor's size, 2 shows everything twice as
  large and a quarter of the map, 0.5 twice as small and four times of it. The terrain, the objects,
  the units and everything else scale together; what is in the middle of the view stays there.
  Magnified, the pixels stay sharp; Reset comes back to 1. The browser keeps the zoom for the page.
  - **Ctrl + the wheel** over the view zooms round the pointer: a step for a notch, and the map
    under the cursor stays under it, to a pixel (at the map's edge the view stops there). A touch
    pad's pinch comes the same way. Without Ctrl the wheel scrolls, as before.
- **Time of day**: the switch shows the map at its own time; the slider is the time of the light
  settings dialog, in quarter hours, and is an undo step like the dialog.
- **Export** .alm is the editor's save; Export terrain only is its simple save. Both work on the
  map in place, as the editor's save does, and the download is the file: the page cannot write one
  by itself. A map with changes that were not exported is marked `*`, and the page asks before
  Open or New replaces it.
- A map the editor itself cannot draw (a unit with custom sprites, a burning object whose fire
  sheet the install lacks) shows its terrain and the editor's message instead of the entities.

Where the page is not the editor (also in `DESIGN.md`, "The page's own"): nine of the editor's keys
are not the page's (above), and Alt+N stands in for Ctrl+N; the view has a zoom (0.5
to 4), which the editor has not; Ctrl+Shift+G opens the map
settings, which the editor's menu promises without an accelerator; the tiles bar shows the real
tiles instead of 16-colour icons; the arrow keys, Home/End and the middle button scroll, which the
editor's view does not; the unsaved-changes question offers to discard instead of to save; the
players dialog's name takes 31 characters; the structure and unit bars are panels of the side
panel, with the unit bar's group under its picture; the minimap's card stays put while the side
panel's other cards scroll, and every card folds from its title (the browser remembers which); the
dialogs of the scripting are wider than
the editor's, which clips their lists; what a dialog says while it stays open (Validate's report,
a number edit that is not a number) comes up as the editor's message boxes, one box a message,
and behind the last the field the message was about has the focus, its text selected.

## Tests

```
node tests/corpus.mjs        # every map of the corpus: load, model snapshot, full save, simple save
node tests/terrain.mjs       # scripted maps: the page's terrain frame against the oracle's frame
node tests/gfx.mjs           # the palette, brightness and font tables, and every blit and text verb
node tests/frames.mjs        # every map of the corpus: the whole frame against the oracle's frame
node tests/entities.mjs      # scripted maps: units, structures, bridges, backpacks, objects, times of day
node tests/lazy.mjs          # the page's loading path over the corpus, and the minimap at every zoom
node tests/edit.mjs          # the editing operations and every undo path against the oracle's snapshots
node tests/page_replay.mjs   # the page's terrain replay sequence through the core: the export the page must give
node tests/entity_replay.mjs # the page's entity replay sequence, after the terrain one, through the core
node tests/zoom.mjs          # the view's zoom (the page's own): the steps, where the view is put after a zoom at a point, and that 1 measures and places the pointer as before
```

`edit.mjs` drives the model through the oracle's verbs (`settile` to `paste`, `undo` to `redo`,
the entity verbs) and pairs the mouse handlers' strokes with the verb sequences they stand for; its
scenarios are `tileops`, `undo`, `entities`, `realmap`, `clipboard`, `props`, `glue`, `hit`,
`timeofday`, and M4's `tools` (the entity tools' clicks the oracle's `add*`/`remove*` verbs stand
for) and `clicks` (everything else there, checked on the JS side), and M5's `logic` (the Trigger
Manager and its managers, with the undo history) and `settings` (the Shop Setup, the Tavern Quests
and the Pointer info, and the three placed with them). What the two of M5 make goes to the oracle
in a map file, which loads it, dumps the same model and saves the same bytes; the failed exchange
(a word in a number edit: the message, and the handler goes on) is in `clicks` and `settings` too.
The page itself is checked with the two replays. `page_replay.mjs` prints the sha256 of the export after `tests/page_replay.js`'s
sequence; in the page (served over HTTP) the same sequence through
`window.a2editor.replayRunners()` must give the same:

```js
const { runReplay } = await import('./tests/page_replay.js');   // from a module script in the page
runReplay(window.a2editor.replayRunners()).then((bytes) => sha256(bytes));   // after createMap(64, 64, 0x91, 64, false, false)
```

`entity_replay.mjs` runs that sequence and then `tests/entity_replay.js`'s 42 steps (every entity
tool, every dialog — the Trigger Manager and the bar's "Special..." among them) on the map it
left, with the bars' models and the scripted dialogs, and prints
the sha256 of both exports. In the page's console:

```js
const { pageReplaySummary } = await import('./tests/entity_replay_page.js');
pageReplaySummary(window.a2editor)   // { terrain, entities, steps }: the same two sha256, and a hash of the map after every step
```

`node tests/entity_replay.mjs --diff <file>` compares the page's list of step hashes (the `steps`
saved as JSON) with its own, and names the first step after which the two maps differ.

Both replays are for a page just loaded. `pageReplaySummary` puts the zoom to 1 (the view's size
is what the sequence was written for) and the Draw tool on, as the page starts; what else ran
before it is not put back (the bars' templates, the clipboard, the numbers the editor's `rand()`
has drawn), and the exports come out other, by a few bytes. For the terrain replay alone in the
page, `window.a2editor.setZoom(1)` comes first.

The view's zoom has its own check, the pointer events of the page on the canvas. In the page:

```js
const { zoomCheck } = await import('./tests/zoom_page.js');
zoomCheck(window.a2editor)   // { zooms: [...], problems: [] }
```

At 2, 0.5, 4, 1.25 and 1: the view's client area is its box over the zoom and the canvas takes the
box; the middle of the view stays over its tile; three clicks of the page, near the top left, in
the middle and near the bottom right of the view, change the tile they mean and no other; the
slider, the field (brought into the range, snapped to a step; empty changes nothing) and Reset
give the zoom. It makes a new map and leaves it open; the zoom it found is put back, and what the
browser kept.

Ctrl and the wheel has its own check:

```js
const { wheelZoomCheck } = await import('./tests/zoom_page.js');
wheelZoomCheck(window.a2editor)   // { steps: [...], problems: [] }
```

Round a corner where four tiles meet, a click of the page 8 pixels on each of the four sides is on
the tile it was on at the zoom of 1 after every notch from 1 up to 4 and down to 0.5 (the pointer
events of the page: 108 clicks round the corner, 30 more at the map's corners); at the whole zooms
the canvas is compared pixel for pixel with the picture taken at 1 (the map under every point of
the page is where it was); a touch pad's pinch (ten small deltas are a notch, nine are none), a
notch of 120, nothing kept over the range's end; at the map's top left and bottom right corners the
view stops at the edge; and without Ctrl the wheel still scrolls three lines.

The keys are checked one by one, the key events of the page:

```js
const { keysCheck } = await import('./tests/keys_page.js');
keysCheck(window.a2editor)   // { taken: 57, shortcuts: 55, left: 9, problems: [] }
```

The 55 shortcuts the page has are taken and do what they stand for (a dialog opens, a setting
changes, a tool or a brush is chosen, the view scrolls); Ctrl+N, Ctrl+Shift+T, Ctrl+1, Ctrl+2,
Ctrl+3, Ctrl+R, Ctrl+Shift+R, Ctrl+L and Ctrl+E are not taken, open nothing and change nothing. It
makes a new map and leaves it open, changed.

The side panel's cards have their own check:

```js
const { cardsCheck } = await import('./tests/cards_page.js');
cardsCheck(window.a2editor)   // { tools: 11, cards: 6, problems: [] }
```

Every card has its triangle, its name and its body, the minimap's card the first of the panel and
outside what scrolls. With each of the 11 tools the minimap's card is whole inside the side panel
and where it was with the tool before, with the rest scrolled to its top and to its end, and every
other card shown is under it; the objects, structure and unit tools show their card. Folding from
the title and from the triangle leaves the card its title alone and the browser keeps it, opening
it again gives the card back; a minimap size button does not fold. It makes a new map and leaves it
open; the cards are left as they were found, and what the browser kept.

The dialogs' layouts are checked against the editor's resource script. In the page:

```js
const { layoutOrder } = await import('./tests/layout_order_page.js');
layoutOrder(window.a2editor)   // { dialogs: { tag: { controls: [{ id, x, y, w, h }], box, … } }, errors }
```

its result saved as JSON, and then

```
python -I tools/rc_layout.py ../assembly/src/editor/res/rom2me.rc --page <that file>
```

says for every two controls `rom2me.rc` has side by side or one over the other whether the page
has them the same way round, and whether each dialog sits in the viewport without scrolling.

All need `data/`; all but the first need `tools/oracle/rea2mep.exe` (a copy of the editor's build
with its `-headless` mode, see `ORACLE_SPEC.md`). `tests/oracle/hashes.json` is the oracle's corpus
run that `corpus`, `frames` and `lazy` compare with. Options: `--filter TEXT`, `--only TEXT`
(terrain, entities, edit), `--out DIR` (the differing frames and the oracle scripts to get the other
side), `--quiet`.

`data/` is built from the game data, the oracle and the editor's resources:

```
python -I tools/build_assets.py          # assets.json, terrain.bin, terrain.pal, slope.bin, graphics/
python -I tools/gen_tile_tables.py       # src/tile_tables.js from editor_tile_tables.h
python -I tools/build_editor_assets.py   # data/editor/: the tools bar bitmap and the cursors
```

## Layout

- `index.html`, `style.css`, `src/app.js`, `src/bars.js`, `src/dialogs.js`, `src/present.js`,
  `src/zoom.js` (the zoom of the view: its arithmetic, and where the view is put after a zoom at
  a point): the
  page (the frame, the toolbars, the dialogs, the view's window); `src/bindings.js`,
  `src/layout.js`, `src/entity_panels.js`, `src/entity_dialogs_dom.js`, `src/previews.js`: the
  page's side of the entities (the bars as panels, the dialogs as `<dialog>` forms, their pictures).
- `src/*.js`, the rest: the editor's logic, no DOM, the same modules run under Node — `tools.js`
  (the view's mouse handlers and commands), `undo.js`, `document.js`, `model.js`, `tile_tables.js`,
  `controls.js` (the MFC controls and `DoDataExchange`), `entity_bars.js` (the structure and unit
  bars), `entity_dialogs.js` (their seven dialogs), `items.js` among them,
  `entity_dialogs_scripts.js` (the Trigger Manager with its Check and Instance Managers, the Shop
  Setup, the Tavern Quests, the Pointer info), `scripted_dialogs.js` (dialogs as script lines,
  for the tests).
- `data/`: `assets.json` (the registries and templates), `terrain.bin`, `terrain.pal`, `slope.bin`,
  `graphics/...` (the sprite sheets, palettes and bitmaps the editor loads lazily, at their
  registry paths) and `editor/` (the editor's own toolbar picture and cursors).
- `tools/`: the three builders above, the oracle runner (`oracle_run.py`), `snapshot_diff.py`
  (maps differing snapshot bytes to fields and tiles), `rc_layout.py` (the dialogs' layouts against
  `rom2me.rc`) and the oracle copy.
- `tests/`: the tests above, `page_replay.js` and `entity_replay.js` with their Node and page
  runners, `zoom_page.js` (the zoom, through the page's pointer and wheel events), `keys_page.js`
  (every key of the page), `cards_page.js` (the side panel's cards),
  `layout_order_page.js` (the dialogs' control boxes), `harness.mjs`, and the oracle's
  corpus hashes.
