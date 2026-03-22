# Per-act tonal palettes for ambient music

**Area:** audio-gameplay
**Depends:** 0039

Parameterize the ambient music system so each act plays in a distinct musical key, with crossfades between acts.

## What to do

### Define tonal palettes

Add to `src/constants.nim`:
```nim
type
  TonalPalette* = object
    baseFreqs*: array[3, float]   # root, third, fifth (or equivalent intervals)
    name*: string

const ActPalettes*: array[5, TonalPalette] = [
  TonalPalette(baseFreqs: [261.6, 329.6, 392.0], name: "C major"),     # Act 1
  TonalPalette(baseFreqs: [349.2, 440.0, 523.3], name: "F major"),     # Act 2
  TonalPalette(baseFreqs: [293.7, 349.2, 440.0], name: "D minor"),     # Act 3
  TonalPalette(baseFreqs: [220.0, 261.6, 329.6], name: "A minor"),     # Act 4
  TonalPalette(baseFreqs: [261.6, 392.0, 0.0],   name: "C open fifth"),# Act 5
]
```

### Audio system integration

In `src/systems/audio.nim`:
- Add `currentPalette: TonalPalette` and `targetPalette: TonalPalette` and `paletteCrossfadeT: float` to audio state
- Modify the music bed synthesis to use `currentPalette.baseFreqs` for the oscillator frequencies instead of fixed constants
- Add `setActPalette(palette: TonalPalette)` proc: if palette differs from current, set `targetPalette = palette` and start crossfade (`paletteCrossfadeT = 0.0`)
- During crossfade: interpolate frequencies `lerp(currentPalette.baseFreqs[i], targetPalette.baseFreqs[i], paletteCrossfadeT)` and amplitudes (fade old out, new in) over 2–3 seconds (`paletteCrossfadeT += dt / 2.5`)
- When `paletteCrossfadeT >= 1.0`: set `currentPalette = targetPalette`

### Level load integration

In `src/game.nim` or `src/systems/levels.nim`, on level load:
- Compute act from level number (1–6=1, 7–12=2, 13–18=3, 19–24=4, 25–30=5)
- Call `audio.setActPalette(ActPalettes[actIndex])`

## Files

`src/systems/audio.nim`, `src/constants.nim`, `src/game.nim`

## Testing

Play levels 1 and 7 back-to-back: music noticeably shifts tone between acts. Cross an act boundary mid-session: smooth 2–3s crossfade rather than an abrupt switch. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0060-per-act-tonal-palettes

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change with well-specified instructions; the crossfade interpolation in the audio callback is the trickiest part but the ticket provides clear implementation details, likely one attempt with small risk of a retry for audio artifacts.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0060-per-act-tonal-palettes/.scriptorium/logs/0060/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0060-per-act-tonal-palettes/.scriptorium/logs/0060/attempt-01.last_message.txt\n
### Agent Last Message
```text
Changes submitted. Here's a summary of what was done:

**`src/constants.nim`** — Added `TonalPalette` object type and `ActPalettes` constant array with 5 palettes (C major, F major, D minor, A minor, C open fifth).

**`src/systems/audio.nim`** — Added palette crossfade state (`gCurrentPalette`, `gTargetPalette`, `gPaletteCrossfadeT`, `gCrossfading`). Modified `mixMusicTracks` to scale all music frequencies by the palette ratio (blended root / default root), advancing the crossfade per buffer. Added `setActPalette` proc (with mutex locking) and a no-op stub for non-audio builds.

**`src/game.nim`** — In `loadLevel`, computes the act from the level number and calls `setActPalette` with the matching palette.
```

### Agent Stdout Tail
```text
`gTargetPalette`, `gPaletteCrossfadeT`, `gCrossfading`). Modified `mixMusicTracks` to scale all music frequencies by the palette ratio (blended root / default root), advancing the crossfade per buffer. Added `setActPalette` proc (with mutex locking) and a no-op stub for non-audio builds.\n\n**`src/game.nim`** — In `loadLevel`, computes the act from the level number and calls `setActPalette` with the matching palette.","stop_reason":"end_turn","session_id":"49d0bfdc-dded-4eb1-af99-e746fbdc8eca","total_cost_usd":1.28328025,"usage":{"input_tokens":27,"cache_creation_input_tokens":63031,"cache_read_input_tokens":1252553,"output_tokens":10517,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":63031,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":27,"outputTokens":10517,"cacheReadInputTokens":1252553,"cacheCreationInputTokens":63031,"webSearchRequests":0,"costUSD":1.28328025,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"3d9ec121-bd0c-42e1-ba97-04c715440ef6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m18s
