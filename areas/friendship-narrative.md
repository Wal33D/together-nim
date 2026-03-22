# Area H — Friendship Narrative & Difficulty

**Goal:** Narration about finding your people. Difficulty that makes Act 5 earn its emotional payoff.

**Priority:** High — the narrative system expansion (H-01) unlocks first-meeting moments and the Act 5 climax. Difficulty design (H-06) makes the emotional arc meaningful.

---

## Current State

**Narration:** `src/game.nim` (657 lines) has a narration system with fields: `narrationText: string`, `narrationRevealed: int`, `narrationTimer: float`, `narrationActive: bool`. On level load, narration text is set from the level definition. The typewriter reveals at ~40 chars/sec. Narration displays as a ribbon in the HUD via `src/systems/ui.nim`. This is per-level only — no inter-level story beats, no character-triggered text, no first-meeting events.

**Level definitions:** `src/systems/levels.nim` (437 lines) defines 15 levels across Acts 1-3. Each level has a `narration: string` field set during construction. Narration examples: "A small pink square woke up in the dark..." (level 1), "Pip noticed something yellow in the distance..." (level 5 — Luca's introduction). The narration is a single string per level.

**Level structure:** `src/entities/level.nim` (73 lines) defines the `Level` type with: id, name, narration, characters[], platforms[], hazards[], exits[], buttons[], doors[], movingPlatforms[], width, height. No fields for inter-level story, character thought triggers, or meeting flags.

**Game states:** `src/game.nim` has states: menu, playing, paused, levelWin, credits, actTitle. The `actTitle` state shows the act name with a fade/hold/fade sequence. There is no dedicated "story beat" or "cutscene" state between levels.

**Save system:** `src/systems/save.nim` (32 lines) persists only `fullscreen: bool`. No level progress tracking, no completion markers, no star ratings.

**Campaign:** 15 levels exist. Acts 1-2 (levels 1-12) are fleshed out. Act 3 has levels 13-15. Acts 4-5 (levels 16-30) do not exist yet.

**Characters introduced:**
- Level 1-4: Pip solo
- Level 5: Pip + Luca (Luca's first appearance)
- Level 6: Pip + Luca + Bruno (Bruno's first appearance)
- Level 8: Cara's first appearance (with Pip + Luca + Bruno)
- Level 13: All 6 (Felix + Ivy introduced together)

---

## Tickets

### H-01 · Narration system expansion `[high]`

**What to do:**
- Expand the narration model beyond single per-level strings:
  - Add `interLevelNarration: string` to `Level` — text shown between levels (after win transition, before next level loads). Displayed on a simple dark screen with centered text, fades in/out. Player presses any key to continue.
  - Add `NarrationTrigger` type: `{ condition: NarrationCondition, text: string, shown: bool }` where `NarrationCondition` is an enum: `onLevelStart`, `onProximity` (two characters near each other), `onIdle` (character idle for >5s)
  - Add `narrationTriggers: seq[NarrationTrigger]` to `Level` — contextual narration that fires during gameplay based on conditions
  - Add `charactersMet: set[int]` to game state — tracks which characters have been introduced. Persisted across levels (not in save file — derived from current level number since introduction order is fixed).
- Add a `storyBeat` game state for inter-level narration:
  - Enter after `levelWin` transition completes, if the next level has `interLevelNarration`
  - Display narration text with typewriter reveal on dark background
  - Player presses space/enter/A to advance to next level
  - Fade out, then load next level
- Narration themes by act:
  - **Act 1:** Isolation → curiosity. "She was alone, and the silence was heavy." → "Someone else was here. She wasn't the only one."
  - **Act 2:** Curiosity → friendship. "They were different shapes, different sizes. But they moved in the same direction."
  - **Act 3:** Friendship → trust. "The path was harder now. But harder things are possible together."
  - **Act 4:** Trust → separation anxiety. "The walls between them felt wrong. They belonged in the same space."
  - **Act 5:** Separation → unity. "Every step toward each other was a step home."

**Files:** `src/entities/level.nim` (new fields), `src/game.nim` (new state + trigger evaluation), `src/systems/ui.nim` (story beat rendering)

**Testing:** Add inter-level narration to level 5 (Luca's introduction). Complete level 4, verify story beat screen appears with typewriter text. Press space, verify next level loads.

---

### H-02 · First-meeting moments `[high]`

**Depends on:** H-01 (narration expansion), B-06 (level transition system — for spotlight effect during meetings)

**What to do:**
- When a new character appears for the first time, create a memorable introduction moment:
  - **Detection:** on level load, check if any character in the level's character list has not been met yet (not in `charactersMet` set)
  - **Sequence (triggered ~2s after level starts, giving player time to orient):**
    1. Brief gameplay pause (freeze character physics for 1.5s)
    2. Camera pans/snaps to the new character's position
    3. Glow-in: new character's glow intensifies from 0 to full (0.5s tween)
    4. Introduction narration appears (typewriter reveal): personality-capturing text
    5. Resume gameplay after narration completes + 0.5s hold
  - Mark character as met in `charactersMet`
- **Introduction narration per character:**
  - **Luca (level 5):** "Something yellow drifted down from above. It fell slowly, as if gravity were just a suggestion. Luca had always been a dreamer."
  - **Bruno (level 6):** "The ground shook — gently. A large brown shape stood at the bottom, solid as stone. Bruno didn't need to move fast. He just needed to be there."
  - **Cara (level 8):** "A flash of pink darted up the wall. No ledge was too high, no surface too smooth. Cara climbed where others couldn't even look."
  - **Felix (level 13):** "Tan and patient, Felix stood at the edge without falling. Others rushed and stumbled. Felix simply... waited. The ground always held a moment longer for him."
  - **Ivy (level 13 or 14):** "Teal and gentle, Ivy floated down like a leaf. Where others crashed, she landed softly. There was no hurry in her descent."
- If two characters are introduced in the same level (Felix + Ivy in level 13), sequence them: first character intro, 1s gap, second character intro.

**Files:** `src/game.nim` (introduction sequence logic), `src/systems/ui.nim` (intro narration display), `src/systems/levels.nim` (introduction narration text per character), `src/systems/camera.nim` (snap to new character during intro)

**Testing:** Start level 5 (Luca's first appearance). Verify: gameplay pauses, camera moves to Luca, glow intensifies, narration appears, gameplay resumes. Restart level 5 — introduction should NOT replay (character already met).

---

### H-03 · Character thought bubbles `[medium]`

**Depends on:** H-01 (narration system expansion for trigger conditions)

**What to do:**
- When two characters are idle and within 80px for >3s, show a small thought text above one of them
- **Display:** small text rendered above the thinking character's head, offset 10px upward. Fades in over 0.3s, holds for 3s, fades out over 0.5s. Semi-transparent dark background behind text for readability.
- **Pair-specific thoughts (10-15 per pair, selected randomly):**
  - Pip near Bruno: "He's so big... I feel safe." / "I could see everything from up there."
  - Bruno near Pip: "Must be gentle. She's so small." / "She makes the quiet feel less heavy."
  - Pip near Luca: "How does he float like that?" / "I want to drift too."
  - Luca near Pip: "She bounces so high. I just... float." / "Her energy is contagious."
  - Bruno near Cara: "She climbs so fast. I can barely look up." / "I'll hold the ground. She can have the sky."
  - Cara near Bruno: "He's like a mountain. Mountains don't need to climb." / "I feel steady near him."
  - Felix near Ivy: "She falls so gracefully. I just stand and wait." / "Patience looks different on her."
  - Ivy near Felix: "He never rushes. I never rush. We understand each other." / "The edge doesn't scare him."
  - (Add 2-3 thoughts per remaining pair — 15 unique pairs total from 6 characters)
- **Cooldown:** after a thought shows, no new thought for 15s (per pair)
- **Priority:** only show one thought at a time globally. Queue additional thoughts if multiple pairs trigger simultaneously.
- Store thought definitions as a compile-time table indexed by character pair

**Files:** `src/systems/ui.nim` (thought bubble rendering), `src/game.nim` (proximity + idle detection, thought trigger logic)

**Testing:** Place Pip and Bruno idle within 80px for >3s. Verify thought appears, displays correctly, and fades out. Verify cooldown prevents rapid re-triggering.

---

### H-04 · Act 5 homecoming narrative `[high]`

**Depends on:** H-01 (narration expansion)

**What to do:**
- Act 5 narration theme: "coming home"
- **Level 25-29 narration:** each level's narration builds toward reunion. Characters face their hardest challenges but with the confidence of knowing they're not alone.
  - L25: "They had been apart. The silence was unbearable."
  - L26: "Every wall they passed reminded them of someone who could climb it."
  - L27: "The heavy switches. The high ledges. The long falls. Each one a memory of a friend."
  - L28: "They were closer now. They could almost feel each other."
  - L29: "One more. Just one more."
- **Level 30 — finale:**
  - Single shared exit for all 6 characters — they must arrive together at the same zone
  - Exit zone is larger than normal (all 6 must fit)
  - When all 6 reach the exit simultaneously: hold gameplay for 2s while characters celebrate (F-04 happy bounce × 2 intensity), full harmonic chord (G-02) at maximum warmth
  - Final narration (slow typewriter, 20 chars/sec): "They were different shapes. Different sizes. Different colors. But they had found each other in the dark, and the dark wasn't dark anymore. Together, they were home."
  - Transition: slow fade to warm white (2s, not the usual 0.4s), then credits
- **Credits screen enhancement:** after the white fade, show all 6 characters side by side on a warm background, glows overlapping (G-01 at maximum radius), full chord sustaining. Simple "Thank you for playing" text. Return to menu on any key.

**Files:** `src/systems/levels.nim` (level 25-30 definitions with narration), `src/game.nim` (finale sequence + credits), `src/systems/ui.nim` (enhanced credits rendering)

**Testing:** Play through level 30. Verify all 6 must reach the shared exit. Verify final narration, extended fade, credits screen with characters together.

---

### H-05 · Star challenges per level `[medium]`

No dependencies.

**What to do:**
- Each level has 3 optional star challenges:
  - **Time star:** complete level under X seconds (target tuned per level — set generous defaults: level 1 = 30s, scaling up)
  - **No-death star:** complete level without any character dying
  - **Secret star:** hidden collectible or hard-to-reach area per level (a small glowing orb placed in a tricky spot)
- Add star challenge data to `Level` type:
  ```nim
  StarChallenge* = object
    timeTarget*: float       # seconds to beat for time star
    secretPosition*: Vec2    # position of secret collectible (0,0 if none)
    secretCollected*: bool   # runtime state
  ```
- Add `starChallenges: StarChallenge` to `Level`
- Track per-level completion in save data:
  - Extend `SaveData` in `src/systems/save.nim` with `levelStars: Table[int, array[3, bool]]`
  - Stars persist across sessions
- **Secret collectible rendering:** small glowing circle (8px radius) in a contrasting color, gentle pulse animation. On touch: particle burst + collect sound + star awarded.
- **HUD indicator:** on level complete, show earned stars (filled) and missed stars (outline). Brief display before transition.
- Stars display on level select screen (B-08) once that exists

**Files:** `src/entities/level.nim` (star challenge fields), `src/systems/levels.nim` (star targets per level), `src/systems/save.nim` (star persistence), `src/game.nim` (tracking: time elapsed, death count, secret collection), `src/systems/renderer.nim` (secret collectible rendering), `src/systems/ui.nim` (star display on level complete)

**Testing:** Complete level 1 under the time target — verify time star earned. Complete without dying — verify no-death star. Collect secret — verify secret star. Restart and fail one — verify partial star award. Quit and reload — verify stars persisted.

---

### H-06 · Acts 3-5 difficulty design `[high]`

**Depends on:** E-02 (stacking/riding — stacking is a core Act 3+ mechanic), D-04 (moving platforms — introduced in Act 3)

**What to do:**
- Design and implement levels 16-30 (Acts 3-5, levels 13-15 already exist):
- **Act 3 (Challenge, levels 13-18):** teach stacking and moving platforms under pressure
  - L16: Stacking required — Bruno as stepping stone to high platform. Teaches the mechanic.
  - L17: Moving platform timing + precise jumps. Multiple routes for different character abilities.
  - L18: Combined stacking + moving platforms. 3-character stack on a moving platform to reach a high exit. Act 3 capstone.
- **Act 4 (Separation, levels 19-24):** split paths requiring trust. Characters separated.
  - L19: Two groups of 3 characters on opposite sides of the level, each needing the other to activate buttons/doors remotely. Teaches "trust the team."
  - L20: Characters must go through individually — tight corridors that only specific abilities can navigate (Cara's wall jump, Luca's float, Bruno's weight).
  - L21-L23: Increasing complexity — buttons that require precise timing across separated characters. Tighter margins. Spikes in narrow passages.
  - L24: All 6 converge at the end after separate paths — emotional reunification. Act 4 capstone.
- **Act 5 (Transcendence, levels 25-30):** all 6 characters, genuinely hard but fair. Every ability matters.
  - L25-L29: Complex multi-character sequences. Every level uses stacking, moving platforms, weight buttons, wall jumps, and precise timing. No single solution path — players must experiment.
  - L30: Finale level (see H-04). One shared exit. The cooperation is the puzzle.
- **Difficulty guidelines:**
  - Acts 1-2: player learns mechanics. Deaths are infrequent, solutions are visible.
  - Act 3: player is tested. Deaths happen but solutions are discoverable with thought.
  - Act 4: player is challenged. Multiple attempts expected. Solutions require planning character order.
  - Act 5: player demonstrates mastery. Complex sequences that reward understanding every character's ability. Hard but fair — every death teaches something.
- Each level must be completable. Test by mentally walking through every character's path to their exit.

**Files:** `src/systems/levels.nim`

**Testing:** Play every new level. Verify: each is completable, difficulty ramps gradually, abilities are used meaningfully, narration is appropriate. No level should be impossible or trivially easy.

---

## Dependency Graph

```
H-01 (Narration expansion) ──┬── H-02 (First-meeting moments)
                              ├── H-03 (Thought bubbles)
                              └── H-04 (Act 5 homecoming)

H-02 ── B-06 (Level transitions)

H-05 (Star challenges) — no deps

H-06 (Difficulty design) ── E-02 (Stacking), D-04 (Moving platforms)
```

H-01 is the critical path — it unlocks three downstream tickets. H-05 and H-06 are independent of the narration chain.

## Cross-Area Dependencies

- **H-02** (first-meeting moments) uses **B-06** (level transition system) for the spotlight/glow-in effect. It also benefits from **C-01** (character glow) for the visual reveal.
- **H-04** (Act 5 homecoming) references **F-04** (happy bounce) for the celebration and **G-02** (harmonic audio) for the final chord. These are complementary, not blocking — the homecoming works without them but is richer with them.
- **H-05** (star challenges) feeds into **B-08** (level select screen) which displays star ratings.
- **H-06** (difficulty design) depends on **E-02** (stacking) and **D-04** (moving platforms) being implemented — the levels are designed around these mechanics. It also assumes character-character collision (E-01) is working.
- **H-03** (thought bubbles) complements **F-03** (proximity awareness) and **G-01** (proximity glow) — all three respond to characters being near each other, creating a rich multi-sensory response to togetherness.

## Technical Notes

- The `storyBeat` game state (H-01) should share rendering code with the `actTitle` state — both display centered text on a dark background with fade transitions.
- First-meeting introductions (H-02): freezing physics during the intro must also freeze moving platforms, particle timers, and music tempo. Use a `gameFrozen: bool` flag checked by all update systems.
- Thought bubble text (H-03): use the same font/rendering as narration ribbons in `ui.nim`. Keep font size small — thoughts are intimate, not announcements.
- Save system expansion (H-05): the current save system uses jsony for JSON serialization (per AGENTS.md preference). Extend `SaveData` with new fields; jsony handles missing fields gracefully on load (defaults to zero values), so old save files won't break.
- Level definitions (H-06): levels.nim is already 437 lines with 15 levels. Adding 15 more levels will roughly double it. Consider splitting into `levels_act3.nim`, `levels_act4.nim`, `levels_act5.nim` and importing them, to keep files manageable. Or keep one file if the level definitions are compact (just platform/hazard/exit coordinates).
- The narration strings are the soul of the game. Every narration line should be reviewed for emotional resonance. Avoid exposition — show character through observation, not explanation.
