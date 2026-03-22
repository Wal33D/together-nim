# Area E — Character-Character Collision

**Goal:** Characters are solid to each other. Stacking enables new vertical puzzles.

**Priority:** Critical — this is a foundational gameplay mechanic that unlocks puzzle design for Acts 3-5.

---

## Current State

**Physics:** `src/systems/physics.nim` (260 lines) handles gravity, AABB collision with platforms, moving platform riding, hazard/exit detection, and per-character ability physics. The `updatePhysics()` proc iterates over characters and resolves collisions against static and moving platforms only. Characters currently pass through each other — there is no character-character collision pass.

**Character type:** `src/entities/character.nim` (185 lines) defines the `Character` ref object with position (x, y), velocity (vx, vy), dimensions (width, height), grounded state, and ability enum. Characters have `grounded: bool` which is set by platform collision resolution. There is no concept of "standing on another character."

**Collision primitives:** The physics system uses manual AABB intersection (`intersects(a, b: Rect)`) and manual resolution (push along smallest penetration axis). bumpy is available but not currently used for character collision — only referenced in `entities/level.nim` for level geometry types.

**Character dimensions (from code):**
| Character | Width | Height | Notes |
|-----------|-------|--------|-------|
| Pip | 24 | 24 | Smallest — natural rider |
| Luca | 28 | 28 | Medium |
| Bruno | 40 | 40 | Largest — natural base for stacking |
| Cara | 20 | 20 | Narrowest — wall jump specialist |
| Felix | 20 | 50 | Tall and thin |
| Ivy | 28 | 28 | Medium |

**Levels:** `src/systems/levels.nim` (437 lines) defines 15 levels across Acts 1-3. No existing level requires stacking because the mechanic doesn't exist yet.

---

## Tickets

### E-01 · Character-character AABB collision `[critical]`

**What exists:** `updatePhysics()` in `src/systems/physics.nim` resolves character-vs-platform collisions in a per-character loop. After this loop, characters have updated positions but have not been checked against each other.

**What to do:**
- After the existing platform collision pass in `updatePhysics()`, add a character-character collision pass
- For each unique pair of characters (N*(N-1)/2 checks, max 15 pairs for 6 characters):
  - Skip pairs where either character is dead or respawning (`isDying()` or `isRespawning()`)
  - Check AABB overlap using the existing `intersects()` helper
  - Resolve by pushing along the smallest penetration axis:
    - Calculate X penetration and Y penetration
    - Push along the smaller axis to minimize displacement
    - Split displacement 50/50 between both characters (neither is "immovable")
    - Exception: if one character is grounded and the other is falling, prefer vertical resolution so the falling character lands on top
  - After resolution, update grounded state: if a character was pushed upward (landed on another), set `grounded = true`
- Prefer vertical resolution over horizontal when penetration depths are close (within 4px) — this makes characters land on top of each other rather than sliding sideways, which feels more natural
- Characters at exits (`atExit = true`) should still be solid — they don't disappear until the level completes

**Design notes:**
- 15 pair checks per frame is trivial — no spatial partitioning needed
- Resolution order matters: iterate pairs in consistent order (by character index) to avoid jitter
- Do NOT use iterative solver (multiple passes) — one pass is sufficient for 6 characters with the sizes involved

**Files:** `src/systems/physics.nim`

**Testing:** `make test` — add a unit test: place two characters overlapping, run one physics step, verify they no longer overlap and are adjacent. Test vertical landing: place one character directly above another with downward velocity, verify the upper character becomes grounded.

---

### E-02 · Stacking and riding `[critical]`

**Depends on:** E-01

**What exists:** After E-01, characters collide and can land on each other. But standing on another character doesn't carry the rider when the base moves, and grounded state from character-standing may not persist correctly across frames.

**What to do:**
- Add `ridingCharacterId: int` field to `Character` (default -1, meaning "not riding anyone")
- After the character-character collision pass, detect riding relationships:
  - A character is "riding" another if:
    1. They are grounded (resolved collision pushed them upward)
    2. Their bottom edge is within 2px of the other character's top edge
    3. Their horizontal bounds overlap (they're actually on top, not beside)
  - Set `ridingCharacterId` to the ID of the character being stood on
  - Clear `ridingCharacterId` if none of the above conditions are met
- Carry riders: when a character moves horizontally (either from input or from being carried themselves), add their horizontal displacement to any character riding on top
  - This must propagate up the stack: if Pip rides Luca who rides Bruno, moving Bruno moves both Luca and Pip
  - Process from bottom of stack upward: sort characters by Y position (lowest Y = highest on screen, but in game coords, highest Y = lowest position), process bottom-most first
- Grounded state: a character riding another character is grounded (can jump, resets jump count)
- Bruno (40×40) is the natural base — Pip (24×24), Cara (20×20), and Luca (28×28) can all stand on him
- Support multi-level stacks: 3+ characters tall. With 6 characters, theoretical max stack height = Bruno(40) + Felix(50) + Luca(28) + Ivy(28) + Pip(24) + Cara(20) = 190px — enough to reach high platforms

**Files:** `src/systems/physics.nim`, `src/entities/character.nim`

**Testing:** Unit test: stack Pip on Bruno, move Bruno right 50px, verify Pip also moved right 50px. Test 3-character stack: Pip on Luca on Bruno, move Bruno, verify all three move. Test jumping off a stack: Pip on Bruno, Pip jumps, verify Pip's `ridingCharacterId` clears.

---

### E-03 · Stacking puzzle levels `[medium]`

**Depends on:** E-02

**What to do:**
- Add 2-3 levels in Acts 3-4 that require character stacking to complete
- **Stacking tutorial level:** A level with a ledge that no single character can reach alone. Bruno stands at the base, Pip jumps on Bruno's head to reach the ledge. Simple, teaches the mechanic. Place this as level 13 or 14 (Act 3 start).
- **Multi-stack level:** A level requiring a 3-character stack. High platform reachable only by: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, 24px, then double-jumps from Luca's head). Exits at different heights force the team to disassemble the stack in a specific order.
- **Optional: moving stack level:** Combine stacking with a moving platform — characters must stack on a moving platform to reach a high exit while the platform moves under a low ceiling (forces the stack to form at the right moment).
- Each level should have narration that acknowledges the cooperation: "Bruno held steady. He knew they needed him exactly where he was." / "Pip had never been this high. She could see everything from up here."
- Follow existing level definition patterns in `src/systems/levels.nim`: platform arrays, hazard zones, exit positions, character spawn positions on the first platform

**Files:** `src/systems/levels.nim`

**Testing:** Play each new level. Verify: (1) the level cannot be completed without stacking, (2) all characters can reach their exits, (3) narration displays correctly.

---

## Dependency Graph

```
E-01 (AABB collision) ── E-02 (Stacking/riding) ── E-03 (Stacking levels)
```

Strictly sequential — each ticket builds on the previous.

## Cross-Area Dependencies

- **H-06** (Acts 3-5 difficulty design) depends on E-02 — stacking is a core mechanic for hard puzzles.
- **E-03** (stacking levels) feeds into the broader level campaign. New levels should be consistent with the act structure defined in H-06.
- **F-03** (proximity awareness) benefits from E-01's collision detection — characters that are close enough to collide are certainly close enough to react to each other visually.

## Technical Notes

- The physics system uses a time scale of 0.83 (`TIME_SCALE` in constants.nim). Character-character collision resolution must respect the same scaled delta time.
- Character dimensions in the code differ from the spec table. Use the code values (Pip 24×24, Bruno 40×40, etc.) as authoritative.
- The `ridingCharacterId` field enables the particle system and audio system to detect stacking for visual/audio feedback (e.g., proximity sparkles intensify when stacked).
- Wall jump (Cara) + character collision: Cara should be able to wall-jump off another character's side. This falls out naturally from E-01 if horizontal collision is resolved correctly, but test explicitly.
- Moving platform riding already exists in physics.nim. The stacking "carry" logic (E-02) should use the same pattern: apply base character's displacement to the rider after collision resolution.
