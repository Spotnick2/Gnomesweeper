# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
`AGENTS.md` points other agents (Codex, Copilot) here: this file is the source of truth.

## What this is

**Gnomesweeper — Minesweeper Forever** is a Minesweeper clone for **World of Warcraft: Forever
1.60.1** (Interface `16001`), written in **Lua 5.1**. It's a single-owner project (Spotnick), on the
same stack and conventions as the sibling Forever addons `..\GlassUnitFrames` (the glass
material's pilot; the material itself is `..\LibGlass`), `..\GlassRaidFrames`, `..\GlassPanel` (was GlassXp) and `..\AltStable`. When this file
doesn't cover something, check how those handle it before you invent a new idiom.

- **Name in the AddOns list / logo:** Gnomesweeper. Namespace, TOC, deployed folder: `Gnomesweeper`.
- **Commands:** `/gnomesweeper`, `/gsweep`, and the alias `/minewipe`.
- **Tagline:** "One wrong click. Full wipe."
- **Look:** the owner's liquid-glass material with playful gnomish details: a goggled gnome
  face as the reset button (the classic smiley), gnomish bombs as mines, red flags, a stopwatch.
  The storyboard is `docs/storyboard.png`; the design and roadmap are `docs/PLAN.md`.

**Status: v1.0.1** (v0.1.0-beta was the first, #11). M1 made it playable; M2 polished
it: personal bests and the best times panel, the settings, sounds and music, the celebrations, the
generated art and two board themes, the clock's warning, hiding in combat, the mascot's motion, a
minimap button, a key binding. v0.2.0 added French (#36) and the guild's best times and toasts
(#15, #17); v0.2.1 the embedded LibGlass (#71); v0.3.0 the end panel's live models (#21: the
Walking Bomb, Tally's cheer) and its redesign; v1.0.0 LibGlass r11's **Pearl** material and a
GitHub Release for every tag (#81); v1.0.1 the guild's keys by name, the realm hidden (#98), every
developer probe out of the release (#87) and LibGlass r13. Left: a live 3D face (the rest of #21), the mascot's frames and
living gnome (#48's levels 2 and 3), and friends' leaderboards (#16). **Bugs come from players** (one owner, one setup): GitHub issues, through the
templates in `.github/ISSUE_TEMPLATE/` and the About page's "Report a bug" link.

**The backlog is GitHub issues** at `github.com/Spotnick2/Gnomesweeper` (public since the CurseForge setup), grouped by
milestone (M1 Playable, M2 Polish, M3 Art pass, M4 Social) and labelled `art`, `measure`
(needs the live client), `social`, `postponed`. `gh issue list -R Spotnick2/Gnomesweeper
--milestone "M1 — Playable"` is the work queue. New work gets an issue first; an issue's body
holds the decided design, so update it when the design changes.

## Layout

TOC load order (planned files in brackets): `Libs\LibGlass-1.0\LibGlass-1.0.xml` (first: the
material, #71) → `Libs\*` (LibStub, CallbackHandler-1.0, LibDataBroker-1.1,
LibDBIcon-1.0, ChatThrottleLib) → `Compat.lua` → `Locales\enUS.lua` → `Locales\frFR.lua` → `Glass.lua` → `Board.lua` → `Layout.lua` → `Scores.lua` → `Guild.lua` → `Skin.lua` →
`Widgets.lua` → `Input.lua` → `Grid.lua` → `Models.lua` → `Effects.lua` → `Window.lua` → `Options.lua` → `Minimap.lua` →
`Sounds.lua` → `Toast.lua` → `Social.lua` → `Gnomesweeper.lua`.

- **`Compat.lua`**: `Gnomesweeper.API`, the only route to client APIs that moved or may be absent.
  Lift helpers from `..\GlassPanel\Compat.lua` (`Fail`, `Button`, `Window`) when needed instead of
  rewriting them.
- **`Locales\`** (#36): **every player-facing string goes through `GS.L`, keyed by the English
  text itself** (`L["Clean sweep!"]`): a key with no translation reads back as itself, so English
  needs no table and a missing translation shows English, never nil. Text built from parts is one
  format string (`L["Won %d of %d"]`) so a language can reorder it. `enUS.lua` holds the mechanism and
  `GS.LOCALE` (the decimal mark, the months), `GS.Decimal(fmt, v)` and `GS.FormatDate(t)`; `frFR.lua`
  fills French when `GetLocale()` is `frFR` (the owner reviews it: French is the one verified language)
  and adds French spacing (a non-breaking space before `! ? : ;`). **Stays English:** slash commands and
  their arguments, the name, the developer probe (`Tools/GnomesweeperProbe`), and every saved value (keys,
  never translated text). The vocabulary is fixed in `frFR.lua`'s header: the field (`le champ`) is
  never the scores (`meilleurs temps`). **`test_locale.lua`** guards it: every `L["..."]` in the code
  has a French entry with the same placeholders, no French entry is stale, and a pseudo-language
  bracketing every translated string is run through every screen: any visible text left unbracketed
  bypassed `L` and fails. New text: wrap it in `L[...]`, add its French, and the test tells you if
  you forgot either.
- **`Glass.lua`** (#71): one line, `Gnomesweeper.Glass = LibStub("LibGlass-1.0"):New()`, this
  addon's instance of **LibGlass-1.0**, the embedded material (see "The glass material" below).
  API, dot-called: `Glass.Apply(host, "large"|"small")`, `Glass.Font`, `Glass.Bar`, `Glass.Sheen`,
  `Glass.Mask`, `Glass.ContentLevel`, `Glass.Inset`.
- **`Board.lua`** (#2, done): **the game, pure Lua, no WoW API at all** — and `tests/test_board.lua`
  loads it with every global but a few builtins forbidden, so it stays that way. Everything else is
  a view on it. The header comment is the API; in short:
  - `Gnomesweeper.Board.New(w, h, mines, opts)` returns a board, or `nil, why`. `opts`:
    `rng(n)` (1..n), `safeZone` (`"area"`/`"cell"`), `questionMarks`. `Board.PRESETS` /
    `Board.PRESET_ORDER` hold Beginner, Intermediate, Expert.
  - `b:Reveal(x, y, now)`, `b:Chord(x, y, now)`, `b:ToggleMark(x, y)` each return the **changed cells**
    (unique row-major indices, `{}` for a no-op): repaint exactly those.
  - `b:Cell(i)` → `{state, count | mine, exploded, wrongFlag}`; `b:Index(x, y)`; `b:State()`
    (`ready|playing|won|lost`); `b:FlagsLeft()`; `b:Elapsed(now)` (active seconds, uncapped);
    `b:Pause(now)` / `b:Resume(now)`; `Board.DisplaySeconds(t)` (whole, capped at 999).
  - The clock is the caller's: `now` is always passed in (use `GetTime()`), and `Reveal`/`Chord`
    error without it.
  - `Board._test.FromLayout(rows)` builds a board from text rows (`*` = mine) already past its first
    reveal; tests only.
- **`Layout.lua`** (#3): the window's geometry as **pure functions**, loaded in tests with every
  global forbidden like `Board.lua`: `Layout.Size(cols, rows)` (a minimum chrome width, the board
  centred, 24-unit tiles), `Layout.FitScale` (never more than 95% of the screen; the screen is
  UIParent's size, so a UI-scale or resolution change moves it), `Layout.FormatTime`,
  `Layout.ValidPos` / `Layout.ClampPos` (a saved position is the window's top-left corner in
  **UIParent units**).
- **`Skin.lua`**: every texture and colour in one table (`Skin.TEXTURES`, `Skin.COLORS`), so art
  swaps never touch logic. The art is **ours, in `Media/`**: generated by script (`Tools/make_tiles.py`,
  `Tools/make_ui.py`), the ready face cut from the logo (`Tools/png_to_tga.py`), and the generated
  art of #12 (the expressions, the title lettering, the laurels: `Tools/export_art.py` from
  `Media/Source/Generated/`, `Media/README.md`). **On the board, WoW's bomb (133709) and our pennant**:
  the generated mine and flag read worse at tile size (owner), and are staged. The bomb and the
  settings gear are the client's (`docs/ASSETS.md`). **Two board themes (#14, owner)**: `Skin.THEMES` / `THEME_ORDER`, **Classic** (the
  default, `make_tiles.py`'s tiles) and **Modern** (the generated ice-blue tiles, `tile_modern_*`); only
  the three tiles change (both keep the bomb, the pennant and the number colours), and what's drawn over
  them follows (the hover ring, the burst, the "?": light ADDed on Classic, dark BLENDed on Modern's pale
  tiles, where added light washes out). `GnomesweeperDB.theme`,
  the "Board" choice in Options; `Grid.SetTheme` repaints the tiles in place, the game untouched.
  `Skin.FACE` maps each game state to its expression;
  `Skin.TITLE_CROP` crops the lettering to its drawn part. `Skin.RARITY` has WoW's
  item-quality colours and `Skin.DIFFICULTY_QUALITY` maps Beginner/Intermediate/Expert to
  uncommon/rare/epic (`Skin.DifficultyColor(key)`); **legendary is held back** for a much harder
  level some day (#18). The mascot shows the game state by her expression (`Skin.FACE`, #12) and a
  ring coloured by state (`Skin.FACE_RING`); nothing is drawn over her (the sparkle and soot that
  stood in for the expressions are gone). `Skin.ASPECT` gives the wide textures' shape (the title, the
  laurels; `Skin.LAUREL_CROP` crops the laurels to their drawn branches). `Skin.NUMBER_COLORS` has the 1-8 colours.
- **`Widgets.lua`**: the Liquid Glass controls: `GlassButton` (a dark glass body, a rim that takes an
  accent colour, a hover glow, a pressed state), `IconButton`, `FaceButton` (the mascot in her ring),
  `GlassPanel`, `Tip`. Baked textures, 9-sliced for the wide buttons; **a small square is never
  sliced** (its corners would meet). Methods we add are lower-case (`b:setAccent`), so none can
  collide with the client's. A `GlassPanel` has a near-opaque, masked backing under its glass body (a list over the
  HUD must not show it through), the difficulty list sits at window level +30 (above the result
  overlay's rim at +25), and a glass button clears its pressed look if it hides before the release.
- **`Input.lua`** (#4): mouse gestures to actions, **pure** (every global forbidden in its test).
  `Input.New({reveal, mark, chord})` then `g:Down(tile, button)`, `g:Up(tile, button, inside)`,
  `g:Cancel()`. Every action fires from a **release**, once. Left, right or middle pressed and
  released on the same tile: reveal, mark, chord. Left+right (either order) latches a **chord** that
  fires on the first release if it is on the tile both were pressed on, and consumes both releases.
  A release off the tile, on another tile, or with no recorded press does nothing. The click-order
  matrix is `tests/test_input.lua`.
- **`Grid.lua`** (#4): the board view. `Grid.Attach(parent, action)`, `Grid.Rebuild(board)` (a new
  game), `Grid.Refresh(list)` (repaint exactly the cells an action changed), `Grid.SetInteractive`,
  `Grid.Cancel`. Tiles are **pooled** `Button`s (Expert is 480: created once, up to the largest
  board seen, then reused and hidden; never per game). A tile has a background (one of three
  **shared baked textures**, covered, revealed, exploded, from the board's theme: Classic's from
  `Tools/make_tiles.py`, Modern's generated) and a hover
  glow up front; its flag/bomb icon and its number are created the first time it needs them. **No
  `Glass.Apply` per tile**: it makes 6 textures, a mask and a frame per host, and its sliced mask
  is measured to fail on small squares. **The new-game wave (#43)**: `Grid.Shuffle()` re-covers the tiles
  in a diagonal wave from the top-left (each fades in and drops `SHUFFLE_DROP` units), `SHUFFLE_SPREAD`
  + `SHUFFLE_FALL` = three seconds, the arm's sound (both start on the click), from one `OnUpdate` that exists only while it runs; a press during it
  finishes it and isn't a click, and a rebuild or the window closing finishes it too. Only the player's
  new game plays it (`playerNewGame` in Window: the face, Play again, Try again, with the arm's sound).
  Mouse: `OnMouseDown`/`OnMouseUp` only, **never `OnClick`**
  (one dispatch path); `upInside` from the client, `IsMouseOver()` when it isn't passed.
- **`Models.lua`** (#21, on #20's measurements in `docs/MODELS.md`): live creature models in
  `ModelScene`s, on AltStable's recipe. **Display IDs, never `SetCreature`**; never a model per tile;
  everything degrades to the 2D art. **The end panel's model, on its left** (owner: "put it on the
  left and increase the width of the dialog"; a bomb over the field didn't fit): `Models.CAST` says
  who plays what as timed `steps` ({ animation, seconds [, lift] }; a step without seconds is held;
  timed because an actor has no animation-finished event). The **wipe**: the
  Walking Bomb (6977) going off (death, 1, particles on), then its dead pose (6), held, `lift` 24 (its
  wreckage lies lower than it stood, below the panel in game; the camera moves, not the actor). The
  **win**: Tally (3124) cheering (68, once: a jump-and-cheer loop didn't read in a frame), with her
  voice, the female gnome's /cheer (`Sounds.KITS.win` 2847); on a new best her cheer waits for the
  voice after the fanfare (`h.play(key, onFail, delay)`, `Sounds.BEST_DELAY`). Its box is drawn `Models.HEIGHT` (104, standing on the panel's floor:
  118 stood taller than the old panel) units tall in a
  `Models.FRAME` (180) scene centred on its column (a model drawn past its scene is cut off: in game a
  96 scene sliced the bomb's sphere, and a 120 one its fuse and blast, which reach past its box; the
  spare room is empty and may reach past the panel). `Models.Slot(parent, level)`: `h.play(key, onFail)`, `h.stop()`, `h.playing`,
  `h.scene`; the actor is cleared and the scene hidden before each load; `onFail` runs at once (the
  **"3D models"** setting off, `GnomesweeperDB.models`; no `ModelScene`; the display refused) or
  after `Models.WAIT` (0.5 s) without a box. **Sized from its measured height** (`Models.CAST[..].height`), never the
  live box: `GetActiveBoundingBox` follows the animation pose (the bomb's grew 3.91 to 6.00 as it went
  off), so a size from it changed between a `/reload` and a reopen. The box only says the model is in. In Window, `ui.slot` lives in the end panel at its
  content level, standing on its floor. `dressEnd(col)` lays the panel out after the owner's mockup
  (gpt-6-astra's two concepts, kept "cohesive", owner): with a `MODEL_COL` (100) column parted by a
  thin line, the panel `PANEL_MAX` (340) wide or as wide as the window allows; the title centred in
  the words' column with a **subtitle** under it ("One more try?" / "Not a hair out of place."), the
  buttons spanning the column, the main one (Try again / Play again) **filled blue** with no glow
  (`b:setPrimary`, Widgets), "See the field" and "Best times" styled alike; without a model the
  same, centred. **A dialog over the window** (the owner's review): the window under it dimmed
  (`ui.dim`, 35% black, masked to the window's glass, level +14, no mouse), `PANEL_MARGIN` (14) from
  the window's edges, a deeper near-opaque navy (`C.panelBg`), less grain, a darker shadow, a clearer
  rim (LibGlass's region fields). **A win's time is the main result**: a quiet "TIME" (`L["Time"]:upper()`), the time
  big (28), then the best that stands, or "Personal best!" (14 pt, shorter than "New personal best!", which ran
  past Beginner's column) with the **laurels as a small badge**
  beside it (no longer a wreath around the time) and, quieter, "Previous best: 01:08.8" and
  "58.9 s faster". The win
  title is **"Clean sweep!"** (was "Field cleared!"; the French keeps "Champ déminé !").
  `Window.EndModel()` starts the model, and `onFail` lays the panel out again without it. The
  panel stops its model when it hides and starts it when it shows (the client hides children with
  the window: a reopened panel replays it). The probe's **`/fp sweep bomb`** replays the panel's model.
- **`Window.lua`** (#3, done; #4 and #5 build on it): the glass window, built **lazily** on the first
  `/gsweep`. It owns the current game (`Window.game`, a `Board`) and is the only thing that creates
  one: `Window.NewGame(preset)`, `Window.Open(preset)`, `Window.Toggle()`. Its parts:
  - Title bar (name and tagline, no portrait: the mascot is the HUD's face), then its icons: the
    **speaker** (the Sounds setting, #55: greyed under the red slash when muted), the music
    note, the trophy for the best times, the **?** (its tooltip is how to play: every click, clearing
    around a number, the gnome), the settings gear (#8),
    close), a difficulty
    button in the difficulty's **rarity colour** with a small **hand-rolled** list (not Blizzard's
    dropdown API, which no sibling has measured on Forever; each row gives the name and
    `9x9 · 10 mines`, built from `Board.PRESETS`, and the current row has a bar down its edge; the list
    closes on an outside click by polling `IsMouseButtonDown` in an OnUpdate that exists only while it's
    open), the HUD strip (mines left, the mascot = a new game, the clock). The strip's width is capped
    (`Layout.HudWidth`) so the three stay together on Expert. A dark backing under the glass keeps the
    scenery from competing with the board.
  - **`Window.Dispatch(kind, i)` is the controller**, the one place the game is acted on: it asks
    the board (`Reveal`/`Chord`/`ToggleMark` at `game:XY(i)`, with `chordOnLeft` turning a left click
    on a revealed number into a chord), has `Grid.Refresh` repaint the changed cells, refreshes the
    HUD, and turns the hover glow off when the game ends. #5's overlays hang off `Window.win` and
    start from the state `Dispatch` leaves. `Window._test.ui` exposes the widgets to tests, and
    `Window._test.SetGame(board)` swaps in a hand-built board.
  - **The clock is active time:** hiding the window calls `game:Pause`, showing it `game:Resume`.
    An `OnUpdate` redraws the clock only while a game is in progress.
  - **Fit:** `Window.Layout()` runs on a new game, on every show, and on `DISPLAY_SIZE_CHANGED` /
    `UI_SCALE_CHANGED`. The window is moved by dragging, saved as `GnomesweeperDB.pos`, and clamped
    back on screen when restored. `/gsweep reset` forgets it.
  - **The end of a game (#5):** the mascot follows `game:State()` (`ui.face:setState`, set in
    `Window.Refresh`). The action that ENDS a game (a state change in `Dispatch`, not just a finished
    state) calls `Window.ShowEnd()` (with a model on its left, `Models.lua`, #21): one overlay frame, built on first use and re-dressed each time,
    centred on the board, above the tiles (so the board under it takes no clicks; the Board no-ops
    after the end anyway) and under the difficulty list. Cleared: gold title and rim, "Time mm:ss",
    "Play again". Wipe: red title and rim, "Try again". Under a win's time: **"New personal best!"**
    in gold, or the best that stands ("Best 00:42"), from `Scores` (#7). **"See the field"** (and a click on the
    panel) puts the overlay away, `Window.DismissEnd()`, and the result stays in the footer as a
    **result bar** with its Play again / Try again button, in place of the controls; the finished
    board is untouched. It does not come back on later clicks, and a new game (the button, the face,
    the difficulty list) clears both. The burst, the smoke and the fireworks are `Effects.lua`'s (#10).
  - **A difficulty change asks first when there's something to lose (#32, owner: "a reveal beyond
    the first, or any flag"):** a flag on the board (read from it, so a flag taken off again doesn't
    count; a board not started yet counts too), or a second reveal or chord (`reveals`, counted in
    `Dispatch`). The list then shows "Start Expert? This game will be lost." with Start / Keep game
    (`askFor`); anything that closes the list cancels (an outside click with any button), and so does
    the game ending. A first reveal
    alone or a finished game switch at once. `chooseDifficulty` decides for both the list and
    `/gsweep <difficulty>`.
  - **The first launch's pointer (#45, owner: a glass callout):** above the face with a gold arrow
    down, "Click the gnome for a new game..." and Got it; `GnomesweeperDB.seenFaceTip` is saved when
    it shows. It goes on Got it, the face, the difficulty button (it covers it), or the window closing,
    and it is one of the floating panels (the list or Best times put it away).
  - **The clock against your best (#46, owner: colours and a flash):** `Layout.ClockState(elapsed, best)`
    (pure; the window shows `normal` before the first reveal and after a new best): `normal`, `near` (the
    last 25% of the best, at most the last 10 s: yellow), `last` (the last
    3 s: yellow and **flashing**, `Effects.Flash`, only in play), `over` (past it: red, when the 8456
    alert plays, on the same threshold). WoW's countdown colours (`CLOCK_COLOR`). `paintClock` runs on each
    clock tick and refresh and touches the clock only when its look changes; the colour stays after
    the end, a new game or resetting the best times clears it.
  - **Hide in combat (#37, a setting, on by default; `/gsweep combat`):** `PLAYER_REGEN_DISABLED` hides
    the window (the clock pauses, a press is cancelled, the list goes, the music stops, as any close)
    and records `Window.combatHid = shownCount`; `PLAYER_REGEN_ENABLED` brings it back only if it
    still matches (the player didn't show or close it meanwhile). Opened mid-fight, it stays until the
    next fight. The window is never protected: with the setting off it works in combat.
  - **The footer:** "Choose a tile to begin." (ready only), `Left-click: Reveal     Right-click: Flag`,
    `Middle-click: Clear around number`. (The **?** that explains clearing moved to the title bar.)
  - **Scale:** `/gsweep scale 0.5 to 1.5` (or `reset`) sets `GnomesweeperDB.scale`; `Layout.FitScale`
    still keeps the window inside 95% of the screen, so the scale wanted and the scale shown can
    differ, and the command says so.
  - **No measuring command ships** (#87): timing the board and logging the tiles' input are the
    probe's `/fp sweep perf` and `/fp sweep input` (`Tools/GnomesweeperProbe`, below).
- **`Options.lua`** (#8): the settings. `Options.ITEMS` lists them (question marks, the first-click
  rule, left-click clearing, the window scale; sounds #9, music #22, models #21 and hiding in combat
  #37 join it with their issues). **`Options.Set(key, value)` is the one place a setting changes**: it
  checks the value (refused: nothing changes), saves it, applies it, and refreshes the page. The slash
  commands go through it too. Question marks and the first-click rule are part of a board: they apply
  from the next game, and a board nobody has touched (every tile covered: no reveal, no mark) is
  replaced at once. The same value again does nothing. **Reset best times...** on the page (owner)
  forgets every best and count (`Scores.Reset`): the first click only arms it for `RESET_WINDOW`
  (5 s), a second resets (no popup: none measured on Forever); `Window.ScoresReset` drops the best
  to beat.
  **The one place to set them is Options > AddOns > Gnomesweeper** (owner's call: guild scores and
  more are coming, and a panel in the window would outgrow it); the gear and `/gsweep settings` open
  it (`Options.Open`). It is GlassUnitFrames' recipe: a canvas registered at `PLAYER_LOGIN` (its controls on a
  scroll frame's child, `UIPanelScrollFrameTemplate`, since the settings outgrew the canvas), built on
  its first show and **hidden at creation** (or its first show is blank: measured), Blizzard's check/radio/button templates with the client's own
  art as the fallback (`API.SafeFrame`). **Sub-pages** go under it, registered right after it, in
  order (GlassRaidFrames' Click-casting way): **About** (version from `API.AddOnVersion`, "dev"
  unpackaged; how to play; **links** to CurseForge, GitHub and "Report a bug" (the issue templates) in
  read-only edit boxes to copy from,
  `Options.LINKS`; the commands from `GS.HELP`). **The recipe is
  shared**, for every Forever addon: the porting guide's "An Options page with sub-pages and an About
  page" (update it there when something new is measured here). Neither
  page is a named frame (no globals). Showing the page never builds the game window: a size set there
  is saved and used when the window is built (`Window.SetScale` doesn't build it).
  **Blizzard's `SettingsPanel` is in the HIGH strata and our window in FULLSCREEN_DIALOG, above it**:
  while it is open our window steps aside (hidden, so its clock pauses) and comes back when it closes,
  if it was open and the player didn't show or close it meanwhile (`Window.shownCount`); that is
  hooked on `SettingsPanel` itself, so it also holds when Settings is opened from the game menu.
  **Asking for the board while Settings is open** (`Window.Open`/`Toggle`: `/gsweep`, the key, the
  compartment) doesn't draw it over Settings: it opens when Settings closes (`Options.ReturnAfterSettings`).
  The best times, the list's column and the tooltip show the **current game's** first-click rule, so
  a rule changed mid-game shows with the next game, the one it applies to. `Window.Floating(frame)` keeps the difficulty list and the best times one at a
  time and closes them with the window. A screen or UI-scale change refreshes the page (the size note
  says when the window is shown smaller to fit).
- **`Libs\`** (#40): LibStub, CallbackHandler-1.0, LibDataBroker-1.1 and LibDBIcon-1.0 (MINOR 56),
  and ChatThrottleLib v32 (#15, public domain, copied from AltStable: paces the guild's messages),
  **copied from `..\GlassMiniMapBar\Libs`** (owner's decision: the standard minimap button, which every
  collector picks up). Never edited here. **Not loaded in tests**: `tocFiles()` skips `Libs\` (pass
  `true` for all), and the stub's `WoW.fakeLibs` makes the real LibStub (the one LibGlass brings)
  answer these two names with recording fakes (`WoW.ldb`, `WoW.ldbi`). **`Libs\LibGlass-1.0\` is not
  one of them**: it is gitignored, fetched by the packager (below).
- **`Minimap.lua`** (#40): the minimap button, a LibDataBroker launcher (the mascot's face) shown by
  LibDBIcon, registered at `PLAYER_LOGIN`. **Left-click opens or closes the board, right-click opens
  the settings.** Its position and shown state are LibDBIcon's own table, `GnomesweeperDB.minimap`
  (made at `ADDON_LOADED`, replaced if damaged). Showing it is a setting ("Minimap button", and
  `/gsweep minimap`), through `Options.Set` (an item with `get`/`set` keeps its value outside
  `GnomesweeperDB[key]`). Without the libraries there is simply no button.
- **`Bindings.xml`** (#23): a key to open or close the board, in Key Bindings > **Gnomesweeper**, a
  section of its own (`category="Gnomesweeper"`, as Leatrix Maps does: **measured**, a binding with no
  category lands in "Other" and a `header` there shows as a raw `HEADER_` row);
  `BINDING_NAME_GNOMESWEEPER_TOGGLE` in `Gnomesweeper.lua`. Not in the
  TOC: the client finds it by name; deploy copies root `.xml`. **The addon compartment** (the default
  minimap's addon list, `Blizzard_Minimap/Mainline/AddonCompartment.lua` in the forever source): the
  TOC's `AddonCompartmentFunc` names `Gnomesweeper_OnAddonCompartmentClick`, which clicks like the
  minimap button (`Minimap.Click`: left toggles, right opens the settings), and `...FuncOnEnter/OnLeave`
  show the same tooltip (no drag line). The TOC's `IconTexture` is her face (`Media\face_mascot`), so the
  compartment, the AddOns list and the minimap button match.
  **Measured (70205):** `AddonCompartmentFrame` is the client's, shown in `MinimapCluster` as a small
  16x16 button with the addon count (easy to miss), and Gnomesweeper is in its `registeredAddons`.
- **`Effects.lua`** (#10): the celebrations, all client `AnimationGroup`s on a few textures (no OnUpdate
  of ours), each built once with `play`/`stop`/`isPlaying`. **The burst**: the gold starburst turning
  behind the face while a win shows (`Window.Refresh`): no longer a spinning starburst (owner: harsh); a
  gold ring ripples out once and a soft glow (`Media/fx_glow`) breathes, the spell-proc glow's rhythm. **The smoke**: three puffs (`Media/fx_smoke`,
  `Tools/make_ui.py`) rising from the tile that went off, looping while the wipe shows. **The pulse**:
  the overlay's bigger "New personal best!" line (`o.newBest`, 16 pt, gold, swelling to 110%; the quiet `o.best` keeps
  "Best 00:42"). **Fireworks** on a new personal best (the owner's idea): seven bursts in gold, the
  difficulty's rarity colour and white, at random places over the board, staggered, with kit 8569;
  a **Fireworks** setting (on). The effects sit on `ui.fx`, a frame at window level +12: over the
  tiles, under the end overlay. **The surprised face**: `Grid.Attach`'s third argument tells Window
  when a tile is held (the first button down, the last up, or `Grid.Cancel`), and the face
  `setPressed`s while the game can be played: her surprised face, `Skin.TEXTURES.facePressed` (#12), kept
  at least `Widgets.FACE_PRESS_MIN` (0.35 s) after a quick click so it can be seen (owner); the window
  closing lets go at once.
  **The mascot moves (#48, level 1)**: `Effects.Mascot(ui.face.face)`, four groups on the face *texture*
  (the button and ring stay still): a bounce on a win and a shudder on a wipe (from `Dispatch`, on the
  action that ends the game, only if shown), a nod on the player's new game (`playerNewGame`), and a 2%
  breath every ~5 s while a game is played (`Refresh`; a REPEAT group, the rest an
  end delay on its last animation). A one-shot stops the rest; the breath resumes after it if wanted.
  **She only moves where she can be seen**: the handle checks `face:IsVisible()` itself (the window shown
  and the UI not hidden with Alt+Z), so no caller has to.
  `NewGame`, `SetGame` and the window closing stop her. Frames (level 2) and a 3D gnome (level 3) wait
  on art and #20/#21.
  The animation methods are the dump's
  `SimpleAnim*API`; `test_methods` checks each against its own type's or `Animation`'s.
- **`Sounds.lua`** (#9, #22): the effects and Gnomeregan's music. **Effects** are client sound
  kits played with the global `PlaySound(kit, "SFX")` (the game's sound toggle and volume apply;
  `PlaySoundFile` refuses game paths here, and `C_Sound.PlaySound`'s second argument is an enum, not
  a channel). `Sounds.KITS` holds the picks (`docs/SOUNDS.md`, all measured to play): a reveal or
  chord clicks, a flag on and off each click, a win congratulates (no click on top), a wipe is the
  bomb and then, after `WIPE_DELAY`, a gnome's last words (two `PlaySound`s at once overlap), the
  face / Play again / Try again press the big red button. **Voices follow the character's sex**
  (`UnitSex`: the wipe cry, and a greeting on the first open of a session). The clock passing the
  best to beat (its time when the game started) plays an alert, once a game. An action that changes nothing is silent. A new game or the window
  closing cancels a sound still waiting (`Sounds.Cancel`). `Window.Dispatch` calls `Sounds.Action`.
  **Music**: `PlayMusic(53189)` replaces the zone's music; **one check** (the setting on, the window
  shown, not in combat) runs whenever any of them changes (`Sounds.UpdateMusic`: the window's
  show/hide, `PLAYER_REGEN_*`, a setting), and `StopMusic()` only for music this addon started.
  Off by default. The title bar's **note** button (greyed under a red slash when off) and the
  settings change the same value. Auditioning the candidates by ear is the probe's `/fp sweep sounds`.
- **`Tools/GnomesweeperProbe`** (#87): **the developer probe, a ForeverProbe module, never packaged**
  (`.pkgmeta` ignores `Tools`, and CI fails on a `Tools/` path in the zip). The owner's rule: **no
  probe ships in a release**, and the shipped addon keeps no probe code and no hook for one: the
  module reads it through its public functions and `_test` seams, and wraps `Window.Dispatch` /
  `Grid.Refresh` only while `/fp sweep input` is on. `## Dependencies: ForeverProbe, Gnomesweeper`;
  `/fp sweep` lists its commands; its lines go to the `/fp` console and `GnomesweeperProbeDB.log`,
  never chat, and what it measured to `GnomesweeperProbeDB` (`assets`, `models`, `sounds`). The addon
  drops the old `assetProbe` / `modelProbe` / `soundProbe` / `guildProbe` / `inputLog` keys from
  `GnomesweeperDB` at load. Deploy: `Tools\deploy.ps1 -Probe` / `-ProbeOnly`, through ForeverProbe's
  `deploy.ps1 -Module`, which checks the module and stamps its commit; `docs/FOREVER-PROBE.md`
  has the commands and the results. **Diagnostics the live code writes stay**: `socialLog` and
  `musicLog` (owner: not probes). English (a probe).
  - `Core.lua`: `bomb` (the end panel's model again), `perf` (an Expert build, a first reveal, a loss
    and ten difficulty switches timed on a scratch board, then the game put back), `input` (every
    tile press and release with `upInside` and `IsMouseOver`, and what each action did), `sounds`
    (every candidate kit, `SOUND_GAP` apart, then the music under the addon's rule: the board shown,
    not in combat; again to stop), `guild` (phase 0: every way the client names this character, a v1
    `P` message to the guild and its echo, `Ambiguate`'s answers; a guildmate's message logged by its
    shape only).
  - `Assets.lua` (#6): `assets`, a contact sheet of every `Skin.TEXTURES` entry with its name and
    kind (`media` = ours, `path` = a client path, `fileID` = a client ID). Only a path can be judged
    by the client (`GetFileIDFromPath` answers nil for one it lacks); our files and file IDs are
    judged by eye (getters echo nonsense IDs).
  - `Models.lua` (#20): `models`, a sheet of every candidate creature model in `docs/MODELS.md` (its
    `ModelScene`, on AltStable's recipe: far camera, narrow lens, scaled from its box), each cell
    saying how long its bounding box took or "no box in 3s"; the player both ways (an actor's
    `SetModelByUnit("player")`, and a `DressUpModel`'s `SetUnit("player")`). Clicking one opens the
    **viewer**: the body, a head crop at the face button's 44 units and a bigger one (the head raises
    the **camera**), `<` `>` through `ANIMS`, ~20 named animation numbers, particles on or off.
    `modelperf`: frames over the open board for 5 s, then 5 s with a head on the face and a bomb over
    the tiles (scenes of the probe's, drawn over them, never parented to them), counted from when
    both have loaded; a run is dropped if the board closes. A scene is cleared and hidden before each
    load (an actor switching models may answer with the old box); an absent display (`false`) ends
    its load at once.
- **`Guild.lua`** (#15, `docs/SOCIAL.md`): the guild's best times as **pure** Lua (every global but
  `tonumber` and a few builtins forbidden in `test_guild.lua`): the v1 wire format (`Encode`/`Parse`, the
  exact grammar, a malformed message dropped whole, the longest legal `B` 205 bytes), the one
  eligibility rule (`Cs`: whole centiseconds, 1 s to ~27 h), the one order (`Better`: cs, at, key),
  `Merge` (the better per category; a missing category deletes nothing), `Prune`, `Ranking` (ours
  merged in), `Key`/`Display`. **Numbers go out with `%.0f`, never `%d`**: Lua 5.1's `%d` is 32-bit and
  an epoch past 2038 overflows it (measured: 9999999999 printed as -2147483648).
- **`Toast.lua`** (#17): the guild-best card: a `GlassPanel` on `UIParent` at the board's strata
  (FULLSCREEN_DIALOG) and above it (level 200), near the
  top of the screen (the board open or not), her laughing face and a line; it **stays until it's clicked**
  (owner: no timeout), and the click shows the next; built on first use. `Toast.Show(text, onDone)`, `Toast.Hide()` (no `onDone`).
  `Social.lua` decides when: a guildmate's `N` strictly faster than every time known in that category
  (the guild's and ours), decided before it's merged and rechecked when shown, once **synced** (a `B`
  or an `N` heard this session and `SYNC_WINDOW` since our first query, derived from the replies'
  timings: silence never counts); the text names the single-safe-tile rule; at most 3 waiting (one a
  fight interrupted is kept over unseen ones); never in combat (tracked from the REGEN events, as
  Sounds: `PLAYER_REGEN_DISABLED` hides one showing and puts it back first); a guild change clears them
  (a moment without the guild's name isn't one); the "Guild best toasts" setting (`guildToasts`, on) turned off clears them
  (`Social.SettingsChanged`, from `Window.SettingsChanged`).
- **The `R` message (a reset), `1	R	<at>`:** "Reset best times" clears this account's own bests and
  sends `R` with the reset's time; every online guildmate drops that character's records **from before
  it** (`Guild.Forget`: a win after the reset survives any message order) and its toasts from before it.
  A refused `R` stays pending (restored by `send()`'s failure path, at once or through ChatThrottleLib's
  callback), and it also goes when the guild becomes known through `PLAYER_GUILD_UPDATE`. **Order:**
  every message goes at ONE ChatThrottleLib priority (`Social.PRIO`; the library is first-in, first-out
  within a priority, not across), and a pending `R` is sent before any new `N` or `B`, so a guildmate
  gets the reset before any post-reset time. **A sent `R` is always followed by a `B`** of this
  character's current bests: a refused `R` may have let a slower post-reset `N` through (dropped against
  the old best), and the retried `R` + `B` puts it right (real ChatThrottleLib, replayed into a second
  instance: `test_ctl`). **The receiver keeps the reset as the member's cutoff**
  (`entry.resetAt`, kept even when the entry is emptied): `Guild.Merge` refuses any record from before
  it, so a late message can't bring an old best back. The reset is account-wide,
  so each other character of the account sends its own `R` at its next login, once
  (`social.resetAt` / `resetSent`). Older clients ignore `R` as an unknown type.
- **Keys are names, never realms (#98):** since the 2026-11-20 server hotfix the client hides the
  realm (`GetRealmName()` is `""`, on purpose). A member's key is the full name the guild sends
  (`Guild.Key(sender)`, a `-Realm` dropped), ours `API.PlayerFullName()`, a guild's its name. A
  `social` table at version 1 (keys `Name-Realm`, `Guild-Realm`) is migrated once on its first read
  (`Guild.Rekey`, `Guild.Join`: every key of a name joined at once, the latest reset applied as the
  cutoff BEFORE the better time is chosen, the latest `seen`, damaged values dropped). A late `N` from
  before a member's reset toasts nothing (Merge refuses it anyway). `API.RealmName()` is the
  realm or nil, never an identity.
- **`Social.lua`** (#15, `docs/SOCIAL.md`): the live half. **Each character's own bests**
  (`GnomesweeperDB.social.mine[memberKey]`, beside the account's `scores`, seeded once from the records
  this character set, by its full name); `Social.RecordWin` (called by Window **before** `Scores.Won`, or the
  seeding would read the win it's recording) updates it and sends an `N`. A `Q` once a session at login
  (5 s after the first `PLAYER_ENTERING_WORLD`) and from the Guild tab when stale, at most one a minute;
  a received `Q` schedules ONE `B`, deferred 1-6 s and past a minute after our last reply, coalesced,
  never dropped. Received `B`/`N` (GUILD only, our own echo dropped) merge into
  `GnomesweeperDB.social.guilds[guildKey][memberKey]`; members silent 30 days are pruned at login; a guild
  change cancels the pending reply (the guild first known at login is not a change), and the login
  query **retries every 5 s for up to a minute** while the guild isn't known (after a `/reload` on this
  beta its name can come late, with no `PLAYER_GUILD_UPDATE` after). **`GnomesweeperDB.socialLog`**
  (the last 60 lines) records the login, each query and its result, guild events, every message, and
  each toast decision with its reason; the probe's `/fp sweep guild` also reports the toasts' state. Sends go through **ChatThrottleLib** when
  loaded; a refused send (at once, or later through its callback) doesn't count as made and is kept in
  `Social.lastFailure` (the probe reports it). Window calls `RecordWin` in a `pcall`: the guild layer
  can never cost the account's best. Reading never creates the table, except a record of this
  character's seeded from the scores, kept at once (a preview could be lost to an alt's new best). Reset best times clears `mine`. **The Guild tab** (Window's Best times: You |
  Guild): per difficulty the guild's best to the tenth, who and when, "you: 2 of 5", the top 5 in a
  row's tooltip, the guild's name at the bottom; it refreshes when a time arrives
  (`Window.SocialChanged`). Phase 0's probe is the module's `/fp sweep guild` (#87). **Measured (70205):** the guild
  sender is the full name with the surname and **no realm** (`"Kaleid Sumner"`), `Ambiguate` is a no-op,
  `UnitFullName`'s second answer is the surname, and `GetGuildInfo`'s 4th is the guild's own realm
  (`docs/SOCIAL.md`, "Identity"). The stub's `C_ChatInfo` echoes a GUILD message from `WoW.addonSender`,
  `"Fizzle Sprocketwhistle"` as measured.
- **`Scores.lua`** (#7): personal bests, **pure** (every global forbidden in its test); the window
  hands it the saved table and the record. **`GnomesweeperDB.scores` is a contract once released**
  (the leaderboards, #15, build on it): `{ version = 1, [category] = { best = record, played = n,
  won = n } }`, `category = difficulty .. ":" .. ruleset` (`area` or `cell`, the first-click safe zone:
  the two starts aren't comparable), `record = { time = precise active seconds, at = time(), name =
  full name with surname, realm (only when the client gives one: hidden since 2026-11-20, #98) }`. Shown seconds are derived, never stored; a tie keeps the
  **earlier** record. **played** counts on a game's first successful reveal (abandoned games count),
  **won** on the win. The window (`recordScores` in `Dispatch`, before the refresh) takes the category
  when the board is made, so a setting changed mid-game can't misfile it. Reading never creates the
  table (opening the window leaves the SavedVariables alone). Shown: the end overlay and result bar,
  a best-time column in the difficulty list, and the difficulty button's tooltip (best, who, won of
  played), and the **best times panel**: the trophy or `/gsweep scores` (`Window.ShowBests`) opens a
  `GlassPanel` at window level +30 (like the list; opening one closes the other) with every
  difficulty's best, who and when, and won of played, under the current first-click rule (it says
  which). It works whatever the game is doing, refreshes whenever a game starts or ends, and closes
  with the window. When a win doesn't beat the best but reads the same whole second, the overlay
  and the result bar show **tenths** on both (`Layout.FormatTenths`), so it can't look like a tie.
  The list's best column is filled when the list opens, not on every click. `Window._test.SetGame(board,
  category)` keeps no scores unless given a category.
  `API.PlayerFullName()` (Compat, lifted from AltStable) adds the surname. Social leaderboards
  (guild/friends/Battle.net) are milestone 4.
- **`Gnomesweeper.lua`**: the entry point — `GnomesweeperDB` defaults at `ADDON_LOADED`, slash
  commands. Loads last.

## Game rules (decided — don't re-litigate without the owner)

Windows XP Minesweeper is the baseline (see `docs/REFERENCES.md`):

- Presets: **Beginner 9×9 / 10**, **Intermediate 16×16 / 40**, **Expert 30×16 / 99**; Custom later.
- A board is `w, h ≥ 1` integers with `0 ≤ mines < w·h`; anything else is rejected.
- **Mines are placed on the first successful reveal**, never on the clicked cell. Default safe
  zone: the clicked cell **and its in-bounds neighbours** (5 at an edge, 4 in a corner), so the
  first click opens an area. When the mines don't fit outside that zone, it falls back to the
  single cell. An option narrows it to XP's single cell. Flags placed before the first reveal don't
  influence placement. Placement samples **without replacement** from the eligible cells (no retry
  loop) through the injected `opts.rng(n) → 1..n`. A board is reproducible from the same rng,
  options and first-reveal cell.
- Flood fill is an **iterative queue**, never recursion.
- Flags block reveal, flood fill and chord; question marks behave like covered cells for all three.
  Marking a revealed cell, and every action after a win or loss, does nothing.
- **Chord** on a revealed number whose adjacent flags equal it reveals the other neighbours; a
  wrong flag loses. A chord anywhere else (covered, marked, zero, unsatisfied) does nothing.
  Triggered by middle-click, by left+right, or by left-click on a satisfied number (an option).
- Right-click cycles covered → flag → (question mark, if enabled) → covered.
- Mine counter = mines − flags, may go negative.
- **Timer:** starts on the first *successful* reveal (not marks, not a no-op chord) and freezes on
  win or loss. It counts **active time**: the model has `Pause(now)` / `Resume(now)`, and the window
  pauses while it's hidden. Scores keep the precise, uncapped time; only the display caps at 999 s.
- Win when `revealed == cells − mines`; remaining mines get auto-flagged.
- Loss: the clicked mine shows exploded, other mines revealed, wrong flags crossed.
- Every action returns the changed cells as **one table of unique row-major indices** (`{}` for a
  no-op), including auto-flags and everything a loss reveals. The view repaints exactly those.

## The glass material

The material is **LibGlass-1.0** (#71), an embedded LibStub library (`..\LibGlass`,
github.com/Spotnick2/LibGlass, public, MIT) that every glass addon embeds. Its repo owns the code,
its textures, their generator (`Tools/make_textures.py`) and the write-up
(`docs/GLASS-MATERIAL.md`), and its `CLAUDE.md` holds the contract (the API, region fields and
texture names only grow; instances; upgrade rules). The migration guide is
`C:\Projects\WoW\References\Docs\LIBGLASS-MIGRATION.md`.

- **Material changes are LibGlass PRs**, never edits here (nor in `..\LibGlass` from this
  repo's session): a bug or a need found here goes on a LibGlass issue.
- **How it's embedded:** `.pkgmeta` externals put it in `Libs\LibGlass-1.0\` (the only supported
  path: `MEDIA` is derived from it), and the TOC loads its XML first. `Libs/LibGlass-1.0/` is
  gitignored (the other `Libs\` stay vendored); a dev copy gets LibGlass **at the `.pkgmeta` pin**
  (#108): `Tools\deploy.ps1` takes a clean cached copy from the shared `Use-LibAt.ps1` and calls that
  copy's own `Tools\deploy.ps1` first. An `$env:LIBGLASS` already set wins, `-SiblingLibs` takes
  `..\LibGlass` as it is, and a pin that can't be resolved deploys nothing. The tests load
  `$env:LIBGLASS`, else `..\LibGlass` (`libGlassScripts()` in the harness, a fresh LibStub and library
  per `loadAddon`), and fail loudly without it.
- **Pearl (owner, v1.0.0):** `Glass.lua` builds the instance with `New({ preset = "pearl" })`, the
  Glass suite's theme (r11): clean with a softer wash and gloss, thin rims (`Apply`'s `"large"` /
  `"small"` resolve to `"thin"` / `"thin_small"`, same masks), no grain, a clear body. The window and
  the panels keep their own dark backings under it. `test_window` checks the preset and the thin rim.
- **The pin:** `.pkgmeta` pins a tag (`tag: r13` since v1.0.1: r12's fonts follow the client's
  locale, r13 adds `Glass.Button`, unused here), **never `tag: latest`**. Bump it only in a release
  made anyway: players get library fixes earlier through whichever glass addon ships the newest
  copy (LibStub runs that one). `tests\run.ps1` and the deploy warn when the checkout isn't at the
  pin. CI reads the pin (`tests/fetch_libglass.sh`), tests against it, and asserts the zip's
  `Libs/LibGlass-1.0/` is exactly that commit's shipped files.
- **`Gnomesweeper.Glass` is an instance**: `STYLE` and the setters are this addon's own.
  **`Glass.MEDIA` is the library's folder, for its textures only** (`Glass.Mask(p, "body_mask_small", 8)`
  is fine). **Our own art is `Skin.MEDIA`** (`Interface\AddOns\Gnomesweeper\Media\`): a skin
  texture built from `Glass.MEDIA` draws nothing (`test_toc` checks every one exists).
- **Colours passed to a glass bar's `SetStatusBarColor` must be plain** (the library's hook
  compares them).
- **`Tools/texture_kit.py`** keeps the generator's helpers our own art tools import (`write_tga`,
  `rounded_rect_sdf`, `coverage`, `normals`), writing into our `Media/`.

## References: read these before touching an unfamiliar API

- `C:\Projects\WoW\References\Docs\PORTING-TBC-TO-FOREVER.md` — canonical, addon-agnostic field notes
  measured on the live client. Treat as fact; write new addon-agnostic findings **there**.
  Most relevant here: "Checking a texture exists before you draw it" (`GetFileIDFromPath`),
  sounds (`PlaySoundFile` refuses game-file *paths*: use SoundKit / FileDataIDs or shipped files),
  "Draw order inside one layer", "A MaskTexture small in BOTH directions must NOT be sliced"
  (tiles are small!), "Addon-to-addon transports" (for leaderboards).
- `C:\Projects\WoW\References\Forever\api\forever-api-<version>.<build>.md`, **the highest build** —
  the API dump: functions, events, **widget methods** and the `_G` walk. Proves a name exists, not
  that it works. The tests check against the build `tests\kit.pin` names.
- `C:\Projects\WoW\wow-ui-source` — Blizzard's UI source on the **`forever`** branch (check the branch
  first; other sessions share it). Use it to find atlas names (`SetAtlas("...")`) and templates.
- `..\LibGlass\docs\GLASS-MATERIAL.md` — the material's recipe and its limits.
- `docs/SOCIAL.md` — **the social plan** (#15 guild best times, #17 guild-best toasts, #16 friends):
  the v1 wire format, identity, the per-character bests, the cache, the toast's rules. Twice reviewed
  adversarially; phase 0 (measure the guild sender) comes before any code.
- `docs/SOUNDS.md` — Gnomeregan sound kits and music (`PlaySound(kit)`, `PlayMusic(fileID)`;
  never `PlaySoundFile` with a game path).
- `docs/MODELS.md` — rendering creature models, from AltStable's measured pet work
  (`..\AltStable\docs\forever-api-notes.md` "Pets", `..\AltStable\Plugins\Roster\AltStableRoster.lua`).
- `docs/REFERENCES.md` — game-logic references and their licences. `docs/ASSETS.md` — the art plan.
- `docs/ART.md` — **the art direction**: the CurseForge logo (`docs/logo.png`) sets the tone; its
  measured palette, how the placeholders differ from it, and a prompt for each piece of art.
  `Tools/png_to_tga.py` turns a generated PNG into a texture.
- In game: `/api search <name>`.

## Forever facts that matter here

Forever is **Vanilla content on Blizzard's Retail (Mainline) codebase**: Retail API, Lua 5.1.
Advice citing TBC/Classic APIs is usually stale.

- `## Interface: 16001` (**`11601` is the transposed-digit bug**); TOC has no `_Forever` suffix.
- **Nothing here is secure or secret**: plain `Button`s, no combat lockdown concerns, no unit
  numbers. Keep it that way — the window must be usable in combat (it's a minigame for queues and
  flight paths). Never parent anything to a protected frame.
- Tiles use `OnMouseDown` / `OnMouseUp`, not `OnClick`, so `RegisterForClicks` doesn't matter and the
  porting guide's "both edges" rule (for *secure* buttons) doesn't apply. **Measured (70170):**
  `OnMouseUp` passes `upInside` as a boolean that agrees with `IsMouseOver()`, and a release goes to
  the tile that got the press even after the cursor left it (see the porting guide's "Mouse input on
  a plain Button"). **The middle button arrives too, and so do two buttons held at once** (left pressed first,
  right second: both `OnMouseDown`s and both `OnMouseUp`s, with `upInside` correct on each), so
  left+right needs no special client support. Unmeasured: right pressed first, and closing the
  window with a button held. The probe's `/fp sweep input` logs the events and what each action did.
- `UISpecialFrames` for Escape-to-close. `FULLSCREEN_DIALOG` strata like GlassPanel's `Window`.
- SavedVariables persist as of 70009. Verify persistence only with a **full client exit**, never
  a `/reload`. Code must still cope when they're absent.

## Toolchain and commands

No build system. Lua 5.1 lives at `C:\Program Files (x86)\Lua\5.1\` (`lua.exe`, `luac.exe`); use
it, not a newer Lua on `PATH`.

```powershell
pwsh tests\run.ps1                                                  # luac -p on every TOC .lua + every tests\test_*.lua (needs ..\LibGlass or $env:LIBGLASS)
& 'C:\Program Files (x86)\Lua\5.1\lua.exe' tests\test_toc.lua      # one test, from the repo root
pwsh Tools\deploy.ps1                                               # -> AddOns\Gnomesweeper, LibGlass at its .pkgmeta pin
pwsh Tools\deploy.ps1 -SiblingLibs                                  # ...with ..\LibGlass as it is
pwsh Tools\deploy.ps1 -AddOnsPath "D:\...\_forever_\Interface\AddOns"
```

- Default AddOns path: `C:\Program Files (x86)\World of Warcraft\_forever_\Interface\AddOns`.
- **`_forever_` is the live client** (the beta closed on 2026-10-30): a deploy runs on the owner's
  real characters. Deploy a probe or a measuring build only for a test session the owner is
  actually running, never just to have it there.
- Deploy ends with **`/reload`**: it loads everything a deploy brings, new files, textures and a
  changed TOC included (re-measured 2026-11-16, GuildSpy #97; the porting guide's section 5; #93).
  A full client exit only for a persistence test.
- Deploy rewrites `## Version: @project-version@` to `dev` **in the deployed copy only**. Never
  commit a literal version over that token (it has happened twice on sibling projects).
- In game: `/console scriptErrors 1`, then `/reload`. Check the AddOns list shows it enabled and
  not out of date.

## Addon basics

- One global namespace table, `Gnomesweeper`. Every file starts
  `local ADDON = ...` / `Gnomesweeper = Gnomesweeper or {}`.
- SavedVariables: `GnomesweeperDB` (account-wide: settings, personal bests). Its shape on disk is
  a contract once released — add fields, don't repurpose them.
- Keep a `_test` seam table at the bottom of a file to expose internals to tests. Don't promote
  internals to globals.
- Client-shipped fonts only (`Glass.FONTS`).

## Testing

`tests\` follows the Glass* siblings: plain Lua 5.1, `tests\wow_stubs.lua` (driven through the
`WoW` table), `tests\harness.lua` (`tocFiles` / `loadAddon` / `newPureEnv`), `tests\run.ps1`.

The test scaffolding is WowTestKit (`C:\Projects\WoW\WowTestKit`; its README is the reference)
at the commit and client build `tests\kit.pin` names. `tests\run.ps1` puts that commit in
`%LOCALAPPDATA%\WowTestKit\<sha>` and hands off to the kit's runner; CI fetches it with
`tests\fetch_kit.sh`. `tests\kit.lua`, `kit.ps1` and `fetch_kit.sh` are the kit's bootstrap
copies: never edit them here. A kit need is an issue on the kit, worked around in
`tests\wow_stubs.lua` with a `-- WowTestKit #N:` comment meanwhile. `tests\run.ps1 -KitDev`
runs against the `..\WowTestKit` working copy instead of the pin. `check` / `eq` / `done` are the
kit's (the harness loads it for the pure tests, which load no stub). `kit.pin`'s build
moves only at an Interface bump, or when checking a name needs a newer build's data. Compare a pin bump
with `pwsh tests\kit.ps1 -Compare main`: it prints only the result lines that differ.

- **Pure files are tested directly**, loaded with `newPureEnv()` / `loadPure()` (the harness): every
  global but a few Lua builtins is forbidden, reads and writes. `test_board.lua`, `test_layout.lua`,
  `test_input.lua`.
- **The stub is an allowlist**, on the kit's core:
  - globals are **strict** (reading one the stub doesn't define is an error), so before stubbing one,
    confirm it's in the dump and copy its signature;
  - `RegisterEvent` throws on an event the kit's build lacks;
  - widgets answer only the build's methods (and the stub's `WoW.Methods`), and record each call;
    **`test_methods.lua`** exercises the addon, then `Kit.checkMethods` checks every `Type:Method`
    pair against the build (a model scene's actor's too: the kit has its methods, WowTestKit #90), and
    no error may be swallowed by a `pcall` meanwhile (the addon calls the model scenes' setters
    through `pcall`, where a missing method would vanish);
  - `done()` fails on a printed line with a bare `|` (the client reads it as an escape): write
    alternatives in words ("beginner, intermediate or expert", #95), never with a `|`;
  - a tick moves `GetTime()` on by its elapsed before `OnUpdate` runs (`WoW.step` also runs the
    timers due), and hiding a frame runs `OnHide` on its shown descendants, as on the client;
  - the stub models the scale chain (`GetEffectiveScale`), so a position compared in the wrong
    space can fail. A test double whose scale is always 1 can't catch that.
- **`test_effects.lua`** is the celebrations: the burst and the smoke following the game, the face while
  a tile is held (one button, two, a window closing mid-press, a finished game, the real art), and a new
  best's fanfare, cheer and fireworks (on the board, staggered, off by the setting).
- **`test_guild.lua`** is the guild's model, pure (the wire grammar's every malformed case, the 205-byte
  bound, merging, pruning, ranking, keys); **`test_social.lua`** is the live half through the stub (the
  login query, deferred and coalesced replies, per-character bests and seeding, receiving, guild
  changes, refused sends, the Guild tab) and phase 0's probe; **`test_ctl.lua`** loads the **real**
  ChatThrottleLib (ported from AltStable's, #138 there) and sends Gnomesweeper's own messages through
  it: a throttled send (result 3) retried and delivered once, a burst in order, a non-throttle refusal
  reported through its callback, a reused pipe. The stub models what v32 needs: `hooksecurefunc`,
  `securecallfunction`, `geterrorhandler` (reports land in `WoW.reportedErrors`) (the kit's `xpcall`
  passes extra arguments), `table.wipe`, `GetFramerate`, `issecretvalue`, `Enum.SendAddonMessageResult`, and
  `WoW.sendResults` (the next sends' results, in order).
- **`test_sounds.lua`** is the sounds and music on the stub's recorded `PlaySound`/`PlayMusic`/
  `StopMusic` and its clock (`WoW.advance` runs `C_Timer`s): every effect, the delayed gnome and its
  cancelling, the music's one check (window, combat, setting, a login in combat), the note button,
  the probe.
- **`test_minimap.lua`** is the minimap button on the library fakes: registration, both clicks, the
  tooltip, the setting and `/gsweep minimap`, a button saved hidden, a damaged table, no libraries.
- **`test_options.lua`** is the settings: `Options.Set` (refused values, next game vs. now, marks
  kept, the same value), the steps of the scale, the gear opening the page and the window stepping
  aside (and back, and its clock paused), the page (registration, templates and the fallback art), and
  the About sub-page.
- **`test_scores.lua`** is personal bests: the model with every global forbidden (categories, ties,
  damaged data), the full name, and in the window: counting, the overlay, the result bar, the list,
  the tooltip, a reload, and the result bar's room for its text on every difficulty.
- **The probe's tests** (#87) load ForeverProbe from its checkout (`loadProbe()` in the harness:
  the addon, the host, the module; `probeSlash("models")` runs `/fp sweep models`, `probeSaid(text)`
  reads its log). **Local only**: CI sets `FOREVERPROBE_OPTIONAL=1` and they print `SKIPPED` (the host
  is private), so run `tests\run.ps1` before any PR that touches the probe. **`test_probe.lua`** is
  `Core.lua`'s commands, nothing in chat, the old keys dropped, the addon's own surface free of probes,
  and every widget method the probe calls; **`test_probe_assets.lua`** the contact sheet;
  **`test_probe_models.lua`** the model probe on the stub's scenes (`WoW.modelBoxes[display]`, the six
  numbers, set when a model "streams in"; `WoW.modelSetFails`): both box shapes, loads and timeouts,
  late answers dropped, the framing, the viewer, the player both ways, the perf run, no `ModelScene`.
- **`test_models.lua`** is the end panel's models (#21): the bomb on a wipe (its pose after), Tally on a
  win, the panel widened (capped on Beginner) and its words moved, the panel as before when a model
  can't play (absent, the setting off, too slow, no `ModelScene`), a new game or a late load drawing
  nothing, a panel shown again replaying it, the setting. **The stub's end-panel
  models are absent by default** (`WoW.modelSetFails[6977]` and `[3124]`), so every other test sees
  the panel as before; a test about them brings them in.
- `test_methods` checks a `ModelSceneActor`'s calls against the build like any widget's (WowTestKit #90).
- **`test_overlay.lua`** plays games to their end through the stub: the mascot's states, both overlays,
  what they say and show, the button, putting the overlay away, a click not bringing it back.
- **`test_polish.lua`** is the Liquid Glass polish (#30): the rarity colours, the difficulty details,
  the glass controls (sliced or not), the flag, the detonated tile's burst, the footer and its help, looking
  at a finished board and the result bar, the capped HUD, and the scale across every difficulty on four
  screens. **`test_media.lua`** checks every texture in `Media/` is a valid power-of-two 32-bit TGA.
- **`test_grid.lua`** clicks tiles through the stub on hand-built boards (`Window._test.SetGame`):
  the pool, painting, flood, flags, chords, wrong gestures, the end of a game.
- **`test_window.lua`** drives the window through the stub: slash commands, clicks, drags, ticks,
  screen changes. Set `frame._left` / `_top` / `_mouseOver` and `WoW.now` / `WoW.screen` /
  `WoW.mouseDown` to stage the client.
- **Mutation-test a new test**: break the behaviour, confirm it goes red.
- Offline tests can't cover rendering or click feel. Those need the game.

## Workflow (sibling conventions)

- Issue → branch off `main` → PR with `Closes #N` → review → squash-merge. **The owner merges,
  closes PRs and launches reviews.** Never commit to `main`, never `gh pr merge`. Commit or push
  only when asked. Before committing: `pwsh tests\run.ps1` green.
- Adversarial review goes through `/codex-consult` (`.claude/skills/codex-consult/`), with Fable as
  the fallback. Verify its claims before acting, and push back on complexity for a single-owner
  addon. PR reviews from Codex use the owner's global `$wow-addon-review` skill
  (`~/.codex/skills/wow-addon-review`); post each review on the PR.
- A new client build is a diff, taken centrally: this repo changes only when an issue names an API it
  uses. **An Interface bump** is the full check: `/client-update` (`.claude/skills/client-update/`).
- **Tags are `vX.Y.Z`, never `-beta` or `-alpha`** (owner, after v0.1.0-beta): the packager marks
  a file beta from the tag's name, and CurseForge hides beta files from most players, on a game
  that is itself in beta.
- Releases: CurseForge's packager from the tag webhook, reading `.pkgmeta`. Every tag needs a
  `CHANGELOG.md` entry, written for players (what's in it, not how it got there). CI
  (`.github/workflows/package-check.yml`, AltStable's) runs the Lua 5.1 tests and a packager dry run on
  every PR, push to `main` and tag, and asserts the zip's shape (the TOC's files, `Bindings.xml`, the
  media; no dev files; the version substituted). **A tag also gets a GitHub Release (#81)**: the
  `release` job publishes the zip CI built and checked, with `release.json` (WowUp) and the tag's
  `CHANGELOG.md` section as its notes, both from `tests/release_files.sh` (the shared template, copied
  unchanged); a failed one is published again from Actions (Run workflow from `main`, the tag). The
  whole procedure is `C:\Projects\WoW\References\Docs\RELEASING.md`. **A release tag (`vX.Y.Z`)
  updates `README.md` and the untracked `README.curseforge.md` in its prep PR** (RELEASING.md §3):
  both describe what that release does, and the PR says whether `README.curseforge.md` changed (the
  owner pastes it into CurseForge after the release). No Wago upload yet: the TOC has
  no `X-Wago-ID`. Check the CurseForge zip by hand after a release: its packager isn't the one CI ran.

## Conventions

- **Right-size for a single maintainer.** The simplest thing that works; no speculative config.
- **Measured beats reasoned.** If a claim about the client can be checked in game, check it.
- **Reuse WoW's own art first** (`docs/ASSETS.md`); generate only what the client can't supply,
  and record every generated asset's prompt and conversion in `Media/README.md`.
- **Borrow ideas, not unlicensed code.** Only MIT/compatible sources may be copied, with credit
  in `docs/REFERENCES.md` and `LICENSE`.
- Match the surrounding code's idiom. Keep pure refactors in their own commit.

## Consulting Codex

The shared `codex-consult` skill (user level) has the invocation and the gotchas. For this repo:

For Gnomesweeper, good things to hand Codex:
- `Board.lua`'s rules: first-click safety, flood fill, chord with wrong flags, win/loss edge cases;
- tile pooling and render cost at Expert size (480 tiles), and anything that creates frames per game;
- the SavedVariables shape once released (personal bests), and any leaderboard wire format (M4):
  versioning, the 255-byte addon-message cap, what an old client does with a new message;
- any plan that grows scope beyond a single-owner minigame.

**Always hand it `CLAUDE.md` alongside the diff or plan**, plus
`C:/Projects/WoW/References/Docs/PORTING-TBC-TO-FOREVER.md`. Those findings were measured on the live
client; without them a cold reviewer argues from Classic-era or Retail behaviour that doesn't hold
here. `C:/Projects/WoW/References/Forever/api/forever-api-<version>.<build>.md` (take the highest build) is the full API surface when a question
turns on whether something exists. Game-logic references and their licences: `docs/REFERENCES.md`.
