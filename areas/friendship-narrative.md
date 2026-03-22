# Area H — Friendship Narrative & Difficulty

**Goal:** Narration about finding your people. Difficulty that makes Act 5 earn its emotional payoff.

**Priority:** High — the narrative system expansion (H-01) unlocks first-meeting moments and the Act 5 climax. Difficulty design (H-06) makes the emotional arc meaningful.

---

## Current State

**Narration:** `src/game.nim` (939 lines) has a narration system with fields: `narrationText: string`, `narrationRevealed: int`, `narrationTimer: float`, `narrationActive: bool`. On level load, narration text is set from the level definition. Typewriter reveals at ~40 chars/sec. Narration displays as a ribbon in the HUD via `src/systems/ui.nim`. This is per-level only — no inter-level story beats, no character-triggered text, no first-meeting events.

**Level definitions:** `src/systems/levels.nim` (437 lines) defines 15 levels across Acts 1-3. Each level has a `narration: string` field. Examples: "A small pink square woke up in the dark..." (level 1), "Pip noticed something yellow in the distance..." (level 5 — Luca's introduction).

**Level structure:** `src/entities/level.nim` defines the `Level` type with: id, name, narration, characters[], platforms[], hazards[], exits[], buttons[], doors[], movingPlatforms[], width, height. No fields for inter-level story, character thought triggers, or meeting flags.

**Game states:** menu, playing, paused, levelWin, credits, actTitle, settings. The `actTitle` state shows the act name with fade/hold/fade sequence. No dedicated "story beat" or "cutscene" state between levels.

**Save system:** `src/systems/save.nim` (50 lines) persists fullscreen, vsync, windowPreset, and levelStars `Table[int, array[3, bool]]`. Star tracking exists.

**Campaign:** 15 levels exist. Acts 1-2 (levels 1-12) are fleshed out. Act 3 has levels 13-15. Acts 4-5 (levels 16-30) do not exist yet.

**Characters introduced:**
- Level 1-4: Pip solo
- Level 5: Pip + Luca (Luca's first appearance)
- Level 6: Pip + Luca + Bruno (Bruno's first appearance)
- Level 8: Cara's first appearance (with Pip + Luca + Bruno)
- Level 13: All 6 (Felix + Ivy introduced together)

**Star challenges:** `SaveData` has `levelStars: Table[int, array[3, bool]]`. Secret orb rendering exists in renderer.nim (3-layer glow, pulsing alpha). Star tracking fields exist in game.nim (`earnedStars: array[3, bool]`).

---

## Tickets

### H-01 · Narration system expansion `[high]`

**What to do:**
- Expand the narration model beyond single per-level strings:
  - Add `interLevelNarration: string` to `Level` — text shown between levels (after win transition, before next level loads). Dark screen with centered text, fade in/out. Player presses any key to continue.
  - Add `NarrationTrigger` type: `{ condition: NarrationCondition, text: string, shown: bool }` where `NarrationCondition` is an enum: `onLevelStart`, `onProximity` (two characters near each other), `onIdle` (character idle >5s)
  - Add `narrationTriggers: seq[NarrationTrigger]` to `Level`
  - Add `charactersMet: set[int]` to game state — tracks which characters have been introduced (derived from current level number since introduction order is fixed)
- Add a `storyBeat` game state for inter-level narration:
  - Enter after `levelWin` transition completes, if next level has `interLevelNarration`
  - Typewriter reveal on dark background
  - Player presses space/enter/A to advance
  - Fade out, then load next level
- Narration themes by act:
  - **Act 1:** Isolation to curiosity. "She was alone, and the silence was heavy." to "Someone else was here."
  - **Act 2:** Curiosity to friendship. "They were different shapes, different sizes. But they moved in the same direction."
  - **Act 3:** Friendship to trust. "The path was harder now. But harder things are possible together."
  - **Act 4:** Trust to separation anxiety. "The walls between them felt wrong. They belonged in the same space."
  - **Act 5:** Separation to unity. "Every step toward each other was a step home."

**Files:** `src/entities/level.nim` (new fields), `src/game.nim` (new state + trigger evaluation), `src/systems/ui.nim` (story beat rendering)

**Testing:** Add inter-level narration to level 5 (Luca's introduction). Complete level 4, verify story beat screen appears with typewriter text. Press space, verify next level loads.

---

### H-02 · First-meeting moments `[high]`

**Depends on:** H-01 (narration expansion), B-06 (level transition system — complete)

**What to do:**
- When a new character appears for the first time, create a memorable introduction:
  - **Detection:** on level load, check if any character in the level's character list has not been met yet
  - **Sequence (triggered ~2s after level starts):**
    1. Brief gameplay pause (freeze physics for 1.5s)
    2. Camera pans/snaps to new character's position
    3. Glow-in: new character's glow intensifies from 0 to full (0.5s tween)
    4. Introduction narration (typewriter reveal)
    5. Resume gameplay after narration completes + 0.5s hold
  - Mark character as met in `charactersMet`
- **Introduction narration per character:**
  - **Luca (level 5):** "Something yellow drifted down from above. It fell slowly, as if gravity were just a suggestion. Luca had always been a dreamer."
  - **Bruno (level 6):** "The ground shook — gently. A large brown shape stood at the bottom, solid as stone. Bruno didn't need to move fast. He just needed to be there."
  - **Cara (level 8):** "A flash of pink darted up the wall. No ledge was too high, no surface too smooth. Cara climbed where others couldn't even look."
  - **Felix (level 13):** "Tan and patient, Felix stood at the edge without falling. Others rushed and stumbled. Felix simply... waited. The ground always held a moment longer for him."
  - **Ivy (level 13 or 14):** "Teal and gentle, Ivy floated down like a leaf. Where others crashed, she landed softly. There was no hurry in her descent."
- If two characters are introduced in the same level, sequence them with 1s gap.

**Files:** `src/game.nim`, `src/systems/ui.nim`, `src/systems/levels.nim`, `src/systems/camera.nim`

**Testing:** Start level 5. Verify: gameplay pauses, camera moves to Luca, glow intensifies, narration appears, gameplay resumes. Restart level 5 — intro should NOT replay.

---

### H-03 · Character thought bubbles `[medium]`

**Depends on:** H-01

**What to do:**
- When two characters are idle and within 80px for >3s, show a small thought text above one
- **Display:** small text above character's head (10px offset upward). Fade in 0.3s, hold 3s, fade out 0.5s. Semi-transparent dark background for readability.
- **Pair-specific thoughts (selected randomly):**
  - Pip near Bruno: "He's so big... I feel safe." / "I could see everything from up there."
  - Bruno near Pip: "Must be gentle. She's so small." / "She makes the quiet feel less heavy."
  - Pip near Luca: "How does he float like that?" / "I want to drift too."
  - Luca near Pip: "She bounces so high. I just... float." / "Her energy is contagious."
  - Bruno near Cara: "She climbs so fast. I can barely look up." / "I'll hold the ground. She can have the sky."
  - Cara near Bruno: "He's like a mountain. Mountains don't need to climb." / "I feel steady near him."
  - Felix near Ivy: "She falls so gracefully. I just stand and wait." / "Patience looks different on her."
  - Ivy near Felix: "He never rushes. I never rush. We understand each other." / "The edge doesn't scare him."
  - (Add 2-3 thoughts per remaining pair — 15 unique pairs total)
- **Cooldown:** 15s per pair after a thought shows
- **Priority:** one thought at a time globally. Queue additional thoughts.
- Store thought definitions as compile-time table indexed by character pair

**Files:** `src/systems/ui.nim`, `src/game.nim`

**Testing:** Place Pip and Bruno idle within 80px for >3s. Verify thought appears and fades. Verify cooldown.

---

### H-04 · Act 5 homecoming narrative `[high]`

**Depends on:** H-01

**What to do:**
- Act 5 narration theme: "coming home"
- **Level 25-29 narration:**
  - L25: "They had been apart. The silence was unbearable."
  - L26: "Every wall they passed reminded them of someone who could climb it."
  - L27: "The heavy switches. The high ledges. The long falls. Each one a memory of a friend."
  - L28: "They were closer now. They could almost feel each other."
  - L29: "One more. Just one more."
- **Level 30 — finale:**
  - Single shared exit for all 6 characters (larger zone, all must fit)
  - When all 6 reach exit simultaneously: hold gameplay 2s, celebration bounce (F-04) at 2x intensity, full harmonic chord (G-02) at maximum warmth
  - Final narration (slow typewriter, 20 chars/sec): "They were different shapes. Different sizes. Different colors. But they had found each other in the dark, and the dark wasn't dark anymore. Together, they were home."
  - Transition: slow fade to warm white (2s, not usual 0.4s), then credits
- **Credits screen:** all 6 characters side by side, glows overlapping (G-01 at max radius), full chord sustaining. "Thank you for playing." Return to menu on any key.

**Files:** `src/systems/levels.nim`, `src/game.nim`, `src/systems/ui.nim`

**Testing:** Play level 30. All 6 must reach shared exit. Final narration, extended fade, credits with characters together.

---

### H-05 · Star challenges per level `[medium]` — PARTIALLY COMPLETE

**What exists:** `SaveData` has `levelStars: Table[int, array[3, bool]]` for persistence. Game state has `earnedStars: array[3, bool]` for runtime tracking. Secret orb rendering exists in renderer.nim (3-layer glow, pulsing alpha). Star persistence via jsony.

**What may remain:**
- `StarChallenge` type on `Level` (timeTarget, secretPosition, secretCollected)
- Per-level star targets in level definitions (time targets tuned per level)
- Runtime tracking: elapsed time, death count, secret collection detection
- HUD indicator: on level complete, show earned/missed stars before transition
- Stars display on level select screen (B-08)
- Secret collectible collision detection and particle burst on collection

**Files:** `src/entities/level.nim`, `src/systems/levels.nim`, `src/systems/save.nim`, `src/game.nim`, `src/systems/renderer.nim`, `src/systems/ui.nim`

**Testing:** Complete level 1 under time target — time star earned. No deaths — no-death star. Collect secret — secret star. Restart and fail — partial award. Quit/reload — stars persisted.

---

### H-06 · Acts 3-5 difficulty design `[high]`

**Depends on:** E-02 (stacking/riding — likely complete), D-04 (moving platforms — partially complete)

**What to do:**
- Design and implement levels 16-30 (Acts 3-5, levels 13-15 already exist):
- **Act 3 (Challenge, levels 13-18):** teach stacking and moving platforms
  - L16: Stacking required — Bruno as stepping stone
  - L17: Moving platform timing + precise jumps
  - L18: Combined stacking + moving platforms. Act 3 capstone.
- **Act 4 (Separation, levels 19-24):** split paths requiring trust
  - L19: Two groups of 3, each needing the other for buttons/doors
  - L20: Tight corridors for specific abilities only
  - L21-L23: Increasing complexity, tighter timing
  - L24: All 6 converge — emotional reunification. Act 4 capstone.
- **Act 5 (Transcendence, levels 25-30):** all 6, genuinely hard but fair
  - L25-L29: Complex multi-character sequences. Every ability matters.
  - L30: Finale (see H-04). One shared exit.
- **Difficulty guidelines:**
  - Acts 1-2: learn mechanics. Deaths infrequent, solutions visible.
  - Act 3: tested. Deaths happen, solutions discoverable with thought.
  - Act 4: challenged. Multiple attempts expected. Plan character order.
  - Act 5: demonstrate mastery. Complex sequences rewarding every ability. Hard but fair.
- Each level must be completable. Test by walking through every character's path.

**Files:** `src/systems/levels.nim`

**Testing:** Play every new level. Each completable, difficulty ramps, abilities used meaningfully.

---

## Dependency Graph

```
H-01 (Narration expansion) ──┬── H-02 (First-meeting moments)
                              ├── H-03 (Thought bubbles)
                              └── H-04 (Act 5 homecoming)

H-02 ── B-06 (Level transitions) ✓

H-05 (Star challenges) ~ — partially complete

H-06 (Difficulty design) ── E-02 (Stacking) ✓?, D-04 (Moving platforms) ~
```

H-01 is the critical path — unlocks three downstream tickets. H-05 is partially complete. H-06 depends on E-02 and D-04.

## Cross-Area Dependencies

- **H-02** uses **B-06** (level transition, complete) for spotlight/glow-in effect. Benefits from **C-01** (glow, complete).
- **H-04** references **F-04** (happy bounce) for celebration and **G-02** (harmonic audio) for final chord. Complementary, not blocking.
- **H-05** feeds into **B-08** (level select) which displays star ratings.
- **H-06** depends on **E-02** (stacking) and **D-04** (moving platforms) being implemented.
- **H-03** complements **F-03** (proximity awareness) and **G-01** (proximity glow) — all respond to character proximity.

## Technical Notes

- The `storyBeat` game state (H-01) should share rendering code with `actTitle` — both display centered text on dark background with fades.
- First-meeting intros (H-02): freezing physics must also freeze moving platforms, particles, music tempo. Use a `gameFrozen: bool` flag checked by all update systems.
- Thought bubble text (H-03): use same font/rendering as narration ribbons. Small font — intimate, not announcements.
- Save system (H-05): jsony handles missing fields gracefully (defaults to zero values). Old saves won't break.
- Level definitions (H-06): levels.nim is 437 lines with 15 levels. Adding 15 more roughly doubles it. Consider splitting into per-act files if definitions are large.
- Narration strings are the soul of the game. Every line should be reviewed for emotional resonance. Show character through observation, not explanation.
