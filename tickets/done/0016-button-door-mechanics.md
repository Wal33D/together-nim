# Implement button and door interaction mechanics

**Area:** physics
**Depends:** 0015

In `src/systems/physics.nim`, add button/door interaction:
1. Check if any character is standing on a button (overlapping the button rect while grounded)
2. If button has `requiresHeavy = true`, only Bruno (ability == heavy) can press it
3. When a button is pressed, find the door with matching `doorId` and set `isOpen = true`
4. When no character is on the button, set the door back to `isOpen = false`
5. The level's doors seq needs to be mutable — change `updatePhysics` to take `var Level` or track door state in Game

Also wire wall-jump for Cara:
- Detect when Cara is touching a platform's side while airborne
- Allow jump when touching wall (set vy to jumpForce, flip vx direction)
- Visual: Cara slides slowly down walls (cap vy at 120 px/s when wall-sliding)

## Acceptance criteria
- Buttons open corresponding doors when stood on
- Heavy buttons only respond to Bruno
- Doors close when character leaves button
- Cara can wall-jump off platform sides
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0016-button-door-mechanics

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 32
- reasoning: Two distinct mechanics (button/door interaction requiring mutable Level state threading, plus wall-jump detection with sliding physics) touching physics.nim plus likely game.nim/level.nim for state changes, moderate integration risk across character-specific collision logic warranting 2+ attempts.

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0016-button-door-mechanics/.scriptorium/logs/0016/attempt-01.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0016-button-door-mechanics/.scriptorium/logs/0016/attempt-01.last_message.txt\n
### Agent Last Message
```text
All done. Here's a summary of what was implemented:

**Button/door mechanics (`physics.nim`, `game.nim`):**
- `updatePhysics` now takes `var Level` so door state can be mutated in-place
- Each frame: all doors reset to `isOpen = false`, then buttons check if a grounded character is overlapping — if so, the matching door opens
- `requiresHeavy = true` buttons only respond to Bruno (`ability == heavy`)
- `Game` stores `currentLevelState: Level` (a mutable copy of the const level data), reset on each `loadLevel` call

**Cara wall-jump (`physics.nim`, `input.nim`, `character.nim`):**
- Added `wallTouching: bool` and `wallTouchDir: int` to `Character`
- In `resolveCollision`, when Cara hits a wall horizontally while airborne: marks `wallTouching = true`, records direction, and caps `vy` at 120 px/s (wall-slide)
- In `input.nim`, Cara can jump when `wallTouching` — sets `vy = jumpForce()` and `vx = wallTouchDir * moveSpeed()` (bounces away from wall)

All 80 tests pass including 7 new tests covering the acceptance criteria. PR: https://github.com/Wal33D/together-nim/pull/6
```

### Agent Stdout Tail
```text
veCollision`, when Cara hits a wall horizontally while airborne: marks `wallTouching = true`, records direction, and caps `vy` at 120 px/s (wall-slide)\n- In `input.nim`, Cara can jump when `wallTouching` — sets `vy = jumpForce()` and `vx = wallTouchDir * moveSpeed()` (bounces away from wall)\n\nAll 80 tests pass including 7 new tests covering the acceptance criteria. PR: https://github.com/Wal33D/together-nim/pull/6","stop_reason":"end_turn","session_id":"78f4eae9-9f57-40d4-9dc4-757e718216ae","total_cost_usd":1.1998935,"usage":{"input_tokens":38,"cache_creation_input_tokens":62887,"cache_read_input_tokens":1702207,"output_tokens":19480,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":62887,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":53,"outputTokens":21139,"cacheReadInputTokens":1811165,"cacheCreationInputTokens":90480,"webSearchRequests":0,"costUSD":1.1998935,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"4bf8ce46-b91e-491e-bc98-153849418bd8"}
```

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0016-button-door-mechanics/.scriptorium/logs/0016/attempt-02.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0016-button-door-mechanics/.scriptorium/logs/0016/attempt-02.last_message.txt\n
### Agent Last Message
```text
The PR has been submitted successfully. The merge request for ticket 0016 is now enqueued.

**Summary of what was implemented:**
- **Button/door mechanics**: Grounded characters activate buttons; matching doors open while pressed, close when released
- **Heavy-button restriction**: Buttons with `requiresHeavy = true` only respond to Bruno (ability == heavy)
- **Mutable Level state**: `updatePhysics` updated to take `var Level` so door `isOpen` can be mutated per frame
- **Cara wall-jump**: Detects wall contact while airborne, caps fall speed at 120px/s (wall-slide), allows jumping off with flipped vx
- **7 new tests** covering all acceptance criteria — all passing
```

### Agent Stdout Tail
```text
estriction**: Buttons with `requiresHeavy = true` only respond to Bruno (ability == heavy)\n- **Mutable Level state**: `updatePhysics` updated to take `var Level` so door `isOpen` can be mutated per frame\n- **Cara wall-jump**: Detects wall contact while airborne, caps fall speed at 120px/s (wall-slide), allows jumping off with flipped vx\n- **7 new tests** covering all acceptance criteria — all passing","stop_reason":"end_turn","session_id":"af01c5f7-edb9-452d-81cc-c6682ab38d36","total_cost_usd":0.4789696499999999,"usage":{"input_tokens":38,"cache_creation_input_tokens":31805,"cache_read_input_tokens":922673,"output_tokens":5519,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":31805,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":38,"outputTokens":5519,"cacheReadInputTokens":922673,"cacheCreationInputTokens":31805,"webSearchRequests":0,"costUSD":0.4789696499999999,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"7d573c39-02ec-4b6d-bd75-9c026f3fd9f6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 5m0s

## Merge Queue Failure
- Summary: Implemented button/door mechanics and Cara wall-jump: buttons activate when grounded characters stand on them (heavy buttons require Bruno), matched doors open/close accordingly; Cara wall-slides at max 120px/s and can wall-jump off platform sides. Updated updatePhysics to take var Level for mutable door state. 7 new tests added covering all acceptance criteria.\n
### Merge Output
```text
Auto-merging src/game.nim
Auto-merging src/systems/input.nim
CONFLICT (content): Merge conflict in src/systems/input.nim
Auto-merging src/systems/physics.nim
CONFLICT (content): Merge conflict in src/systems/physics.nim
Automatic merge failed; fix conflicts and then commit the result.
```

## Metrics
- wall_time_seconds: 1446
- coding_wall_seconds: 623
- test_wall_seconds: 0
- attempt_count: 2
- outcome: reopened
- failure_reason: merge_conflict
- model: claude-sonnet-4-6
- stdout_bytes: 636682

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: accurate
- brief_summary: Predicted hard, actual was hard with 2 attempt(s) in 24m6s.

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Two distinct mechanics (button/door with mutable Level state threading across physics/game, plus wall-jump with sliding physics on Cara) touching 4+ files with merge conflict history indicating integration risk, likely 2 attempts.
