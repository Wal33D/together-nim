# Area H — Friendship Narrative & Difficulty

**Goal:** Narration about finding your people. Difficulty that makes Act 5 earn its emotional payoff.

**Priority:** High — the narrative system expansion (H-01) unlocks first-meeting moments and the Act 5 climax. Campaign content is substantially built.

---

## Current State

**Narration:** `src/game.nim` (1,012 lines) has a narration system with fields: `narrationText: string`, `narrationRevealed: int`, `narrationTimer: float`, `narrationActive: bool`. On level load, narration text is set from the level definition. Typewriter reveals at ~40 chars/sec. Narration displays as a ribbon in the HUD via `src/systems/ui.nim`. This is per-level only — no inter-level story beats, no character-triggered text, no first-meeting events.

**Level definitions:** `src/systems/levels.nim` (1,310 lines) defines 35 levels:
- **Levels 1-30:** Full 30-level main campaign across all 5 acts, all with complete platform/hazard/exit/button/door definitions
- **Levels 31-35:** Bonus stacking puzzle levels (E-03)

Each level has a `narration: string` field with narrative text. Examples:
- L1: "A small pink square woke up in the dark..."
- L5: "Pip noticed something yellow in the distance..." (Luca intro)
- L6: narration for Bruno's appearance
- L13: Felix and Ivy introduction
- L30 "Together": "One exit. One family. Together. Because that's what family does."

**Level structure:** `src/entities/level.nim` (77 lines) defines the `Level` type with: id, name, narration, characters[], platforms[], hazards[], exits[], buttons[], doors[], movingPlatforms[], starChallenge, levelWidth, levelHeight. No fields for inter-level story, character thought triggers, or meeting flags.

**Game states:** menu, playing, paused, levelWin, credits, actTitle, settings. The `actTitle` state shows the act name with fade/hold/fade sequence. No dedicated "storyBeat" state.

**Save system:** `src/systems/save.nim` (72 lines) persists fullscreen, vsync, windowPreset, and levelStars `Table[int, array[3, bool]]`.

**Star challenges:** `StarChallenge` type in `src/entities/level.nim` with `timeTarget: float`, `secretX: float`, `secretY: float`. All 35 levels define star challenges with time targets and secret positions. Game awards 3 stars: time, no-deaths, secret. Stars persist via save system. Secret orb rendering exists in renderer.nim (3-layer glow, pulsing alpha).

**Campaign status by act:**
| Act | Levels | Characters | Status |
|-----|--------|-----------|--------|
| 1 (Awakening) | 1-6 | Pip → Pip+Luca → Pip+Luca+Bruno | Complete level definitions |
| 2 (Belonging) | 7-12 | +Cara, multi-character cooperation | Complete level definitions |
| 3 (Challenge) | 13-18 | +Felix+Ivy, all 6 characters | Complete level definitions |
| 4 (Separation) | 19-24 | All 6, split paths, high difficulty | Complete level definitions |
| 5 (Transcendence) | 25-30 | All 6, finale. L30 shared exit. | Complete level definitions |
| Bonus | 31-35 | Stacking puzzles (Bruno+Pip focus) | Complete level definitions |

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
- **Level 25-29 narration:** Existing level narration text may already partially cover this. Review and enhance:
  - L25: "They had been apart. The silence was unbearable."
  - L26: "Every wall they passed reminded them of someone who could climb it."
  - L27: "The heavy switches. The high ledges. The long falls. Each one a memory of a friend."
  - L28: "They were closer now. They could almost feel each other."
  - L29: "One more. Just one more."
- **Level 30 — finale:**
  - L30 already has a single shared exit for all 6 characters (verified in code — all 6 exits at position 900,410)
  - Existing narration: "One exit. One family. Together. Because that's what family does."
  - When all 6 reach exit simultaneously: hold gameplay 2s, celebration bounce (F-04) at 2x intensity, full harmonic chord (G-02) at maximum warmth
  - Final narration (slow typewriter, 20 chars/sec): "They were different shapes. Different sizes. Different colors. But they had found each other in the dark, and the dark wasn't dark anymore. Together, they were home."
  - Transition: slow fade to warm white (2s, not usual 0.4s), then credits or win screen (B-10a)
- **Credits screen:** all 6 characters side by side, glows overlapping (G-01 at max radius), full chord sustaining. "Thank you for playing." Return to menu on any key.

**Files:** `src/systems/levels.nim`, `src/game.nim`, `src/systems/ui.nim`

**Testing:** Play level 30. All 6 must reach shared exit. Final narration, extended fade, credits/win screen with characters together.

---

### H-05 · Star challenges per level `[medium]` — COMPLETE

`StarChallenge` type in `src/entities/level.nim` with `timeTarget: float`, `secretX: float`, `secretY: float`. All 35 levels define star challenges with per-level time targets and secret positions. Runtime tracking in game state: `earnedStars: array[3, bool]`, `deathOccurred`, `secretCollected`, elapsed time. Stars rendered in level win screen (gold earned, gray outline missed). Stars persist via `levelStars: Table[int, array[3, bool]]` in `SaveData`. Secret orb rendering in renderer.nim (3-layer glow, pulsing alpha).

**Files:** `src/entities/level.nim`, `src/systems/levels.nim`, `src/systems/save.nim`, `src/game.nim`, `src/systems/renderer.nim`

---

### H-06 · Acts 3-5 difficulty design `[high]` — SUBSTANTIALLY COMPLETE

**Depended on:** E-02 (stacking/riding — complete), D-04 (moving platforms — mostly complete)

**What exists:** All 30 campaign levels now have complete definitions in `src/systems/levels.nim` (1,310 lines):
- **Act 3 (levels 13-18):** All 6 characters introduced. Levels have increasingly complex platform layouts with buttons, doors, and multiple character exits at varying heights.
- **Act 4 (levels 19-24):** All 6 characters. More complex layouts with hazards, multi-room structures, and split-path puzzles.
- **Act 5 (levels 25-30):** All 6 characters. Level 30 "Together" is the finale with a single shared exit position for all 6 characters.
- **Bonus (levels 31-35):** Dedicated stacking puzzles (E-03).

**What may remain:**
- **Difficulty tuning:** Verify actual difficulty ramp matches spec: Act 3 tested, Act 4 challenging (multiple attempts), Act 5 demonstrates mastery. Play-test all levels.
- **Stacking requirements:** Verify Acts 3-4 include levels where stacking is mandatory (not just bonus levels 31-35). The spec calls for stacking as a core Acts 3-4 mechanic.
- **Moving platform integration:** Verify moving platforms appear in appropriate Act 3-5 levels (confirmed in at least L34).
- **Ability-specific puzzles:** Ensure every character's ability is meaningfully required in Act 5.
- **Narration quality:** Review narration text for all 30 levels — ensure emotional arc from isolation through reunion.

**Files:** `src/systems/levels.nim`

**Testing:** Play every level. Each completable, difficulty ramps, abilities used meaningfully. Act 5 should feel earned.

---

## Dependency Graph

```
H-01 (Narration expansion) ──┬── H-02 (First-meeting moments)
                              ├── H-03 (Thought bubbles)
                              └── H-04 (Act 5 homecoming)

H-02 ── B-06 (Level transitions) ✓

H-05 (Star challenges) ✓

H-06 (Difficulty design) ~ ── E-02 (Stacking) ✓, D-04 (Moving platforms) ~
```

H-01 is the critical path — unlocks three downstream tickets. H-05 is complete. H-06 is substantially complete (level definitions exist, tuning/verification remains).

## Cross-Area Dependencies

- **H-02** uses **B-06** (level transition, complete) for spotlight/glow-in effect. Benefits from **C-01** (glow, complete).
- **H-04** references **F-04** (happy bounce) for celebration and **G-02** (harmonic audio) for final chord. Complementary, not blocking. L30 finale design is already in place (shared exit).
- **H-05** (complete) feeds into **B-08** (level select) which displays star ratings.
- **H-06** depends on **E-02** (stacking, complete) and **D-04** (moving platforms, mostly complete). Level definitions exist; tuning and verification remain.
- **H-03** complements **F-03** (proximity awareness, complete) and **G-01** (proximity glow) — all respond to character proximity.

## Technical Notes

- The `storyBeat` game state (H-01) should share rendering code with `actTitle` — both display centered text on dark background with fades.
- First-meeting intros (H-02): freezing physics must also freeze moving platforms, particles, music tempo. Use a `gameFrozen: bool` flag checked by all update systems.
- Thought bubble text (H-03): use same font/rendering as narration ribbons. Small font — intimate, not announcements.
- Save system (H-05, complete): jsony handles missing fields gracefully (defaults to zero values). Old saves won't break.
- Level definitions (H-06): levels.nim is now 1,310 lines with 35 levels. If it grows further, consider splitting into per-act files.
- Narration strings are the soul of the game. Every line should be reviewed for emotional resonance. Show character through observation, not explanation.
- L30 shared exit confirmed: all 6 character exits positioned at (900, 410) with 40x50 dimensions.
