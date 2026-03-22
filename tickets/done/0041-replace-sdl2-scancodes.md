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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0041-replace-sdl2-scancodes/.scriptorium/logs/0041/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0041-replace-sdl2-scancodes/.scriptorium/logs/0041/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The changes:

- **`src/systems/input.nim`**: Removed `import sdl2`, added `import windy`, replaced all `SCANCODE_*` constants with Windy `Button` values (`KeyLeft`, `KeyRight`, `KeyA`, `KeyD`, `KeySpace`, `Key1`-`Key6`, `KeyF11`, `KeyEnter`, `KeyEscape`, `KeyR`), changed `processKey` to accept `button: Button`, removed `handleInput` SDL2 event-pump proc.
- **`src/game.nim`**: Added `import windy`, removed `SCANCODE_RETURN/ESCAPE/R` constants, changed `handleKey` to accept `button: windy.Button` (qualified to avoid collision with `level.Button`).
- **`src/systems/gamepad.nim`**: Added `import windy`, replaced `SCANCODE_*` references with Windy Button values.
- **`src/together.nim`**: Replaced `SCANCODE_*` references with Windy Button values.
- **`src/constants.nim`**: Removed `SCANCODE_F11`.
- **`tests/test_game.nim`** and **`tests/test_input.nim`**: Updated to use Windy Button values.
```

### Agent Stdout Tail
```text
`button: windy.Button` (qualified to avoid collision with `level.Button`).\n- **`src/systems/gamepad.nim`**: Added `import windy`, replaced `SCANCODE_*` references with Windy Button values.\n- **`src/together.nim`**: Replaced `SCANCODE_*` references with Windy Button values.\n- **`src/constants.nim`**: Removed `SCANCODE_F11`.\n- **`tests/test_game.nim`** and **`tests/test_input.nim`**: Updated to use Windy Button values.","stop_reason":"end_turn","session_id":"5af92e93-85ca-40ca-ab4e-87262fa817cc","total_cost_usd":1.4351265,"usage":{"input_tokens":43,"cache_creation_input_tokens":50032,"cache_read_input_tokens":1663073,"output_tokens":11627,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":50032,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":43,"outputTokens":11627,"cacheReadInputTokens":1663073,"cacheCreationInputTokens":50032,"webSearchRequests":0,"costUSD":1.4351265,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"1c64832a-a0c9-48d7-be94-0a574e982da4"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 56s

## Merge Queue Success
- Summary: Replaced SDL2 scancode integer constants with Windy Button enum values across input.nim, game.nim, gamepad.nim, together.nim, and tests. Removed `import sdl2` from input.nim, removed SCANCODE_* constants, changed processKey/handleKey signatures to accept windy.Button, and removed the SDL2 handleInput event-pump proc. All tests pass.\n
### Quality Check Output
```text
[OK] vertical separation means no intersection

[Suite] gravity
  [OK] vy increases with gravity each frame
  [OK] gravity accumulates over multiple frames
  [OK] vy is clamped to MAX_FALL_SPEED

[Suite] platform collision
  [OK] character lands on platform from above
  [OK] grounded is false when airborne
  [OK] character does not pass through platform floor
  [OK] horizontal movement is blocked by wall platform

[Suite] applyJump
  [OK] jump sets vy to JUMP_VELOCITY when grounded
  [OK] jump does nothing when not grounded

[Suite] hazard collision
  [OK] character touching hazard is marked dead
  [OK] character not touching hazard is not dead

[Suite] exit detection
  [OK] character in their exit zone is marked exited
  [OK] character in another character's exit is not marked
  [OK] character not in exit zone is not marked

[Suite] button/door mechanics
  [OK] grounded character on button opens matching door
  [OK] heavy button only responds to Bruno
  [OK] Bruno can press heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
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

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 368
- coding_wall_seconds: 278
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 501557

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 6m8s.
