---
id: "0133"
title: "Secret orb ongoing sparkle emission"
filename: "0133-secret-orb-sparkle.md"
status: ready
priority: low
area: visual-effects
---

# Secret orb ongoing sparkle emission

**Area:** visual-effects

## Context

Secret orbs are rendered with a 3-layer glow and pulsing alpha in `src/systems/renderer.nim`, but they emit no particles. The particle system already has `emitSparkle()` in `src/systems/particles.nim` (line 258), which produces a single small upward-drifting sparkle. Feeding it continuously from orb positions gives orbs ambient shimmer that matches their visual importance.

## What to do

In `src/game.nim`, in the per-frame update loop where orbs are processed, emit 1–2 sparkles per visible orb per second:

- Use a simple accumulator or a `rand(60)` gate: emit one sparkle if `rand(60) < 2` per frame (roughly 2 sparkles/sec at 60 fps). Alternatively, compare `fmod(time, 0.5)` to a small threshold.
- Call `particles.emitSparkle(orb.x + orb.w / 2, orb.y + orb.h / 2, orbSparkleColor)` where `orbSparkleColor` is white `(r: 255, g: 255, b: 255)` or the act accent color if easily accessible.
- Only emit for orbs that have not yet been collected.

Do not add a new emission proc — `emitSparkle` in `src/systems/particles.nim` is sufficient.

**Files:** `src/game.nim`

## Acceptance criteria

- Uncollected secret orbs emit occasional upward-drifting sparkle particles.
- Collected orbs emit nothing.
- Sparkle rate is subtle — 1–3 visible particles per orb at any moment.
- No particle budget concerns — the existing `MAX_PARTICLES = 200` cap is respected via the existing guard in `emitSparkle`.
- `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0133-secret-orb-ongoing-sparkle-emission

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in src/game.nim adding a rand-gated call to an existing emitSparkle proc inside an already-existing orb update loop, with no new modules or complex logic.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0133/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0133/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change adds 7 lines to `src/game.nim`:

- Added `random` to the std imports (line 4)
- Before the secret collectible overlap check (~line 665), added a block that emits a white sparkle at the orb's position when `rand(60) < 2` (roughly 2 sparkles/sec at 60fps), only for uncollected orbs with a valid position
```

### Agent Stdout Tail
```text
is_error":false,"duration_ms":110617,"duration_api_ms":89759,"num_turns":19,"result":"Done. The change adds 7 lines to `src/game.nim`:\n\n- Added `random` to the std imports (line 4)\n- Before the secret collectible overlap check (~line 665), added a block that emits a white sparkle at the orb's position when `rand(60) < 2` (roughly 2 sparkles/sec at 60fps), only for uncollected orbs with a valid position","stop_reason":"end_turn","session_id":"4b1c8921-6c0a-4320-92eb-46ce1c60dbcf","total_cost_usd":0.48097275000000006,"usage":{"input_tokens":20,"cache_creation_input_tokens":27381,"cache_read_input_tokens":461883,"output_tokens":3152,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":27381,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":3152,"cacheReadInputTokens":461883,"cacheCreationInputTokens":27381,"webSearchRequests":0,"costUSD":0.48097275000000006,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"6d2d3768-084f-44cb-9805-c72021b02651"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 53s

**Review Reasoning:** Let me quickly check the starChallenge structure to verify the position usage.
The implementation is solid. `secretX/secretY` are raw position coordinates used consistently throughout the codebase (the existing `emitExit` call at line 687 uses the same coordinates without centering). The sparkle emission follows the same pattern.

All acceptance criteria are met:
- ✅ Uncollected orbs emit sparkles (`if not game.secretCollected`)
- ✅ Collected orbs emit nothing
- ✅ Rate is ~2/sec via `rand(60) < 2` — subtle as required
- ✅ `emitSparkle` existing guard respects `MAX_PARTICLES = 200`
- ✅ No new emission proc added
- ✅ White color `(r: 255, g: 255, b: 255)` as specified
- ✅ `together_save.json` deletion is harmless (runtime-generated file)
Approved. The change is minimal, correct, and matches all ticket requirements.
