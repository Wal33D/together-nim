# Replace SDL2 scancodes with Windy key constants in input system

**Area:** sdl2-removal

Remove `import sdl2` from `src/systems/input.nim` and replace SDL2 scancode constants with Windy `Button` equivalents.

## Background

`src/systems/input.nim` (56 lines) imports `sdl2` only for `SCANCODE_*` integer constants and passes them to `processKey(game, scancode: cint, isDown: bool)`. Windy already handles keyboard events in `src/together.nim` via `window.onButtonPress` / `window.onButtonRelease` callbacks that supply `windy.Button` values.

## What to do

- Remove `import sdl2` from `src/systems/input.nim`
- Add `import windy` and replace `SCANCODE_*` constants with Windy `Button` equivalents:
  - `KeyLeft`, `KeyRight`, `KeyA`, `KeyD`, `KeySpace`
  - `Key1`..`Key6` for character select
  - `KeyEscape` for pause/back
  - `KeyR` for restart
  - `KeyF11` for fullscreen toggle
- Rewrite `processKey(game: var Game, scancode: cint, isDown: bool)` to accept `button: windy.Button` instead of `scancode: cint`
- Remove `handleInput()` (SDL2 event pump loop) — Windy callbacks replace it
- Update call sites in `src/together.nim` to pass `windy.Button` values from Windy callbacks
- Update `tests/test_input.nim` to pass `windy.Button` values instead of integer scancodes

## Files

`src/systems/input.nim`, `src/together.nim`, `tests/test_input.nim`

## Testing

- `make test` must pass
- Manual: all keyboard controls work — movement (arrows/WASD), jump (space), character switch (1-6), pause (Esc), restart (R), fullscreen (F11)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0041-replace-sdl2-scancodes

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Three-file mechanical refactor replacing SDL2 scancode constants with Windy Button equivalents in a tiny 56-line module, plus call-site and test updates; straightforward mapping but multi-file coordination needed, one attempt expected.
