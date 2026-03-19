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

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0013-character-animation/.scriptorium/logs/0013/attempt-02.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0013-character-animation/.scriptorium/logs/0013/attempt-02.last_message.txt\n
### Agent Last Message
```text
The merge request has been enqueued successfully. The `submit_pr` MCP tool returned "Merge request enqueued." — the ticket is now in the orchestrator's merge queue for processing.
```

### Agent Stdout Tail
```text
ssion_id":"adc05664-db13-4779-8bc0-3fe95b210613","uuid":"e76f462c-8512-4048-aa6d-b7c6ef94a254"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":274788,"duration_api_ms":272800,"num_turns":64,"result":"The merge request has been enqueued successfully. The `submit_pr` MCP tool returned \"Merge request enqueued.\" — the ticket is now in the orchestrator's merge queue for processing.","stop_reason":"end_turn","session_id":"adc05664-db13-4779-8bc0-3fe95b210613","total_cost_usd":0.8619808500000001,"usage":{"input_tokens":68,"cache_creation_input_tokens":39297,"cache_read_input_tokens":1878977,"output_tokens":10048,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":39297,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":68,"outputTokens":10048,"cacheReadInputTokens":1878977,"cacheCreationInputTokens":39297,"webSearchRequests":0,"costUSD":0.8619808500000001,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"178ebf04-0c1c-4fd1-8020-5fcc7033a74f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 5m0s

## Merge Queue Success
- Summary: Wire character animation: squash/stretch on landing/jump, idle sway offset, contentment glow overlay. Integrated triggerLanding/triggerJump in physics.nim, updateAnimation in game.nim update loop, and drawX/drawY/drawWidth/drawHeight plus idleSway/contentment glow in renderer.nim.\n
### Quality Check Output
```text
 tests/test_level.nim ---

[Suite] levels
  [OK] level 1 has pip only
  [OK] level 1 has one exit
  [OK] level 1 has platforms
  [OK] level 5 has pip and luca
  [OK] level 5 has two exits
  [OK] all levels array has 5 levels
--- tests/test_particles.nim ---

[Suite] particle system
  [OK] emit adds particles to empty system
  [OK] emit respects MAX_PARTICLES cap
  [OK] emitted particles have positive life
  [OK] emitted particles have positive maxLife
  [OK] emitted particles have positive size
  [OK] update reduces particle life
  [OK] update removes dead particles
  [OK] update moves particles
  [OK] emit with count 0 adds no particles
  [OK] update on empty system does not crash
--- tests/test_physics.nim ---

[Suite] intersects (AABB)
  [OK] overlapping rects intersect
  [OK] touching edge rects do not intersect
  [OK] separated rects do not intersect
  [OK] one rect inside another intersects
  [OK] identical rects intersect
  [OK] horizontal separation means no intersection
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
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 1071
- coding_wall_seconds: 447
- test_wall_seconds: 1
- attempt_count: 2
- outcome: done
- failure_reason: 
- model: claude-sonnet-4-6
- stdout_bytes: 443686

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted medium, actual was hard with 2 attempt(s) in 17m51s.
