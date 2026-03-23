**Filename:** 0126-proximity-threshold-audio-cues.md
**Area:** limbic-resonance
**Priority:** high

## Proximity threshold audio cues (reunion chime and separation sigh)

### What exists

The harmonic oscillator amplitude fades smoothly when characters enter or
leave proximity. There is no discrete audio event at the moment of
contact or parting — the emotional beat is silent.

### What to do

**`src/systems/audio.nim`** — add two new `SoundKind` variants:

```nim
soundReunion, soundSeparation

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0126-limbic-resonance

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Adds two new SoundKind variants with procedural synthesis and proximity threshold-crossing detection across audio.nim and game logic — follows existing sound effect patterns but requires state tracking for discrete trigger events.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0126/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0126/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**`src/systems/audio.nim`:**
- Added `soundReunion` and `soundSeparation` to the `SoundKind` enum
- **Reunion chime**: two-note ascending sequence (G4→C5 ramp-up, C5→E5 decay) — warm bloom
- **Separation sigh**: two-note descending sequence (A4→E4 decay, E4→A3 ramp-down) — soft fade
- Added `wasNear` field to `CharOscillator` for per-character state tracking
- Added `ProximityThreshold = 120.0` constant (matches `ProximityGlowRange`)
- Updated `setCharacterDistance` to detect threshold crossings and fire the one-shot sounds

**`tests/test_audio_limbic.nim`:**
- Added test for `soundReunion`/`soundSeparation` stub calls
- Added test for proximity threshold crossing (far→near→far sequence)
```

### Agent Stdout Tail
```text
de\n- Added `wasNear` field to `CharOscillator` for per-character state tracking\n- Added `ProximityThreshold = 120.0` constant (matches `ProximityGlowRange`)\n- Updated `setCharacterDistance` to detect threshold crossings and fire the one-shot sounds\n\n**`tests/test_audio_limbic.nim`:**\n- Added test for `soundReunion`/`soundSeparation` stub calls\n- Added test for proximity threshold crossing (far→near→far sequence)","stop_reason":"end_turn","session_id":"1c142ca7-92e9-440c-a693-5af23d8c83a0","total_cost_usd":0.75970925,"usage":{"input_tokens":25,"cache_creation_input_tokens":35059,"cache_read_input_tokens":765381,"output_tokens":6311,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":35059,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":25,"outputTokens":6311,"cacheReadInputTokens":765381,"cacheCreationInputTokens":35059,"webSearchRequests":0,"costUSD":0.75970925,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8cdd7665-f0b4-48a3-a8b5-9569dc3c8178"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 48s

**Review Reasoning:** Let me review the diff against the ticket requirements.
The implementation looks correct. Here's my assessment:

**Requirements check:**
- `soundReunion` / `soundSeparation` variants added to `SoundKind` enum ✓
- Procedural synthesis: reunion = ascending two-note chime (G4→C5 ramp-up, C5→E5 decay), separation = descending sigh (A4→E4 decay, E4→A3 ramp-down) ✓
- `wasNear: bool` state tracking per character oscillator ✓
- `ProximityThreshold = 120.0` constant (matching `ProximityGlowRange`) ✓
- Threshold-crossing detection in `setCharacterDistance` with correct edge semantics (far→near = reunion, near→far = separation) ✓
- **Mutex correctness**: sounds fired _outside_ the lock to avoid nesting — good ✓
- Tests cover enum existence, `playSound` accepts both variants, and threshold crossing doesn't crash ✓
- Code conventions: PascalCase constant, doc comment inside proc, `const` block grouping, no unrelated changes ✓

**No issues found.** The implementation is minimal, correct, and follows all project conventions.
Approved. The implementation correctly satisfies all ticket requirements with clean, minimal code and proper mutex hygiene (sounds fired outside the lock to avoid nesting).
