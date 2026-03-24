---
id: "0158"
title: "Universal landing dust puffs for all characters"
filename: "0158-universal-landing-dust.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

Ensure all 6 characters emit landing dust puffs on ground contact, with intensity and size scaled per character.

**What to do:**

1. In `src/systems/particles.nim`, update `emitLanding()` (or create it if missing) so it accepts a character type parameter and a fall velocity magnitude:
   - **Particle count:** `3 + clamp(int(fallSpeed / 100), 0, 5)` — short falls produce 3–4 particles, hard falls produce 6–8.
   - **Particle color:** `chroma.mix(charColor, Color(r:0.5, g:0.5, b:0.5, a:1.0), 0.5)` — warm gray tint of character color.
   - **Per-character size/spread overrides:**
     - Bruno: radius 5px, spread angle 140° (widest), life 0.35s
     - Pip: radius 2px, spread angle 90°, life 0.20s
     - All others: radius 3px, spread angle 110°, life 0.28s
   - Particles emit from the character's feet in a downward arc; use velocity ~40–80 px/s, gravity pulls them down quickly.

2. In `src/game.nim` and/or `src/systems/physics.nim`, audit every landing detection site. Remove any character-type guard that prevents `emitLanding()` from firing. All 6 characters must call it on ground contact after falling.

3. Constants (spread angles, particle counts, fall speed threshold) use PascalCase at the top of the relevant file.

**Coding notes:**
- Reference character colors from `src/constants.nim`, not hardcoded hex values.
- Use `vmath` for velocity/angle math.
- Use `chroma` `mix()` for the gray-tint blend.

**Files:** `src/systems/particles.nim`, `src/game.nim` or `src/systems/physics.nim`

**Testing:** Drop each of the 6 characters from a height. All produce dust puffs. Bruno's dust is visibly larger/wider than Pip's. A short hop produces fewer particles than a long fall.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0168-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Multi-file change across particles.nim and game.nim/physics.nim, but the particle system already has 14 emission types providing clear patterns to follow; per-character branching and formula logic are well-specified, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0168/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0168/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The merge request has been enqueued. Here's a summary of the changes:

**`src/systems/particles.nim`**
- Added import for `CharacterAbility` from `entities/character`
- Added PascalCase landing constants at the top (spread angles, radii, lifetimes, speed range)
- Added `blendWithGray` helper for the warm gray tint blend
- Rewrote `emitLanding` to accept `ability` and `fallSpeed` parameters:
  - Particle count: `3 + clamp(int(fallSpeed / 100), 0, 5)` — 3-8 particles based on fall velocity
  - Per-character overrides: Bruno (5px/140°/0.35s), Pip (2px/90°/0.20s), others (3px/110°/0.28s)
  - Downward arc emission with 40-80 px/s velocity, gravity-affected

**`src/game.nim`**
- Updated `emitLandingParticles` signature to accept `ability` and `fallSpeed`
- Updated call site to pass `landed.ability` and `landed.fallVelocity` from the physics result

No changes needed in `physics.nim` — landing detection already fires for all 6 characters without any character-type guard.
```

### Agent Stdout Tail
```text
10°/0.28s)\n  - Downward arc emission with 40-80 px/s velocity, gravity-affected\n\n**`src/game.nim`**\n- Updated `emitLandingParticles` signature to accept `ability` and `fallSpeed`\n- Updated call site to pass `landed.ability` and `landed.fallVelocity` from the physics result\n\nNo changes needed in `physics.nim` — landing detection already fires for all 6 characters without any character-type guard.","stop_reason":"end_turn","session_id":"74b02f12-a242-4309-8595-862d331ea468","total_cost_usd":1.0006412500000001,"usage":{"input_tokens":25,"cache_creation_input_tokens":46251,"cache_read_input_tokens":843945,"output_tokens":11579,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":46251,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":25,"outputTokens":11579,"cacheReadInputTokens":843945,"cacheCreationInputTokens":46251,"webSearchRequests":0,"costUSD":1.0006412500000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c22384bf-7173-4a4f-8be2-697f688b5aca"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 3m17s

**Review Reasoning:** Let me read the relevant files to do a thorough review.

## Merge Queue Success
- Summary: Updated emitLanding() in particles.nim to accept CharacterAbility and fallSpeed parameters. Particle count scales with fall velocity (3-8 particles). Per-character overrides: Bruno gets 5px radius/140° spread/0.35s life, Pip gets 2px/90°/0.20s, all others get 3px/110°/0.28s. Color is a 50% gray-tinted blend of character color. Updated game.nim call site to thread ability and fallVelocity from the physics landing detection. No character-type guards found — all 6 characters already trigger landing particles.\n
### Quality Check Output
```text
platform uses sinusoidal ease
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
- wall_time_seconds: 1148
- coding_wall_seconds: 227
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 385510

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 19m8s.
