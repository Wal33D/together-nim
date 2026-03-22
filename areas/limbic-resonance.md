# Area G — Limbic Resonance

**Goal:** Proximity = warmth, separation = loneliness. Players feel the friendship through sight and sound.

**Priority:** High — this is the emotional core of the game. The mechanical cooperation (puzzles) becomes emotionally resonant when the audiovisual environment responds to togetherness.

---

## Current State

**Character glow:** `src/systems/renderer.nim` (408 lines) already renders a 3-pass additive glow halo around each character. The glow uses the character's color at low alpha, with pulsing intensity (`sin(time)` modulation). The active character has a brighter glow. However, glows do not interact — when two characters are adjacent, their glows don't blend or intensify. Each glow is rendered independently.

**Render backend:** `src/systems/render_backend.nim` (147 lines) supports `BlendMode` enum (None, Blend, Add). Additive blending is available via `setDrawBlendMode(Add)` and is already used for glow rendering. This means glow overlap will naturally brighten when two characters' glow rects overlap — but only if the glow is drawn with enough radius to reach adjacent characters.

**Audio system:** `src/systems/audio.nim` (469 lines) uses CoreAudio (AudioQueue FFI) with procedural sine wave synthesis. It has:
- `TonalPalette` type with base frequencies per act (5 palettes: C major, F major, D minor, A minor, C open fifth)
- Two music tracks: base pulse + variation line with pitch scaling
- `musicBedPattern()` — 8-step ambient loop
- 16 sound effect instance slots
- Crossfading between act palettes (2.5s transition)
- Sound effects: jump, land, death, level complete, character switch, exit reached, menu hover/select/back, transition swoosh

The music system currently plays a fixed two-layer ambient bed. There are no per-character oscillators and no distance-based harmonic layering.

**Proximity data:** No proximity calculation exists between characters. `src/game.nim` updates characters individually. The proximity sparkle particles in `particles.nim` are exit-proximity based, not character-proximity based.

**Color manipulation:** Chroma is a project dependency (per AGENTS.md) and is already imported in multiple modules for color operations.

---

## Tickets

### G-01 · Proximity glow blending `[high]`

**Depends on:** C-01 (character glow rendering — ensures glows exist and are rendered with additive blending)

**What exists:** The renderer draws a 3-pass glow per character with additive blending. Each glow has a fixed size and doesn't consider other characters.

**What to do:**
- Modify the glow rendering pass in `src/systems/renderer.nim` to be proximity-aware:
  - **Loneliness state (no character within 120px):** glow radius shrinks to 1.2× character size (currently 1.8×), alpha drops to 0.08 (currently ~0.15). Thin, dim, lonely.
  - **Companionship state (any character within 120px):** glow radius scales up based on proximity:
    - `glowScale = 1.8 + 1.0 * (1.0 - minDistance / 120.0)` — ranges from 1.8× (at 120px) to 2.8× (touching)
    - Alpha increases: `0.15 + 0.10 * (1.0 - minDistance / 120.0)` — ranges from 0.15 to 0.25
  - **Full group (all active level characters within 120px of at least one other):** additional warmth boost — glow alpha multiplied by 1.3, color shifted warmer via Chroma `mix()` with a warm gold (#FFD700) at 15% blend
- The additive blending in `render_backend.nim` handles the overlap naturally — when two characters' expanded glows overlap, the overlapping region becomes brighter (additive white-toward)
- Calculate `minDistanceToAnyCharacter` for each character in the rendering pass (or precompute in game update and store on character)
- Smooth transitions: glow radius and alpha should lerp toward target values at 4.0/s to avoid flickering when characters move in and out of range

**Files:** `src/systems/renderer.nim`, `src/entities/character.nim` (add `glowRadius: float` and `glowAlpha: float` for smooth interpolation state)

**Testing:** Place two characters far apart — dim, thin glows. Move them together — glows expand and brighten as they approach. Place all 6 together — rich, warm overlapping light fills the space.

---

### G-02 · Harmonic proximity audio `[high]`

**Depends on:** A-01 (CoreAudio backend — already complete based on codebase state)

**What exists:** The audio system has a two-track ambient music bed with per-act tonal palettes. There are no per-character audio voices.

**What to do:**
- Assign each character a note within the act's tonal palette:
  - **Pip:** highest note (e.g., C5 in Act 1 = 523.3Hz) — bright, curious
  - **Luca:** upper-mid note (E4 = 329.6Hz) — dreamy, floating
  - **Bruno:** lowest note (C3 = 130.8Hz) — grounding, steady
  - **Cara:** mid-high note (B4 = 493.9Hz) — nimble, quick
  - **Felix:** mid note (D4 = 293.7Hz) — patient, centered
  - **Ivy:** lower-mid note (A4 = 440.0Hz) — graceful, calming
- Store character note assignments as offsets from the act palette's root, so they transpose automatically when the act palette changes
- Add 6 character oscillators to the audio mixer (extend beyond the current 2 music tracks):
  - Each oscillator: sine wave at the character's assigned frequency
  - **Alone (no character within 200px):** amplitude = 0.03, thin and sparse. Play intermittently (on for 2s, off for 4s, with fade)
  - **Approaching (character within 200px):** amplitude scales inversely with distance: `0.03 + 0.07 * (1.0 - distance / 200.0)` — max 0.10 at touching
  - **Harmonic layers:** 2 characters together play their interval (e.g., C+E = major third). 3+ characters form triads/chords. 6 together = full warm chord at full amplitude.
- Smooth amplitude changes: lerp amplitude at 2.0/s to avoid audio pops
- Character oscillators layer on top of the existing ambient music bed, not replacing it
- Each oscillator should have a slight vibrato (±2Hz at 5Hz rate) for organic feel

**Files:** `src/systems/audio.nim`, `src/constants.nim` (character note offsets per palette)

**Testing:** Single character alone — thin, sparse note. Bring two characters together — interval emerges. All 6 together — full chord. Move characters apart — chord thins. Verify no audio pops during transitions.

---

### G-03 · Emotional arc audio progression `[medium]`

**Depends on:** G-02 (needs per-character harmonic oscillators)

**What to do:**
- Evolve the audio character across acts to mirror the friendship narrative arc:
  - **Act 1 (Awakening):** character oscillators play at 50% of their proximity-scaled amplitude. Long silences between intermittent notes (on 1.5s, off 6s). Only 1-3 characters present. Loneliness: isolated tones searching in darkness.
  - **Act 2 (Belonging):** oscillators at 70% amplitude. Notes find each other more readily (on 2s, off 3s). 4 characters now. Curiosity: intervals forming, tentative harmony.
  - **Act 3 (Challenge):** oscillators at 90% amplitude. Rhythmic confidence — reduce silence gaps (on 3s, off 2s). All 6 characters. Friendship: triads and fuller voicing.
  - **Act 4 (Separation):** oscillators at 100% amplitude but use suspended/unresolved intervals (add a tritone or minor 7th to the palette). Characters are split across the level — distance naturally thins the harmony. Tension: notes pulling apart.
  - **Act 5 (Transcendence):** oscillators at 100% amplitude, intervals resolve to perfect consonance (root + fifth + octave). When all 6 are together in the final levels: full warm chord at maximum richness. Coming home: every note belongs.
- Implement as per-act amplitude multipliers and interval adjustments stored in `constants.nim` alongside the existing `TonalPalette` data
- Act 4's unresolved quality: shift one character's note by a semitone (e.g., Luca plays E4 instead of E♭4 in D minor context, creating dissonance)

**Files:** `src/systems/audio.nim`, `src/constants.nim`

**Testing:** Play through levels in each act, listening for the emotional progression. Act 1 should feel sparse and lonely. Act 5 should feel warm and resolved. The transition should be gradual, not jarring.

---

## Dependency Graph

```
C-01 (Character glow) ── G-01 (Proximity glow blending)

A-01 (CoreAudio) ── G-02 (Harmonic proximity audio) ── G-03 (Emotional arc)
```

G-01 depends only on C-01 (glow rendering exists). G-02 depends on A-01 (CoreAudio, which is already implemented). G-03 builds on G-02's oscillators.

## Cross-Area Dependencies

- **G-01** enhances the visual layer established by **C-01** (character glow rendering). C-01 creates the individual glow; G-01 makes glows proximity-aware.
- **G-02** and **G-03** extend the audio system from Area A and Area D. They coexist with **D-02** (per-act tonal palettes) — the character oscillators use the same palette data.
- **G-01** and **F-03** (proximity awareness reactions) both respond to character distance. They should use the same proximity calculation (compute once per frame in `game.nim`, share the data).
- **G-03** (emotional arc) aligns narratively with **H-04** (Act 5 homecoming narrative) — the audio resolution should peak at the same moment the narrative does.

## Technical Notes

- The audio system already runs at 44.1kHz with 512-sample buffers and 16 effect instances. Adding 6 character oscillators increases the per-sample computation. Each oscillator is a single sine wave — at 44.1kHz, this is ~265k additional multiplications per second total, which is trivial.
- Proximity calculations for G-01 and G-02: precompute a 6×6 distance matrix once per frame in `game.nim` (15 unique pairs). Store `minDistanceToAny: float` per character for glow/audio scaling. This avoids duplicating distance calculations across systems.
- Additive glow blending (G-01): when 6 characters cluster, additive alpha can accumulate above 1.0 and blow out to white. Cap the per-pixel contribution or reduce individual glow alpha when many characters are nearby: `perCharAlpha = baseAlpha / sqrt(nearbyCount)`.
- Audio crossfading between acts (existing 2.5s crossfade in audio.nim) should also crossfade the character oscillator frequencies when changing palettes. Use the same crossfade timer.
- The "vibrato" in G-02 (±2Hz modulation) is implemented as frequency modulation: `freq = baseFreq + 2.0 * sin(time * 5.0 * TWO_PI)`. This must be applied per-sample in the audio callback.
