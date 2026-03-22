# Character switch flourish

**Area:** visual-effects

Add a white flash ring on the newly active character and a brightness dim on the previously active character when switching.

## What to do

### Ring particle type

Add an expanding ring particle to `src/systems/particles.nim`:

```nim
type
  RingParticle* = object
    x*, y*: float
    baseW*, baseH*: float    # character dimensions at spawn
    life*, maxLife*: float
    color*: Color
```

The ring renders as a rect outline (not filled) that expands from character size to 2× over its lifetime, while alpha fades 1.0→0.0.

Add `ringParticles: seq[RingParticle]` to `ParticleSystem`.

Add:
- `emitSwitchRing(system, x, y, w, h, color)` — spawns 1 `RingParticle`
- `updateRingParticles(system, dt)` — advance life, remove dead rings

In the renderer, draw ring particles as rect outlines (4 line-rects or Boxy stroke rect) after drawing characters.

### On character switch

In `src/game.nim` (or wherever `activeCharacter` changes):
1. Call `particles.emitSwitchRing(newChar.x, newChar.y, charW, charH, white)`
2. Store previous active character index; in renderer, dim it:
   - Apply a darkening overlay to the previous character rect using chroma's `darken(charColor, 0.2)` for 0.3s
   - Track `charDimTimer: float` — decrements each frame; while > 0, use dimmed color; when ≤ 0, restore

### Sound

Play `soundCharSwitch` (already defined in `src/systems/audio.nim`) on character switch.

## Files

`src/systems/particles.nim`, `src/systems/renderer.nim`, `src/game.nim`

## Testing

Visual: press 1–6 to switch characters. A white ring expands and fades on the newly active character. The previously active character dims briefly. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0057-character-switch-flourish

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change (particles, renderer, game) adding a new particle type, emit/update logic, dim timer, and sound trigger — moderate complexity with clear spec, likely one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0057-character-switch-flourish/.scriptorium/logs/0057/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0057-character-switch-flourish/.scriptorium/logs/0057/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across three files:

- **particles.nim**: Added `RingParticle` type and `ringParticles` seq to `ParticleSystem`. Added `emitSwitchRing` (spawns 1 ring) and `updateRingParticles` (ticks life, removes dead). Ring update is called from the existing `update` proc.
- **game.nim**: Added `charDimTimer` and `prevActiveCharacterIndex` fields to `Game`. Both `selectActiveCharacter` and `cycleActiveCharacter` now emit the white ring, set the dim timer to 0.3s, and play `soundCharSwitch`. The dim timer decrements each frame in the `playing` update.
- **renderer.nim**: Ring particles render as expanding rect outlines (1x→2x) with fading alpha after the character loop. A dark overlay dims the previous character while `charDimTimer > 0`.
```

### Agent Stdout Tail
```text
haracterIndex` fields to `Game`. Both `selectActiveCharacter` and `cycleActiveCharacter` now emit the white ring, set the dim timer to 0.3s, and play `soundCharSwitch`. The dim timer decrements each frame in the `playing` update.\n- **renderer.nim**: Ring particles render as expanding rect outlines (1x→2x) with fading alpha after the character loop. A dark overlay dims the previous character while `charDimTimer > 0`.","stop_reason":"end_turn","session_id":"13f54103-702a-4dcb-9737-da952c6ea975","total_cost_usd":1.34761525,"usage":{"input_tokens":23,"cache_creation_input_tokens":71501,"cache_read_input_tokens":1235538,"output_tokens":11314,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":71501,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":23,"outputTokens":11314,"cacheReadInputTokens":1235538,"cacheCreationInputTokens":71501,"webSearchRequests":0,"costUSD":1.34761525,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"bb989633-869e-47c9-9969-e9bb8c2fd5c4"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 49s
