# Area H — Friendship Narrative & Difficulty

**Goal:** Narration about finding your people. Difficulty that makes Act 5 earn its emotional payoff.

**Priority:** High — the narrative system expansion (H-01) unlocks first-meeting moments and the Act 5 climax. Campaign content is substantially built. v1.0 polish adds H-07 through H-10 for narrative bookends and bonus content.

---

## Current State

**Narration:** `src/game.nim` (1,012 lines) has a narration system with fields: `narrationText: string`, `narrationRevealed: int`, `narrationTimer: float`, `narrationActive: bool`. On level load, narration text is set from the level definition. Typewriter reveals at ~40 chars/sec. Narration displays as a ribbon in the HUD via `src/systems/ui.nim`. This is per-level only — no inter-level story beats, no character-triggered text, no first-meeting events.

**Level definitions:** `src/systems/levels.nim` (1,310 lines) defines 35 levels:
- **Levels 1-30:** Full 30-level main campaign across all 5 acts, all with complete platform/hazard/exit/button/door definitions
- **Levels 31-35:** Bonus stacking puzzle levels (E-03)

Each level has a `narration: string` field with narrative text. Examples:
- L1: "A small pink square woke up in the dark..."
- L5: narration for Luca's appearance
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
| 1 (Awakening) | 1-6 | Pip -> Pip+Luca -> Pip+Luca+Bruno | Complete level definitions |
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
  - Transition: slow fade to warm white (2s, not usual 0.4s), then epilogue (H-09) or win screen (B-10a)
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

### H-07 · Act 1 opening crawl `[high]`

**Depends on:** H-01 (narration expansion — for `storyBeat` game state)

**Context:** Before the player enters level 1, an opening text crawl sets the emotional tone for the entire game. This is the first thing the player experiences.

**What to do:**
- On selecting "New Game" from the main menu, before loading level 1:
  - Transition to a `storyBeat` game state (from H-01) or a dedicated `openingCrawl` state
  - Dark background, warm-toned (very slightly amber, not pure black)
  - Text appears centered, one paragraph at a time, typewriter reveal at 30 chars/sec (slower than in-game narration — contemplative):
    - Paragraph 1: "In the beginning, there was nothing. Just darkness, and silence, and the hum of empty space."
    - Paragraph 2: "Then something stirred. Small. Pink. Alone."
    - Paragraph 3: "She didn't know where she was. She didn't know where to go. But she knew — somehow — that she was supposed to move."
    - Paragraph 4: "This is the story of how she found her family."
  - Each paragraph fades in, holds 2s after reveal completes, then fades out (0.3s)
  - After the last paragraph, hold 1.5s on empty screen, then fade to level 1
  - Player can press space/enter to advance to next paragraph early, or hold to skip the entire crawl
- The crawl only plays once per "New Game" — not on Continue. Store a `seenOpening: bool` flag in save or derive from level progress (if progress > L1, skip).
- Ambient music should already be playing (Act 1 palette, low amplitude) during the crawl

**Files:** `src/game.nim` (crawl state, text sequence, input handling), `src/systems/ui.nim` (text rendering on dark background)

**Testing:** Start a New Game. Verify: opening text plays paragraph by paragraph, can be advanced with space, fades to level 1. Start Continue — crawl does not play.

---

### H-08 · Narration callback moments `[medium]`

**Depends on:** H-01 (narration expansion)

**Context:** Later levels should reference earlier narration lines, creating a sense of narrative continuity. When a player encounters a callback, they feel the story is interconnected.

**What to do:**
- Add callback narration triggers to specific levels that echo or reference earlier narration:
  - **L15 (Act 3, all 6 together for first time):** "Six shapes. Six colors. She remembered waking up alone." (Callbacks L1: "A small pink square woke up in the dark.")
  - **L20 (Act 4, separation begins):** "The silence came back. She'd almost forgotten how heavy it was." (Callbacks L1 opening and Act 1 loneliness theme.)
  - **L25 (Act 5 begins):** "Gravity was just a suggestion, someone once said. She missed that voice." (Callbacks Luca's introduction.)
  - **L28 (nearing finale):** "She remembered the mountain. How steady it was. How it never needed to climb." (Callbacks Bruno's introduction.)
  - **L29 (penultimate):** "Patience. The ground always held a moment longer. She understood that now." (Callbacks Felix's introduction.)
- These are implemented as `interLevelNarration` (from H-01) or as `onLevelStart` narration triggers
- Callback narration should be slightly different in tone from new narration — more reflective, more mature. The narrator has grown.
- Maximum 1 callback per act (5 total across the game). Don't overuse — each one should feel like a gift.

**Files:** `src/systems/levels.nim` (add callback narration text), `src/entities/level.nim` (uses H-01 narration fields)

**Testing:** Play level 15 — verify callback narration that references L1. Play level 25 — verify Luca callback. Each should feel like a narrative echo.

---

### H-09 · End-game epilogue sequence `[high]`

**Depends on:** H-04 (Act 5 homecoming narrative)

**Context:** After completing level 30 and before the win screen (B-10a), a text epilogue sequence gives the story its emotional coda. This is the mirror of the opening crawl (H-07).

**What to do:**
- After L30's final narration and slow fade to white (from H-04), enter an epilogue state:
  - Dark background (fading from white to warm dark over 1s)
  - Text appears centered, one paragraph at a time, typewriter reveal at 25 chars/sec (slowest in the game — savor it):
    - Paragraph 1: "They were different. They had always been different."
    - Paragraph 2: "One was small and curious. One drifted like a dream. One was steady as stone."
    - Paragraph 3: "One could climb anything. One never rushed. One fell like a leaf in autumn."
    - Paragraph 4: "Alone, none of them could have made it here."
    - Paragraph 5: "But they weren't alone. Not anymore."
    - Paragraph 6: "Together, they were home."
  - Each paragraph: fade in (0.3s), typewriter reveal, hold 2.5s, fade out (0.4s)
  - After the last paragraph fades, hold 2s, then transition to win screen (B-10a) or credits
  - Player can advance with space/enter, but cannot skip entirely (this is earned)
- The epilogue mirrors the opening crawl (H-07) in structure but inverts the emotional arc: loneliness -> togetherness
- During the epilogue, ambient music should be the full Act 5 resolved chord (G-03) at gentle amplitude

**Files:** `src/game.nim` (epilogue state, text sequence), `src/systems/ui.nim` (text rendering)

**Testing:** Complete level 30. After final narration and fade, verify epilogue plays paragraph by paragraph. Space advances. After last paragraph, transition to win screen.

---

### H-10 · Bonus celebration level `[low]`

No dependencies beyond existing level infrastructure.

**Context:** A victory lap level (level 36) where all 6 characters play together with every mechanic, celebrating the player's mastery. No real difficulty — pure joy.

**What to do:**
- Design level 36 "Victory Lap" with:
  - All 6 characters present
  - Wide, spacious layout (1600x800 or larger) — room to play
  - Every mechanic represented: platforms of varying heights, 1-2 moving platforms, buttons + doors, gentle hazards (easy to avoid), a secret collectible area
  - No mandatory stacking required, but a fun optional stacking spot with a rewarding visual
  - Multiple exits clustered together (not a puzzle — finding exits is easy)
  - Generous star challenge: time target 120s (very relaxed), easy no-death, visible secret
- **Narration:** "This one isn't a test. This one is for you. For all of you. Go play."
- **Tone:** celebratory. Background should be Act 5 (transcendence) with maximum environmental beauty. All particles and effects active.
- Place after the bonus stacking levels (level 36, after L35)
- Accessible only after completing L30 (all main campaign). Show as a special golden cell in level select (B-08).

**Files:** `src/systems/levels.nim` (new level 36 definition)

**Testing:** Play level 36. Should feel relaxed, celebratory, and use every mechanic without punishing difficulty.

---

### H-11 · Trigger-based narration zones `[high]`

**Depends on:** H-01 (narration expansion)

**Context:** Currently, narration is tied to level start — a single `narration: string` per level. The spec calls for discovery-based mid-level story beats via invisible trigger zones placed throughout levels. Players walking through different parts of a level encounter narration organically, pacing emotional beats within gameplay rather than only between levels.

**What to do:**
- Add `NarrationZone` type to `src/entities/level.nim`:
  ```
  NarrationZone* = object
    x*, y*: float           # top-left corner of the trigger rect
    width*, height*: float  # zone dimensions
    text*: string           # narration text to display
    characterFilter*: string # if non-empty, only this character name triggers it (e.g., "Pip")
    once*: bool             # if true (default), fires only the first time per level attempt
    requireAll*: bool       # if true, fires only when ALL active characters are in the zone
  ```
- Add `narrationZones*: seq[NarrationZone]` field to the `Level` type
- **Detection:** In the game update loop (not physics — narration is a game-level concern):
  - For each narration zone, check AABB overlap with each active character via bumpy
  - If `characterFilter` is non-empty, only trigger for that specific character
  - If `requireAll` is true, trigger only when every character in the level is within the zone bounds
  - If `once` is true (default), mark the zone as triggered for this level attempt via `triggeredZones: set[int]` (indexed by zone order) in game state. Reset on level restart.
  - When triggered: display the narration text via the existing narration ribbon (B-07, complete). If narration is already playing, queue the new text (display after current finishes).
- **Narration zone placement examples:**
  - At a scenic vista: "She had never been this high. The world looked different from up here."
  - At a dangerous ledge: "Don't look down. Or do. Sometimes the fear is the point."
  - Where two paths reunite: "You found each other."
  - Near a particularly beautiful light source or backdrop: "It was quiet here. The good kind of quiet."
  - `characterFilter` example: only Pip triggers "What's up there?" near a high platform. Only Bruno triggers "I'll hold this." near a weight button.
  - `requireAll` example: all characters must gather at a rest point before a door opens — "Everyone's here. That's what matters."
- **Level placement:** Add 2-4 narration zones per Act 3-5 level. Acts 1-2 levels are short enough that the existing per-level narration suffices. Acts 3-5 levels are longer and benefit from mid-level story beats. Some zones should be off the main path (reward exploration with narrative).
- Multiple triggers per level are supported. Order matters for queued narration — earlier-numbered zones that trigger simultaneously display first.

**Files:** `src/entities/level.nim` (new type + field), `src/game.nim` (zone detection, trigger state tracking, narration queuing), `src/systems/levels.nim` (place narration zones in Act 3-5 levels)

**Testing:** Place a narration zone in a test level. Walk a character through it — verify narration ribbon appears with zone text. Walk through again — no re-trigger (once=true). Place a characterFilter zone — verify only the specified character triggers it. Place a requireAll zone — verify it only triggers when all characters are inside.

---

## Dependency Graph

```
H-01 (Narration expansion) ──┬── H-02 (First-meeting moments)
                              ├── H-03 (Thought bubbles)
                              ├── H-04 (Act 5 homecoming) ── H-09 (End-game epilogue)
                              ├── H-07 (Opening crawl)
                              ├── H-08 (Narration callbacks)
                              └── H-11 (Trigger-based narration zones)

H-02 ── B-06 (Level transitions) ✓

H-05 (Star challenges) ✓

H-06 (Difficulty design) ~ ── E-02 (Stacking) ✓, D-04 (Moving platforms) ~

H-10 (Bonus level) — no deps
```

H-01 is the critical path — unlocks six downstream tickets (H-02, H-03, H-04, H-07, H-08, H-11). H-09 depends on H-04. H-05 is complete. H-06 is substantially complete. H-10 and H-11 are independent of each other.

## Cross-Area Dependencies

- **H-02** uses **B-06** (level transition, complete) for spotlight/glow-in effect. Benefits from **C-01** (glow, complete). Must coordinate with **C-16** (camera overview) — if both trigger on the same level, camera overview plays first, then first-meeting intro.
- **H-04** references **F-04** (happy bounce) for celebration and **G-02** (harmonic audio) for final chord. Complementary, not blocking. L30 finale design is already in place (shared exit).
- **H-05** (complete) feeds into **B-08** (level select) which displays star ratings.
- **H-06** depends on **E-02** (stacking, complete) and **D-04** (moving platforms, mostly complete). Level definitions exist; tuning and verification remain.
- **H-03** complements **F-03** (proximity awareness, complete) and **G-01** (proximity glow) — all respond to character proximity.
- **H-07** (opening crawl) uses the `storyBeat` game state from **H-01**. Should play Act 1 ambient music from **D-02** (complete).
- **H-08** (narration callbacks) references narration text from **H-02** (first-meeting moments) — callbacks echo introduction lines. H-02 should be written first so callback text can reference it.
- **H-09** (epilogue) is the narrative mirror of **H-07** (opening crawl). Together they bookend the entire experience. H-09 transitions to **B-10a** (win screen). Should play Act 5 resolved chord from **G-03** (emotional arc audio).
- **H-10** (bonus level) should be accessible from **B-08** (level select) as a special post-game entry. Star challenges from **H-05** (complete) apply.
- **H-11** (trigger-based narration zones) displays text via the narration ribbon from **B-07** (contextual HUD, complete). Zone detection uses bumpy AABB overlap, same pattern as **D-13** (checkpoint zones). Narration zones and checkpoints are complementary invisible zone types — both are placed by level designers in Act 3-5 levels.

## Technical Notes

- The `storyBeat` game state (H-01) should share rendering code with `actTitle` — both display centered text on dark background with fades.
- First-meeting intros (H-02): freezing physics must also freeze moving platforms, particles, music tempo. Use a `gameFrozen: bool` flag checked by all update systems.
- Thought bubble text (H-03): use same font/rendering as narration ribbons. Small font — intimate, not announcements.
- Save system (H-05, complete): jsony handles missing fields gracefully (defaults to zero values). Old saves won't break.
- Level definitions (H-06): levels.nim is now 1,310 lines with 35 levels. If it grows further, consider splitting into per-act files.
- Narration strings are the soul of the game. Every line should be reviewed for emotional resonance. Show character through observation, not explanation.
- L30 shared exit confirmed: all 6 character exits positioned at (900, 410) with 40x50 dimensions.
- Opening crawl (H-07): paragraph timing (reveal + hold + fade) totals ~8s per paragraph. Full crawl is ~35s. Skippable but not too fast — the player just clicked "New Game" and expects a moment of setup.
- Narration callbacks (H-08): these are most powerful when they use slightly altered phrasing of the original line, not exact quotes. Memory is imprecise — the callback should feel like remembering, not quoting.
- Epilogue (H-09): the "cannot skip entirely" design decision is deliberate. The player earned this moment by completing 30 levels. Rushing past it cheapens the payoff. However, space-to-advance respects player agency.
- Bonus level (H-10): level 36 should be flagged differently from main campaign levels so the game knows L30 is still the "final" level for narrative purposes (H-04 finale, H-09 epilogue). Bonus levels don't trigger the ending sequence.
- Trigger-based narration zones (H-11): use `set[int]` for `triggeredZones` (indexed by zone order in the level's seq) — efficient O(1) lookup, reset to empty on level restart. If narration is already playing when a zone triggers, queue the text — the existing narration system should support a `pendingNarration: seq[string]` or similar queue. Zones with `requireAll=true` require iterating all characters per frame — acceptable cost for 2-4 zones per level. `characterFilter` comparison: match against character name string for readability in level definitions.
