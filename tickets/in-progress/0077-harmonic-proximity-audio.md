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
