# Area G — Limbic Resonance

**Goal:** Proximity = warmth, separation = loneliness. Players feel the friendship through sight and sound.

**Priority:** High — this is the emotional core of the game. The mechanical cooperation (puzzles) becomes emotionally resonant when the audiovisual environment responds to togetherness.

---

## Current State

**Character glow:** `src/systems/renderer.nim` (897 lines) renders a 3-pass additive glow halo around each character. The glow uses the character's color at low alpha, with pulsing intensity (sine modulation). Active character has brighter glow. Color warms toward gold based on contentment. However, glow radius and alpha are not proximity-aware — each glow is rendered independently of other characters' positions. When two characters are adjacent, their additive glows overlap naturally but the glow doesn't dynamically expand or contract based on proximity.

**Render backend:** `src/systems/render_backend.nim` supports `BlendMode` enum (None, Blend, Add). Additive blending is available and used for glow rendering.

**Audio system:** `src/systems/audio.nim` (589 lines) uses CoreAudio (AudioQueue FFI) with procedural sine wave synthesis. It has:
- `TonalPalette` type with base frequencies per act (5 palettes: C major, F major, D minor, A minor, C open fifth)
- Two music tracks: base pulse + variation line with pitch scaling
- `musicBedPattern()` — 8-step ambient loop
- 16 sound effect instance slots
- Crossfading between act palettes (2.5s transition)
- Sound effects: jump, land, death, level complete, character switch, exit reached, menu hover/select/back, transition swoosh

The music system plays a fixed two-layer ambient bed. There are no per-character oscillators and no distance-based harmonic layering.

**Proximity data:** Proximity effects in the renderer (lean, eye tracking, connection lines) calculate distance per-character in the game loop update pass. Each character has `proximityTarget`, `proximityLean`, `pupilOffset`, `contentment`, and `isolationTimer` fields. No shared 6x6 distance matrix.

**Color manipulation:** Chroma is imported in multiple modules for color operations.

---

## Tickets

### G-01 · Proximity glow blending `[high]`

**Depends on:** C-01 (character glow rendering — complete)

**What exists:** 3-pass glow per character with additive blending, fixed size, no proximity awareness.

**What to do:**
- Modify the glow rendering pass in `src/systems/renderer.nim` to be proximity-aware:
  - **Loneliness state (no character within 120px):** glow radius shrinks to 1.2x character size (from current 1.8x), alpha drops to 0.08. Thin, dim, lonely.
  - **Companionship state (any character within 120px):** glow radius scales up: `glowScale = 1.8 + 1.0 * (1.0 - minDistance / 120.0)` (1.8x at 120px to 2.8x at touching). Alpha increases: `0.15 + 0.10 * (1.0 - minDistance / 120.0)` (0.15 to 0.25).
  - **Full group (all active characters within 120px of at least one other):** additional warmth boost — glow alpha multiplied by 1.3, color shifted warmer via Chroma `mix()` with warm gold (#FFD700) at 15% blend.
- Additive blending handles overlap naturally — overlapping region becomes brighter.
- Calculate `minDistanceToAnyCharacter` per character (use existing proximity calculations in game.nim update pass, or extend them to cover 120px range — current proximity checks use 80px for lean/eye tracking).
- Smooth transitions: glow radius and alpha lerp toward target at 4.0/s to avoid flickering.

**Files:** `src/systems/renderer.nim`, `src/entities/character.nim` (add `glowRadius: float` and `glowAlpha: float` for smooth interpolation)

**Testing:** Two characters far apart — dim, thin glows. Move together — glows expand and brighten. All 6 together — rich, warm overlapping light.

---

### G-02 · Harmonic proximity audio `[high]`

**Depends on:** A-01 (CoreAudio — complete)

**What exists:** Two-track ambient music bed with per-act tonal palettes. No per-character audio voices.

**What to do:**
- Assign each character a note within the act's tonal palette:
  - **Pip:** highest note (C5 in Act 1 = 523.3Hz) — bright, curious
  - **Luca:** upper-mid note (E4 = 329.6Hz) — dreamy, floating
  - **Bruno:** lowest note (C3 = 130.8Hz) — grounding, steady
  - **Cara:** mid-high note (B4 = 493.9Hz) — nimble, quick
  - **Felix:** mid note (D4 = 293.7Hz) — patient, centered
  - **Ivy:** lower-mid note (A4 = 440.0Hz) — graceful, calming
- Store character note assignments as offsets from act palette root, auto-transposing on palette change
- Add 6 character oscillators to the audio mixer (extend beyond current 2 music tracks):
  - Each: sine wave at character's frequency
  - **Alone (>200px):** amplitude = 0.03, intermittent (on 2s, off 4s, with fade)
  - **Approaching (<200px):** `0.03 + 0.07 * (1.0 - distance / 200.0)` — max 0.10 at touching
  - **Harmonic layers:** 2 together = interval, 3 = triad, 6 = full chord
- Smooth amplitude: lerp at 2.0/s to avoid pops
- Character oscillators layer on top of ambient bed, not replacing it
- Slight vibrato per oscillator (+-2Hz at 5Hz rate) for organic feel

**Files:** `src/systems/audio.nim`, `src/constants.nim` (character note offsets per palette)

**Testing:** Single character — thin, sparse note. Two together — interval emerges. All 6 — full chord. Separate — chord thins. No audio pops.

---

### G-03 · Emotional arc audio progression `[medium]`

**Depends on:** G-02

**What to do:**
- Music evolves across acts to mirror the friendship arc:
  - **Act 1 (Awakening):** oscillators at 50% amplitude. Long silences (on 1.5s, off 6s). 1-3 characters. Loneliness.
  - **Act 2 (Belonging):** 70% amplitude. Notes find each other (on 2s, off 3s). 4 characters. Curiosity.
  - **Act 3 (Challenge):** 90% amplitude. Rhythmic confidence (on 3s, off 2s). All 6. Friendship.
  - **Act 4 (Separation):** 100% amplitude with suspended/unresolved intervals (tritone or minor 7th). Characters split — distance naturally thins harmony. Tension.
  - **Act 5 (Transcendence):** 100% amplitude, intervals resolve to consonance (root + fifth + octave). All 6 together = full warm chord. Coming home.
- Per-act amplitude multipliers and interval adjustments in `constants.nim` alongside `TonalPalette`
- Act 4's dissonance: shift one character's note by a semitone

**Files:** `src/systems/audio.nim`, `src/constants.nim`

**Testing:** Play through each act, listening for emotional progression. Act 1 sparse and lonely, Act 5 warm and resolved.

---

## Dependency Graph

```
C-01 (Character glow) ✓ ── G-01 (Proximity glow blending)

A-01 (CoreAudio) ✓ ── G-02 (Harmonic proximity audio) ── G-03 (Emotional arc)
```

G-01 depends on C-01 (complete). G-02 depends on A-01 (complete). G-03 builds on G-02.

## Cross-Area Dependencies

- **G-01** enhances the glow established by **C-01** (complete). C-01 creates individual glow; G-01 makes it proximity-aware.
- **G-02** and **G-03** extend the audio system. They coexist with **D-02** (per-act tonal palettes, complete) — character oscillators use the same palette data.
- **G-01** and **F-03** (proximity awareness, complete) both respond to character distance. They should use the same proximity calculation (computed once per frame in `game.nim`, extend the 80px range to 200px for audio).
- **G-03** (emotional arc) aligns narratively with **H-04** (Act 5 homecoming) — audio resolution should peak when the narrative does.

## Technical Notes

- Adding 6 character oscillators: each is a single sine wave — ~265k additional multiplications per second total at 44.1kHz. Trivial.
- Proximity calculations: extend the existing per-character proximity pass in `game.nim` to also track `minDistanceToAny` over a 200px range (currently 80px for lean/eyes). Store on character. Avoids duplicating distance math across renderer/audio systems.
- Additive glow blending (G-01): when 6 characters cluster, additive alpha can blow out to white. Cap with: `perCharAlpha = baseAlpha / sqrt(nearbyCount)`.
- Audio crossfading between acts (existing 2.5s) should also crossfade character oscillator frequencies on palette change.
- Vibrato in G-02 (+-2Hz): `freq = baseFreq + 2.0 * sin(time * 5.0 * TWO_PI)`. Applied per-sample in audio callback.
