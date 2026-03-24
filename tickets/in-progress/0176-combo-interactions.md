---
id: "0176"
title: "Pip-Bruno super bounce combo"
priority: high
status: open
area: combo-interactions
depends: ["0175"]
---

**Area:** combo-interactions
**Depends:** 0175

## Summary

Implement the Pip-Bruno super bounce: when Pip stands on Bruno and jumps, Pip launches at 1.5× normal jump velocity. Bruno plays a squash animation. A burst of particles emits from the contact point and a layered spring+thud sound plays.

## What to do

### Physics (`src/systems/physics.nim`)

- Detect: active character is Pip, `ridingCharacterId` points to Bruno.
- Override Pip's `vy` with `JumpVelocity * 1.5` (i.e. `-675` px/s; define `SuperBounceMultiplier = 1.5` in `src/constants.nim`).
- Pip's existing `doubleJump` ability remains available after the super bounce (no changes needed — just don't consume it on launch).

### Bruno squash animation (`src/entities/character.nim` / physics)

- Set `squashX = 1.3`, `squashY = 0.7` on Bruno with a `0.15 s` ease-out-elastic recovery.
- These fields already exist from B-09b; only the trigger is new.

### Particles (`src/systems/particles.nim`)

Add:

```nim
proc emitSuperBounce*(x, y: float) =
  ## Emit 10 particles in a 90-degree upward fan from (x, y).
  ## Pink (#FF6B9D) and brown (#6B4423) mixed, velocity 100–200 px/s, life 0.4 s.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0176-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Four-file change (physics, particles, audio, constants) but each modification is well-scoped and builds on existing infrastructure from J-01 combo framework and B-09b squash fields; audio synthesis layering adds moderate complexity but follows established patterns.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0176/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0176/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of the changes:

**Constants** (`src/constants.nim`): Added `SuperBounceMultiplier = 1.5`.

**Physics** (`src/systems/physics.nim`): Added `applySuperBounce` proc that detects when Pip (colorIndex 0, doubleJump ability) is grounded and riding Bruno (colorIndex 2), then overrides Pip's `vy` to `JUMP_VELOCITY * 1.5` (-570 px/s), sets Bruno's squash to 1.3x/0.7y, and returns contact point coordinates for particle/sound triggering. Returns a `SuperBounceResult` so the caller can emit particles and play sound.

**Particles** (`src/systems/particles.nim`): Added `emitSuperBounce` proc — 10 particles in a 90° upward fan, randomly alternating pink (#FF6B9D) and brown (#6B4423), velocity 100–200 px/s, 0.4s lifetime.

**Audio** (`src/systems/audio.nim`): Added `soundSuperBounce` — layered spring+thud: low 100→80 Hz thud (40ms, decay) followed by rising 300→600 Hz spring tone (100ms, decay).

**Tests**: 5 physics tests (trigger, squash, no-ride guard, non-Pip guard, velocity check) and 2 particle tests (count, lifetime) — all passing.
```

### Agent Stdout Tail
```text
nk (#FF6B9D) and brown (#6B4423), velocity 100–200 px/s, 0.4s lifetime.\n\n**Audio** (`src/systems/audio.nim`): Added `soundSuperBounce` — layered spring+thud: low 100→80 Hz thud (40ms, decay) followed by rising 300→600 Hz spring tone (100ms, decay).\n\n**Tests**: 5 physics tests (trigger, squash, no-ride guard, non-Pip guard, velocity check) and 2 particle tests (count, lifetime) — all passing.","stop_reason":"end_turn","session_id":"6ed40e96-d13d-4431-8a43-a775982cc15f","total_cost_usd":1.5546654999999996,"usage":{"input_tokens":35,"cache_creation_input_tokens":68454,"cache_read_input_tokens":1756606,"output_tokens":9934,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":68454,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":35,"outputTokens":9934,"cacheReadInputTokens":1756606,"cacheCreationInputTokens":68454,"webSearchRequests":0,"costUSD":1.5546654999999996,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"54162a03-046e-4af3-8fb1-d3e9fe1c7cc8"}
```
