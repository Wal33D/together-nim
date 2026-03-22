# Proximity glow blending

**Area:** limbic-resonance

Make character glows proximity-aware: glows expand and brighten when characters are near each other, shrink and dim when alone.

## What exists

`src/systems/renderer.nim` renders a 3-pass additive glow halo per character with fixed scales (1.8× inactive, 2.7× active). Glows do not react to other characters' proximity. Additive blending is already enabled via `BlendMode_Add`, so overlapping glows naturally brighten.

`src/entities/character.nim` has no proximity-derived glow state.

## What to do

**Add fields to `Character` in `src/entities/character.nim`:**
- `glowScale: float` — current glow scale multiplier (default 1.8).
- `glowAlpha: float` — current glow base alpha (default 0.15).

**Proximity calculation in `src/game.nim`** (playing state, after physics, before rendering):
- For each character, compute `minDistToAny: float` = minimum distance to any other non-dying character.
- Store result in a local array (precomputed once per frame, reused for both rendering and audio).

**Smooth lerp** of `glowScale` and `glowAlpha` toward targets at 4.0/s:
- **Alone (minDistToAny > 120px):** target scale = 1.2, target alpha = 0.08.
- **Companion (minDistToAny ≤ 120px):** target scale = `1.8 + 1.0 * (1.0 - minDistToAny / 120.0)`, target alpha = `0.15 + 0.10 * (1.0 - minDistToAny / 120.0)`.
- **Full group (all active characters within 120px of at least one other):** additional warm gold tint: blend character color with `#FFD700` at 15% using Chroma `mix()`, and multiply alpha by 1.3 (capped at 0.25 to avoid blow-out).

**Renderer change:** in the glow pass in `src/systems/renderer.nim`, replace the hard-coded `glowScale`/`glowAlpha` lookups with `ch.glowScale` and `ch.glowAlpha`.

**Blow-out prevention:** when more than 3 characters are nearby, divide per-character glow alpha by `sqrt(nearbyCount)` to prevent additive accumulation from washing out to white.

**Files:** `src/entities/character.nim` (new fields), `src/game.nim` (precompute min distances, lerp glow state), `src/systems/renderer.nim` (use dynamic glow values)

## Testing

Two characters far apart: glows are dim and small. Move them together: glows expand and brighten smoothly as they approach. All 6 together: warm gold tint appears, rich overlapping light. Separate them: glows smoothly shrink back. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0076-proximity-glow-blending

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change with well-specified formulas and thresholds; moderate logic for proximity calculation, three-state lerp, and blow-out prevention, but the detailed spec and existing additive blending infrastructure reduce ambiguity to likely one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0076-proximity-glow-blending/.scriptorium/logs/0076/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0076-proximity-glow-blending/.scriptorium/logs/0076/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Three files changed:

- **`src/entities/character.nim`** — added `glowScale`, `glowAlpha`, `glowGoldMix` fields with defaults (1.8, 0.15, 0.0)
- **`src/game.nim`** — added `ProximityGlowRange` constant (120px) and proximity glow calculation block that precomputes min distances, determines full-group state, lerps glow values at 4.0/s, applies gold tint and blow-out prevention
- **`src/systems/renderer.nim`** — replaced hard-coded glow scale/alpha with `ch.glowScale`/`ch.glowAlpha`, applies gold tint via `chroma.mix()` when `glowGoldMix > 0`
```

### Agent Stdout Tail
```text
1.8, 0.15, 0.0)\n- **`src/game.nim`** — added `ProximityGlowRange` constant (120px) and proximity glow calculation block that precomputes min distances, determines full-group state, lerps glow values at 4.0/s, applies gold tint and blow-out prevention\n- **`src/systems/renderer.nim`** — replaced hard-coded glow scale/alpha with `ch.glowScale`/`ch.glowAlpha`, applies gold tint via `chroma.mix()` when `glowGoldMix > 0`","stop_reason":"end_turn","session_id":"c96f9894-88df-4d1a-af44-5530e1bce730","total_cost_usd":0.92556025,"usage":{"input_tokens":14,"cache_creation_input_tokens":54471,"cache_read_input_tokens":506243,"output_tokens":13277,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":54471,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":14,"outputTokens":13277,"cacheReadInputTokens":506243,"cacheCreationInputTokens":54471,"webSearchRequests":0,"costUSD":0.92556025,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"341d66ae-33aa-4d67-9034-012532ae061f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 49s

## Merge Queue Success
- Summary: Add proximity-aware glow blending: character glows expand/brighten when near others, shrink/dim when alone, warm gold tint for full group, with blow-out prevention for dense clusters.\n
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
- wall_time_seconds: 708
- coding_wall_seconds: 214
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 362850

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 11m48s.
