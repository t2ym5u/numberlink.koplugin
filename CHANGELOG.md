# Changelog

All notable changes to this project will be documented in this file.

## [1.7.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.7.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.7.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved per size and level, and the
  streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.6.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.6.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.6.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.6.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.6.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.6.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.6.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.6.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.6.0] - 2026-11-05

### Changed
- Difficulty levels now work the right way round. Before, Hard had the
  most pairs, so about 60% of them were two numbers side by side and the
  puzzle almost solved itself, while Easy was the hardest. Now Easy has many
  short paths, Medium fewer and longer ones, and Hard the fewest and
  longest (for example 10×10: about 19, 16 and 14 pairs, against 25, 32
  and 40 before), and each harder level needs more reasoning steps.
- New puzzle shapes: paths are now grown at random across the grid.
  Before, every solution was the same back-and-forth snake cut into
  pieces.
- Every puzzle is checked by a step-by-step solver that only uses
  reasoning a player can do (forced links at corners and dead ends, cells
  a path can no longer reach, and on Hard, the one cell or link a path must
  go through). A puzzle is only kept if that solver finishes it, so it has
  exactly one solution and never needs guessing.
- The Daily Challenge puzzle changes once with this update, since puzzles
  are built differently.

### Added
- A "Generating puzzle…" bar appears if building a puzzle ever takes a
  while on the e-reader.

### Fixed
- The game is won whenever every cell is covered and each pair is joined
  by one unbroken path, even if it differs from the stored solution.
- Numbers 7, 8, 13 and 14 (and every sixth pair after them) were black on
  a black or dark-grey square, so they could not be read; they are now
  white like 1 and 2.

## [1.5.3] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.5.2] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.5.1] - 2026-11-04

### Fixed
- Undo no longer crashes the game: the board's move history was stored
  under the same name as the Undo action, which hid it.

## [1.5.0] - 2026-11-04

### Changed
- Much faster uniqueness check, same puzzles: 9×9 and 10×10 Easy went from
  up to 50-75 ms on a desktop (1-2 s on a Kobo) to under 10 ms. The check
  now drops dead-end branches early (a free cell that no path can still
  cover).

## [1.4.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.4.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.4.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.4.0] - 2026-10-30

### Added
- "Daily Challenge" in the menu, right after "New game": today's puzzle at
  your size and difficulty, the same grid for everyone playing it today.
  Needs game-common 1.7.0.

## [1.3.0] - 2026-10-30

### Added
- "New game" once the puzzle is solved: the action bar shows it in place of
  Check, Hint and Undo, so the next puzzle no longer needs the menu. Showing
  the solution does not end the round, since it can be hidden again.

### Changed
- Redesigned play screen, in line with the other games: a full-width action
  bar, a larger board that fills the available room, and one frame around
  it. The status line reads "size · difficulty · Empty: n" and wraps in
  landscape instead of being cut off.
- Title-bar menu in the same order as every other game, with the current
  values shown: "Size: …" (was "Grid: …"), "Difficulty: …" (was "Diff:
  …"), and "Show solution" / "Hide solution" (was a bare "Show" / "Hide").
- New README screenshot.

### Fixed
- On boards with ten or more pairs, the two-digit endpoint numbers
  overflowed their cells; the font is now sized for them.
- Using Hint wiped the saved game: the board was saved as nothing. And when
  a hint fills the last cell, the status now shows the win message.
- The grid's closing lines were drawn just past its right and bottom edges.

## [1.2.2] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.


## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- **Hint** button, working in a whole coloured path rather than in cells. Two taps: the first says which pair's route is not right yet, the second draws it end to end. Revealing a single cell would leave the route half-drawn.

### Fixed
- Each path now carries its pair's digit in every cell it crosses, not only at
  its two endpoints. The six path shades are spaced 34/255 apart -- about two
  steps on a 16-level e-ink panel -- so two neighbouring routes were told apart
  by shade alone, which on a reflective screen often was not possible.
- The wrong-cell border was drawn in COLOR_GRAY, which is path colour 5's own
  shade, so it was invisible against that path. It is black now.

## [1.1.10] - 2026-07-31

### Fixed
- `board_widget.lua` referenced Blitbuffer color constants that don't
  exist (COLOR_GRAY_8 / COLOR_GRAY_A / COLOR_GRAY_C), which evaluated to `nil` and crashed the
  color-comparison in `paintTo()` as soon as the corresponding
  highlight was drawn. Now uses the correct constant name(s)
  (COLOR_DARK_GRAY / COLOR_GRAY / COLOR_LIGHT_GRAY).

## [1.1.7] - 2026-07-28

### Fixed
- Generated puzzles were severely under-constrained: the color density
  was far too low for the given endpoints to pin down a unique solution
  (measured 0% actually unique). Raised the color density and added a
  uniqueness solver to verify each puzzle before accepting it. Every
  puzzle now ships with a guaranteed unique solution at every size and
  difficulty.
