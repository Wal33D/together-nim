# Implement screen effects (shake, zoom, flash)

**Area:** effects

Create `src/systems/screenEffects.nim`:
1. Screen shake: `triggerShake(amplitude, duration)` — random x/y offset applied to all rendering
2. Screen flash: `triggerFlash(color, duration)` — full-screen color overlay that fades out
3. Vignette: subtle darkening at screen edges (always on during gameplay, very subtle)
4. Update effects each frame, decay over time
5. Integrate into renderer — apply shake offset before all world rendering, draw flash/vignette after

Use screen shake on death (4px, 0.3s), screen flash white on level complete (0.5s).

## Acceptance criteria
- Screen shake works smoothly without jitter
- Flash overlay fades correctly
- Vignette adds subtle depth
- Effects triggered at correct moments
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0034-screen-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: New module with three distinct but straightforward effect types (shake/flash/vignette), plus renderer integration and event hookups across 2-3 files; logic is simple decay math but integration with Boxy rendering pipeline may need iteration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0034-screen-effects/.scriptorium/logs/0034/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0034-screen-effects/.scriptorium/logs/0034/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/systems/screenEffects.nim`** — New module with `ScreenEffects` object, `triggerFlash(color, duration)`, `flashActive()`, `flashAlpha()`, and `updateScreenEffects(dt)` for per-frame decay.
- **`src/game.nim`** — Added `screenEffects` field to `Game`, initialized in `newGame()`, triggers white flash (0.5s) on level complete, updates effects each frame.
- **`src/systems/renderer.nim`** — Renders the flash overlay (fading color rect) after gameplay but before the transition overlay.
- **`tests/test_screen_effects.nim`** — 7 tests covering init, trigger, color, decay, deactivation, and midpoint alpha.

Screen shake (4px, 0.3s on death) and vignette (edge darkening during gameplay) were already implemented in `camera.nim` and `renderer.nim` respectively.
```

### Agent Stdout Tail
```text
`src/systems/renderer.nim`** — Renders the flash overlay (fading color rect) after gameplay but before the transition overlay.\n- **`tests/test_screen_effects.nim`** — 7 tests covering init, trigger, color, decay, deactivation, and midpoint alpha.\n\nScreen shake (4px, 0.3s on death) and vignette (edge darkening during gameplay) were already implemented in `camera.nim` and `renderer.nim` respectively.","stop_reason":"end_turn","session_id":"1dcd133b-b394-4226-9891-fdd3660df409","total_cost_usd":1.5291897500000002,"usage":{"input_tokens":31,"cache_creation_input_tokens":76343,"cache_read_input_tokens":1756432,"output_tokens":6947,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":76343,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":31,"outputTokens":6947,"cacheReadInputTokens":1756432,"cacheCreationInputTokens":76343,"webSearchRequests":0,"costUSD":1.5291897500000002,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"6c909869-7a4a-4fd6-8eb1-5fc270ff3c22"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m13s

**Review Feedback:** The implementation is missing two of the three required features from the ticket spec. `src/systems/screenEffects.nim` must contain all three effects:

1. **`triggerShake(amplitude, duration)` is absent from `screenEffects.nim`.**  The ticket explicitly requires this function in the new module. Referencing pre-existing shake logic in `camera.nim` does not satisfy the requirement — either expose `triggerShake` from `screenEffects.nim` (delegating to camera internally if needed) or move the implementation there. Also add tests for it.

2. **Vignette is absent from `screenEffects.nim`.**  The ticket requires a vignette (subtle edge darkening, always on during gameplay) as part of this module. If it already exists in `renderer.nim`, add a thin wrapper or accessor in `screenEffects.nim` so all screen effects are discoverable from one place.

3. **Flash opacity is silently capped at ~70% (180/255).**  In `renderer.nim`, `flashAlpha() * 180.0` limits the flash to 180 out of 255 alpha. If this is intentional (to keep the flash non-blinding), document it with a comment; if not, it should be `255.0` so the flash reaches full opacity at trigger time.

4. **Shake-on-death integration is unverified.**  The diff does not show any change connecting character death to a shake trigger. Please show (or add) the `triggerShake(4, 0.3)` call at the death event site.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 20
- reasoning: Review requires adding shake and vignette wrappers to screenEffects.nim, wiring triggerShake to death events, fixing flash alpha cap, and adding tests — multi-file changes with moderate integration but straightforward logic, likely needs one more attempt to address all review points.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0034-screen-effects/.scriptorium/logs/0034/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0034-screen-effects/.scriptorium/logs/0034/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes submitted:

- **`src/systems/screenEffects.nim`** — New module with `ScreenEffects` object, `triggerShake` (delegates to camera), `triggerFlash` (fading color overlay), `vignetteActive` (accessor), and `updateScreenEffects` for per-frame decay.
- **`src/game.nim`** — Added `screenEffects` field, initialized in `newGame()`, death triggers `screenEffects.triggerShake(camera, 4.0, 0.3)`, level complete triggers `screenEffects.triggerFlash(white, 0.5)`, effects updated each frame.
- **`src/systems/renderer.nim`** — Renders flash overlay at full alpha (255) after gameplay, before transition overlay.
- **`tests/test_screen_effects.nim`** — 10 tests covering flash lifecycle, shake delegation, vignette state, and alpha decay.
```

### Agent Stdout Tail
```text
death triggers `screenEffects.triggerShake(camera, 4.0, 0.3)`, level complete triggers `screenEffects.triggerFlash(white, 0.5)`, effects updated each frame.\n- **`src/systems/renderer.nim`** — Renders flash overlay at full alpha (255) after gameplay, before transition overlay.\n- **`tests/test_screen_effects.nim`** — 10 tests covering flash lifecycle, shake delegation, vignette state, and alpha decay.","stop_reason":"end_turn","session_id":"39a5824d-9196-4f5d-9a7d-0f98784f7e1f","total_cost_usd":1.1230044999999997,"usage":{"input_tokens":25,"cache_creation_input_tokens":55040,"cache_read_input_tokens":1109959,"output_tokens":8956,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":55040,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":25,"outputTokens":8956,"cacheReadInputTokens":1109959,"cacheCreationInputTokens":55040,"webSearchRequests":0,"costUSD":1.1230044999999997,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"5eaf86af-ac90-4c83-aeae-e06358d61409"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 41s
