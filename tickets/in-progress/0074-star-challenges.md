# Star challenges per level

**Area:** friendship-narrative

Add 3 optional star challenges per level (time, no-death, secret collectible) with HUD display and save persistence.

## What exists

`src/systems/save.nim` persists only `fullscreen: bool` using `json` (note: AGENTS.md prefers `jsony` — migrate to jsony in this ticket). `src/game.nim` tracks `levelWinTimer` and death events. No star system exists.

## What to do

**Add to `src/entities/level.nim`:**
```nim
StarChallenge* = object
  timeTarget*: float      # seconds to beat for time star (0 = no time challenge)
  secretX*, secretY*: float  # position of secret collectible (0,0 = none)

Level* = object
  ...
  starChallenge*: StarChallenge
```

**Add star challenge targets to all 15 existing levels** in `src/systems/levels.nim`. Defaults: level 1 time target = 30s, scaling up by 5s per level. All levels get a secret orb at a hard-to-reach position.

**Track star progress in `src/game.nim`:**
- `levelStartTime: float` — set when level loads.
- `deathOccurred: bool` — set true on any character death.
- `secretCollected: bool` — set true when active character overlaps the secret position (check in physics or game update).

**Secret collectible rendering in `src/systems/renderer.nim`:** small glowing circle (8px radius) in yellow-white, gentle alpha pulse. On collect: emit exit-style particles, play `soundExitReached`.

**Save star progress using jsony** (migrate `src/systems/save.nim` from `json` to `jsony`):
```nim
import jsony

SaveData* = object
  fullscreen*: bool
  levelStars*: Table[int, array[3, bool]]  # level index → [time, noDeath, secret]
```
jsony handles missing fields with zero defaults, so old save files load correctly.

**HUD on level complete:** before the fade transition (during `levelWin` state, `levelWinTimer < 1.0`), render earned stars as filled gold circles and missed stars as gray outlines, centered at top of screen.

**Files:** `src/entities/level.nim`, `src/systems/levels.nim`, `src/game.nim`, `src/systems/save.nim`, `src/systems/renderer.nim`

## Testing

Complete level 1 under time target — verify time star. Complete without any death — verify no-death star. Collect the secret orb — verify secret star. Quit and reload — verify stars persisted. Start level 1 again and fail the time challenge — verify that star is not awarded but others can still be earned. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0074-star-challenges

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Five-file change with well-specified additions (new type, level data for 15 levels, game state tracking, save migration from json to jsony, collectible rendering, and HUD display), moderate integration complexity but clear specs and code snippets reduce risk to one attempt.
