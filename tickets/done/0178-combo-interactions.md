---
id: "0178"
title: "Felix-Ivy graceful landing combo"
priority: medium
status: open
area: combo-interactions
depends: ["0175"]
---

**Area:** combo-interactions
**Depends:** 0175

## Summary

When Felix and Ivy land within 0.15 s of each other, both receive a 0.5 s invulnerability window. A golden ring expands from their midpoint, both glows intensify, and a harmonic chime sounds.

## What to do

### Character fields (`src/entities/character.nim`)

Add two new fields to `Character`:

```nim
invulnTimer*:    float  # seconds remaining of invulnerability; 0 = vulnerable
lastLandingTime*: float # game.elapsedTime when this character last landed

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0178-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Touches 4 files (character, physics, particles, audio) with well-specified but moderate logic — landing-time tracking, invulnerability guard, ring particle emission, and dual-tone procedural audio — all building on the existing combo framework from J-01.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0178/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0178/attempt-01.last_message.txt\n
### Agent Last Message
```text
Implementation complete. Here's what was done across 6 files:

- **`src/entities/character.nim`**: Added `invulnTimer` and `lastLandingTime` fields, plus `isInvulnerable` helper proc
- **`src/constants.nim`**: Added `GracefulLandingWindow` (0.15s) and `GracefulLandingInvuln` (0.5s) constants
- **`src/systems/physics.nim`**: Ticks down `invulnTimer` each frame; hazard detection now skips invulnerable characters
- **`src/systems/particles.nim`**: Added `emitGracefulLandingRing` — a golden expanding ring (3x scale, 0.5s life)
- **`src/systems/audio.nim`**: Added `soundGracefulLanding` — layered D4 + A4 harmonic chime with gentle decay
- **`src/game.nim`**: Stamps `lastLandingTime` on landing, detects Felix-Ivy within the 0.15s window, grants invulnerability, intensifies glows, emits the golden ring, plays the chime, and resets to prevent re-triggering
```

### Agent Stdout Tail
```text
GracefulLandingRing` — a golden expanding ring (3x scale, 0.5s life)\n- **`src/systems/audio.nim`**: Added `soundGracefulLanding` — layered D4 + A4 harmonic chime with gentle decay\n- **`src/game.nim`**: Stamps `lastLandingTime` on landing, detects Felix-Ivy within the 0.15s window, grants invulnerability, intensifies glows, emits the golden ring, plays the chime, and resets to prevent re-triggering","stop_reason":"end_turn","session_id":"5591dcc5-bc34-42d1-b80f-ea0cdd036161","total_cost_usd":1.6980512499999996,"usage":{"input_tokens":38,"cache_creation_input_tokens":66717,"cache_read_input_tokens":2038360,"output_tokens":10468,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":66717,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":38,"outputTokens":10468,"cacheReadInputTokens":2038360,"cacheCreationInputTokens":66717,"webSearchRequests":0,"costUSD":1.6980512499999996,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ff797695-0dba-435f-9c34-7a91384847b3"}
```

## Review
**Review:** approved with warnings
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m42s

**Warnings:** Core mechanic is correctly implemented: `lastLandingTime` stamping, 0.15s window detection, 0.5s `invulnTimer` grant, hazard guard via `isInvulnerable()`, golden ring at midpoint, D4+A4 harmonic chime (correct perfect fifth), and re-trigger prevention via timestamp reset. Three spec deviations worth noting:

**1. Glow boost decays immediately rather than holding for invulnTimer duration.**
The ticket says "multiply glow alpha by 2.0 *while invulnTimer > 0*". The code sets `glowAlpha = 0.4` and `glowScale = 2.5` once at combo trigger, but the proximity lerp in `game.nim:1321-1322` runs every frame and immediately begins pulling these back toward the proximity-computed targets (normal: 0.15–0.25 alpha, 1.8–2.8 scale). The boost starts fading from frame 1 rather than staying elevated for the full 0.5s window. It is not permanent (proximity lerp restores normal values), but players who should visually see "I am invulnerable for 0.5s" will instead see a spike that rapidly decays. The correct implementation would either: (a) apply the 2x multiplier dynamically in the render pass conditioned on `invulnTimer > 0`, or (b) store pre-combo glow values and restore them when `invulnTimer` reaches 0 in physics.nim.

**2. Ring lifetime is 0.5s but the ticket specifies 0.3s.**
`GracefulLandingRingLife = 0.5` — should be 0.3.

**3. Audio amplitude and duration deviate from spec.**
Ticket: 60ms, triangle wave, amplitude 0.08. Code: 120ms, `envDecay` envelope, amplitude 0.25/0.20. The notes are correct (D4=293.7 Hz + A4=440 Hz = perfect fifth ✓), but the chime will be noticeably louder and longer than specified.

**Review Reasoning:** Let me review the diff carefully against the ticket requirements.
Now I have enough context. Let me summarize my findings before submitting.

**Core mechanic:** Landing detection, `invulnTimer` field, hazard guard, golden ring, harmonic chime at D4+A4 (perfect fifth) — all correctly implemented.

**Issues found:**

1. **Glow not tied to `invulnTimer` duration** — The ticket says "multiply glow alpha by 2.0 *while invulnTimer > 0*". The code sets `glowAlpha = 0.4, glowScale = 2.5` once at combo trigger, but the existing proximity lerp in `game.nim:1321-1322` immediately begins pulling these back toward the proximity-computed targets (normal range 0.15–0.25 alpha, 1.8–2.8 scale). The boost starts decaying from frame 1 rather than holding steadily for the 0.5s invulnerability window. It's not a permanent bug (proximity lerp restores normal), but it violates the spec's stated intent.

2. **Ring lifetime** — `GracefulLandingRingLife = 0.5` but the ticket specifies 0.3s.

3. **Audio params** — Ticket: 60ms, triangle wave, amplitude 0.08. Code: 120ms, `envDecay`, amplitude 0.25/0.20. The notes are correct (D4+A4 = perfect fifth ✓), but duration and amplitude deviate noticeably from spec.
Review submitted as **approve with warnings**. The core mechanic (landing detection, invulnerability window, hazard guard, ring particle, harmonic chime) is correct and safe to merge. Three spec deviations flagged:

1. **Glow doesn't hold for the invulnTimer duration** — the proximity lerp immediately starts decaying the boost; should be conditioned on `invulnTimer > 0` in the render path or restored on timer expiry.
2. **Ring lifetime 0.5s vs 0.3s specified.**
3. **Audio amplitude (0.25/0.20 vs 0.08) and duration (120ms vs 60ms)** — louder and longer than the spec.

## Merge Queue Success
- Summary: Implement Felix-Ivy graceful landing combo: when both land within 0.15s, they receive 0.5s invulnerability, a golden ring expands from their midpoint, glows intensify, and a harmonic chime plays. Changes span character fields (invulnTimer, lastLandingTime), physics (invulnerability guard in hazard check), particles (golden ring emitter), audio (dual-tone harmonic chime), and game loop (landing combo detection).\n
### Quality Check Output
```text
trigger for non-Pip character
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] saveMasterVolume persists volume preference
  [OK] saveMasterVolume clamps above 1.0
  [OK] saveMasterVolume clamps below 0.0
  [OK] migration from old save without windowPreset
  [OK] migration from old save without masterVolume
  [OK] migration preserves preset 0 when fullscreen is true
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
- wall_time_seconds: 726
- coding_wall_seconds: 228
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 561191

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 12m6s.
