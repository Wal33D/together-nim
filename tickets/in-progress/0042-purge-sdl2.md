# Purge SDL2 from project

**Area:** sdl2-removal
**Depends:** 0039, 0040, 0041

Remove all remaining SDL2 references after the three backend replacements are complete.

## What to do

- Remove `import sdl2` from `src/together.nim`
- Remove `sdl2.init(INIT_AUDIO or INIT_GAMECONTROLLER)` and `sdl2.quit()` from `src/together.nim`
- Remove `requires "sdl2 >= 2.0.0"` from `together.nimble`
- Check `Makefile` for SDL2 flags or linker lines; remove them
- Run `grep -r "sdl2" src/ tests/ together.nimble Makefile` — must return zero hits

## Verification

- `nim c -d:release -d:withAudio src/together.nim` builds and runs
- `nim c -d:release src/together.nim` builds silently
- `make test` passes with zero failures
- `grep -r "sdl2" src/ tests/ together.nimble` returns no output

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0042-purge-sdl2

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Pure deletion task across 2-3 files (remove imports, init/quit calls, and nimble dependency) with no new logic — just grep-and-delete cleanup, one attempt expected assuming dependencies are complete.
