# Harmonic proximity audio

**Area:** limbic-resonance

Add 6 per-character sine oscillators to the audio mixer that harmonize based on proximity, layering on top of the existing ambient music bed.

## What exists

`src/systems/audio.nim` has a two-track ambient music bed (`gMusicTracks[2]`) using `MusicTrack` objects with the existing `TonalPalette` / `ActPalettes` system. The per-sample audio callback mixes sine waves. There are no per-character oscillators. `src/constants.nim` has `TonalPalette` and `ActPalettes`.

## What to do

**Character note assignments (add to `src/constants.nim`):**
Define frequency ratios relative to the palette root (not absolute Hz) so they transpose automatically when the act palette changes:
- Pip: root × 4.0 (two octaves up — bright, curious)
- Luca: root × 2.5 (major tenth above root — dreamy)
- Bruno: root × 0.5 (one octave below — grounding)
- Cara: root × 3.75 (major seventh × 2 — nimble)
- Felix: root × 2.25 (major ninth — patient)
- Ivy: root × 3.36 (major sixth × 2 — graceful)

**Add to `src/systems/audio.nim`:**
- `CharOscillator` object with fields: `phase: float`, `targetAmp: float`, `currentAmp: float`, `vibratoPhase: float`.
- `gCharOscillators: array[6, CharOscillator]` global.
- `setCharacterDistance*(charIdx: int, distToNearest: float)` proc — called from `game.nim` each frame with the precomputed distance. Sets `targetAmp`:
  - `> 200px`: `0.03`, intermittent (toggle on for 2s, off for 4s using a phase counter).
  - `≤ 200px`: `0.03 + 0.07 * (1.0 - dist / 200.0)` — up to 0.10 at touching.
- In the audio callback, after mixing music tracks, mix character oscillators:
  - Lerp `currentAmp` toward `targetAmp` at 2.0/s (per-buffer lerp, not per-sample).
  - For each sample: `freq = baseFreq + 2.0 * sin(vibratoPhase * TWO_PI)` (±2Hz vibrato at 5Hz).
  - Mix sine wave at `freq` with `currentAmp` into the buffer.
  - Advance `vibratoPhase += 5.0 / SAMPLE_RATE`.
- Apply palette crossfade to character oscillator frequencies the same way it applies to music tracks.

**Call site in `src/game.nim`:** use the precomputed distance matrix (shared with proximity glow from ticket 0076) to call `setCharacterDistance(i, minDist)` for each character index.

**Files:** `src/systems/audio.nim`, `src/constants.nim`, `src/game.nim`

## Testing

Single character alone: faint, intermittent tone. Bring two characters together: interval emerges and sustains. All 6 together: full warm chord. Separate them: chord thins smoothly. No audio pops on transitions. `make test` passes (audio procs are no-ops when compiled without `-d:withAudio`).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0077-harmonic-proximity-audio

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change adding 6 oscillators to an existing sine-wave audio callback with amplitude lerping and vibrato — the DSP patterns already exist in the codebase and the spec is highly prescriptive, but integration with palette crossfade and the distance matrix adds moderate complexity.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0077-harmonic-proximity-audio/.scriptorium/logs/0077/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0077-harmonic-proximity-audio/.scriptorium/logs/0077/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 3 files:

- **`src/constants.nim`**: Added `CharFreqRatios` array with 6 frequency ratios (Pip 4.0, Luca 2.5, Bruno 0.5, Cara 3.75, Felix 2.25, Ivy 3.36) relative to the palette root.
- **`src/systems/audio.nim`**: Added `CharOscillator` type with phase/amplitude/vibrato fields, `gCharOscillators[6]` global, `mixCharOscillators` proc (per-buffer amplitude lerp at 2.0/s, ±2Hz vibrato at 5Hz, palette-scaled frequencies), and `setCharacterDistance` proc (intermittent 2s-on/4s-off at >200px, smooth 0.03–0.10 ramp at ≤200px). `mixMusicTracks` now returns `paletteScale` so both music and character oscillators share it.
- **`src/game.nim`**: Added `setCharacterDistance(i, minDists[i])` call in the proximity glow block, reusing the existing distance matrix.
```

### Agent Stdout Tail
```text
r-buffer amplitude lerp at 2.0/s, ±2Hz vibrato at 5Hz, palette-scaled frequencies), and `setCharacterDistance` proc (intermittent 2s-on/4s-off at >200px, smooth 0.03–0.10 ramp at ≤200px). `mixMusicTracks` now returns `paletteScale` so both music and character oscillators share it.\n- **`src/game.nim`**: Added `setCharacterDistance(i, minDists[i])` call in the proximity glow block, reusing the existing distance matrix.","stop_reason":"end_turn","session_id":"9711e940-e819-4c75-bfff-ea6bfd9e4cbe","total_cost_usd":0.95080925,"usage":{"input_tokens":25,"cache_creation_input_tokens":53329,"cache_read_input_tokens":872006,"output_tokens":7255,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":53329,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":25,"outputTokens":7255,"cacheReadInputTokens":872006,"cacheCreationInputTokens":53329,"webSearchRequests":0,"costUSD":0.95080925,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"69570773-9b91-4595-8f9c-a0f9455f926a"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m11s
