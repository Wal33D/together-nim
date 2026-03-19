# Implement squash/stretch and idle sway animation

**Area:** effects

Characters in entities/character.nim already have squashX, squashY, idleTimer, landingTimer, contentment fields and animation procs (updateAnimation, triggerLanding, triggerJump, drawWidth, drawHeight, drawX, drawY, idleSway).

Wire these into the game:
1. In physics.nim: call `triggerLanding()` when a character transitions from airborne to grounded
2. In physics.nim or game.nim: call `triggerJump()` when jump is triggered in input.nim
3. In game.nim update: call `updateAnimation(c, dt)` for each character every frame
4. In renderer.nim: use `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` instead of raw x,y,width,height when rendering characters
5. In renderer.nim: apply `idleSway()` as a slight y-offset when drawing idle characters
6. In renderer.nim: render contentment glow (bright additive overlay at low alpha) when contentment > 0.3

## Acceptance criteria
- Characters squash on landing and stretch on jump
- Idle characters gently sway
- Characters glow warmly when at their exit
- Visual feel is smooth and alive
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0013-character-animation

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 20
- reasoning: Wires existing animation procs across 3 files (physics.nim, game.nim, renderer.nim) with moderate integration risk from renderer dimension/offset substitutions, but logic is already implemented — just needs correct call sites.

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0013-character-animation/.scriptorium/logs/0013/attempt-01.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0013-character-animation/.scriptorium/logs/0013/attempt-01.last_message.txt\n
### Agent Last Message
```text
All done. Here's a summary of what was implemented:

**physics.nim**: Added `triggerJump()` in `applyJump()` and `triggerLanding()` when a character transitions from airborne to grounded.

**input.nim**: Added `triggerJump()` calls for all three jump paths (doubleJump/Pip, coyoteTime/Felix, default).

**game.nim**: Added `updateAnimation(c, scaledDt)` loop after physics each frame.

**renderer.nim**: Replaced raw `x/y/width/height` with `drawX()/drawY()/drawWidth()/drawHeight()` + `idleSway()` y-offset for all character rendering. Added additive warm yellow glow (`BlendMode_Add`) when `contentment > 0.3`.

All 57 tests pass. PR: https://github.com/Wal33D/together-nim/pull/2
```

### Agent Stdout Tail
```text
Time/Felix, default).\n\n**game.nim**: Added `updateAnimation(c, scaledDt)` loop after physics each frame.\n\n**renderer.nim**: Replaced raw `x/y/width/height` with `drawX()/drawY()/drawWidth()/drawHeight()` + `idleSway()` y-offset for all character rendering. Added additive warm yellow glow (`BlendMode_Add`) when `contentment > 0.3`.\n\nAll 57 tests pass. PR: https://github.com/Wal33D/together-nim/pull/2","stop_reason":"end_turn","session_id":"90837aff-7c18-4e80-a36c-078bcb6d3364","total_cost_usd":0.5286458999999999,"usage":{"input_tokens":22,"cache_creation_input_tokens":44192,"cache_read_input_tokens":749283,"output_tokens":9205,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":44192,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":22,"outputTokens":9205,"cacheReadInputTokens":749283,"cacheCreationInputTokens":44192,"webSearchRequests":0,"costUSD":0.5286458999999999,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"65ac6c04-86d0-4605-994f-79903f5debd4"}
```
