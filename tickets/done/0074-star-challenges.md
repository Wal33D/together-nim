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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0074-star-challenges/.scriptorium/logs/0074/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0074-star-challenges/.scriptorium/logs/0074/attempt-01.last_message.txt\n
### Agent Last Message
```text
All done. Here's what was implemented:

1. **`src/entities/level.nim`** — Added `StarChallenge` type with `timeTarget`, `secretX`, `secretY` fields, and added `starChallenge` field to `Level`.

2. **`src/systems/levels.nim`** — Added star challenge targets to all 18 levels: time targets from 30s (level 1) scaling +5s per level, and secret orb positions at hard-to-reach spots in each level.

3. **`src/game.nim`** — Added `levelStartTime`, `deathOccurred`, `secretCollected`, `earnedStars` fields to `Game`. Reset on level load. Mark `deathOccurred` on any character death. Check secret orb overlap each frame. Award and persist stars on level win.

4. **`src/systems/save.nim`** — Migrated from `std/json` to `jsony`. Added `levelStars: Table[int, array[3, bool]]` to `SaveData`. Old save files load gracefully via jsony's zero-default handling.

5. **`src/systems/renderer.nim`** — Added pulsing yellow-white secret orb rendering (3-layer glow). Added star HUD during level win showing gold filled squares for earned stars and gray outlines for missed.

6. **`together.nimble`** — Added `jsony >= 1.1.0` dependency.
```

### Agent Stdout Tail
```text
Added `levelStars: Table[int, array[3, bool]]` to `SaveData`. Old save files load gracefully via jsony's zero-default handling.\n\n5. **`src/systems/renderer.nim`** — Added pulsing yellow-white secret orb rendering (3-layer glow). Added star HUD during level win showing gold filled squares for earned stars and gray outlines for missed.\n\n6. **`together.nimble`** — Added `jsony >= 1.1.0` dependency.","stop_reason":"end_turn","session_id":"ecc7f68b-9490-4347-a9d3-df6c5dcd32d0","total_cost_usd":2.8263982500000004,"usage":{"input_tokens":48,"cache_creation_input_tokens":97027,"cache_read_input_tokens":3316979,"output_tokens":22450,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":97027,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":48,"outputTokens":22450,"cacheReadInputTokens":3316979,"cacheCreationInputTokens":97027,"webSearchRequests":0,"costUSD":2.8263982500000004,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f36aa899-a475-4f23-97e0-5c53dc270ed8"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m4s

## Merge Queue Success
- Summary: Add 3 optional star challenges per level (time, no-death, secret collectible) with HUD display during level win and jsony-based save persistence. Added StarChallenge type to Level entity, configured targets for all 18 levels, wired tracking into Game state (levelStartTime, deathOccurred, secretCollected), rendered secret orb as pulsing glow and star HUD as gold/gray squares, migrated save.nim from json to jsony with levelStars table. All 168 tests pass.\n
### Quality Check Output
```text
 characters are pushed apart horizontally
  [OK] character lands on top of another character
  [OK] dying characters are skipped in collision
  [OK] respawning characters are skipped in collision

[Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] loadSave handles corrupted file gracefully
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 461
- coding_wall_seconds: 373
- test_wall_seconds: 2
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 770061

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 7m41s.
