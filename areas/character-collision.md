# Area E — Character-Character Collision

**Goal:** Characters are solid to each other. Stacking enables new vertical puzzles.

**Priority:** Critical — this is a foundational gameplay mechanic that unlocks puzzle design for Acts 3-5.

---

## Current State

**Physics:** `src/systems/physics.nim` (260 lines) handles gravity, AABB collision with platforms, moving platform riding, hazard/exit detection, and per-character ability physics. The `updatePhysics()` proc iterates over characters and resolves collisions against static and moving platforms. A character-character collision pass exists (added after platform collision). Characters are solid to each other.

**Character type:** `src/entities/character.nim` (185 lines) defines the `Character` ref object with position (x, y), velocity (vx, vy), dimensions (width, height), grounded state, and ability enum. Characters have `grounded: bool` set by collision resolution. The `ridingCharacterId` field tracks stacking relationships.

**Collision primitives:** The physics system uses manual AABB intersection and resolution. bumpy is available for geometry types.

**Character dimensions (from code):**
| Character | Width | Height | Notes |
|-----------|-------|--------|-------|
| Pip | 24 | 24 | Smallest — natural rider |
| Luca | 28 | 28 | Medium |
| Bruno | 40 | 40 | Largest — natural base for stacking |
| Cara | 20 | 20 | Narrowest — wall jump specialist |
| Felix | 20 | 50 | Tall and thin |
| Ivy | 28 | 28 | Medium |

**Levels:** `src/systems/levels.nim` (437 lines) defines 15 levels across Acts 1-3. No existing level specifically requires stacking as a mandatory mechanic.

---

## Tickets

### E-01 · Character-character AABB collision `[critical]` — LIKELY COMPLETE

**What exists:** `updatePhysics()` in `src/systems/physics.nim` includes a character-character collision pass after the platform collision pass. Characters are solid to each other.

**Spec requirements (verify implementation matches):**
- For each unique pair of characters (N*(N-1)/2 checks, max 15 pairs for 6 characters):
  - Skip pairs where either character is dead or respawning
  - Check AABB overlap
  - Resolve by pushing along the smallest penetration axis
  - Split displacement 50/50 between both characters
  - Exception: if one character is grounded and the other is falling, prefer vertical resolution so the falling character lands on top
  - After resolution, update grounded state: if pushed upward (landed on another), set `grounded = true`
- Prefer vertical resolution over horizontal when penetration depths are close (within 4px)
- Characters at exits should still be solid

**Files:** `src/systems/physics.nim`

**Testing:** `make test` — unit test: place two characters overlapping, run one physics step, verify they no longer overlap. Test vertical landing: place one above another with downward velocity, verify upper becomes grounded.

---

### E-02 · Stacking and riding `[critical]` — LIKELY COMPLETE

**Depends on:** E-01

**What exists:** `ridingCharacterId: int` field exists on `Character`. Stacking logic implemented in physics.nim.

**Spec requirements (verify implementation matches):**
- `ridingCharacterId` default -1 (not riding anyone)
- Riding detection: character grounded, bottom edge within 2px of another's top edge, horizontal bounds overlap
- Carry riders: moving character adds horizontal displacement to any rider on top
- Stack propagation: process from bottom of stack upward (Bruno → Luca → Pip)
- Grounded state: riding character is grounded (can jump, resets jump count)
- Multi-level stacks: support 3+ characters tall
- Max theoretical stack: Bruno(40) + Felix(50) + Luca(28) + Ivy(28) + Pip(24) + Cara(20) = 190px

**Files:** `src/systems/physics.nim`, `src/entities/character.nim`

**Testing:** Stack Pip on Bruno, move Bruno right, verify Pip moves with Bruno. Test 3-character stack. Test jumping off a stack (ridingCharacterId clears).

---

### E-03 · Stacking puzzle levels `[medium]`

**Depends on:** E-02

**What to do:**
- Add 2-3 levels in Acts 3-4 that require character stacking to complete
- **Stacking tutorial level:** A level with a ledge no single character can reach. Bruno stands at the base, Pip jumps on Bruno's head to reach the ledge. Simple, teaches the mechanic. Place as level 13 or 14 (Act 3 start).
- **Multi-stack level:** Requires a 3-character stack. High platform reachable only by: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, 24px, then double-jumps from Luca's head). Exits at different heights force the team to disassemble in a specific order.
- **Optional: moving stack level:** Characters must stack on a moving platform to reach a high exit while the platform moves under a low ceiling.
- Each level should have narration acknowledging the cooperation: "Bruno held steady. He knew they needed him exactly where he was." / "Pip had never been this high. She could see everything from up here."
- Follow existing level definition patterns in `src/systems/levels.nim`

**Files:** `src/systems/levels.nim`

**Testing:** Play each new level. Verify: (1) cannot be completed without stacking, (2) all characters reach their exits, (3) narration displays correctly.

---

## Dependency Graph

```
E-01 (AABB collision) ✓? ── E-02 (Stacking/riding) ✓? ── E-03 (Stacking levels)
```

E-01 and E-02 appear complete based on codebase state (physics.nim has character-character collision pass, ridingCharacterId exists). E-03 (stacking puzzle levels) remains.

## Cross-Area Dependencies

- **H-06** (Acts 3-5 difficulty design) depends on E-02 — stacking is a core mechanic for hard puzzles.
- **E-03** (stacking levels) feeds into the broader level campaign. New levels should be consistent with the act structure defined in H-06.
- **F-03** (proximity awareness) benefits from E-01's collision detection — characters close enough to collide are close enough to react visually.

## Technical Notes

- The physics system uses a time scale of 0.83 (`TIME_SCALE` in constants.nim). Character-character collision resolution respects scaled delta time.
- Character dimensions in the code differ from the spec table. Use code values (Pip 24x24, Bruno 40x40) as authoritative.
- The `ridingCharacterId` field enables particle and audio systems to detect stacking for visual/audio feedback.
- Wall jump (Cara) + character collision: Cara should be able to wall-jump off another character's side. This falls out naturally from horizontal collision resolution — test explicitly.
- Moving platform riding already exists. Stacking "carry" logic uses the same pattern: apply base character's displacement to rider.
