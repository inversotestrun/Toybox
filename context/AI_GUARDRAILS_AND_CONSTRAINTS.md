# AI_GUARDRAILS_AND_CONSTRAINTS.md

> **Role for LLMs:** Hard rules. Performance constraints, prompt templates, acceptance checklists, scope control, and Roblox-specific guardrails that ALL AI-generated output must respect.
>
> **When to read:** EVERY TIME before generating code, assets, UI, or making architectural decisions. This is the safety net.
>
> **NOT the source of truth for:** What features to build (use `../docs/MVP_SCOPE.md`) or how systems connect (use `../docs/SYSTEM_ARCHITECTURE.md`).

---

## Status

Updated to align with the restructured MVP (wave-survival loop, not multi-minigame). Performance budgets now reference `../docs/TECHNICAL_DESIGN.md` §3 as the definitive numbers. If this file and TECHNICAL_DESIGN.md conflict, TECHNICAL_DESIGN.md wins for specific numbers.

---

## 1. Global Rules for ALL AI Agents

### Hard rules (violations = reject the output)

- Do NOT create huge all-in-one scripts
- Do NOT generate systems outside the current MVP scope (see `../docs/MVP_SCOPE.md`)
- Do NOT add unnecessary physics (anchor by default)
- Do NOT add large unoptimized meshes
- Do NOT create excessive particles (≤ 8 active emitters/client), lights (≤ 6 dynamic), or post-processing
- Do NOT create client-authoritative rewards, currency, damage, cooldowns, or win states
- Do NOT add pay-to-win mechanics
- Do NOT build advanced features before the core loop works
- Do NOT edit unrelated files
- Do NOT rename core folders without permission

### Must-follow rules

- Keep every system modular (one file, one job)
- Keep code readable and testable
- Prioritize mobile performance (mid-tier Android phone ≥ 30 FPS)
- Use anchored objects unless physics is explicitly required
- Use simple hitboxes and collision
- Keep the alpha scope small (see `../docs/MVP_SCOPE.md`)
- Add debug tools for every major system
- Use config files for ALL balance values — no magic numbers in service code
- Keep server logic authoritative
- Test every new feature in isolation
- Make sure the first 60 seconds are understandable
- Cut complexity before adding more features

---

## 2. Performance Budgets (summary — definitive numbers in `../docs/TECHNICAL_DESIGN.md` §3)

| Resource | MVP budget | Stop development if exceeded |
|----------|-----------|------------------------------|
| Workspace parts | < 3,500 | > 6,000 |
| Unanchored parts | < 25 | > 60 |
| Concurrent enemies | ≤ 4 | > 8 |
| Pathfinding calls/sec | ≤ 8 | > 20 |
| RemoteEvents/player/sec | ≤ 15 | > 40 |
| Active particle emitters/client | ≤ 8 | > 20 |
| Dynamic lights | ≤ 6 | > 12 |
| ScreenGui descendants | ≤ 200 | > 500 |
| `GetDescendants()` on Workspace per-frame | 0 | Any |
| `while true do` loops | 0 (except one Heartbeat aggregator) | Any per-enemy |

---

## 3. Roblox-Specific Guardrails

### Physics
- Anchor by default. Unanchor only for brief scripted moments.
- Mesh collision = `Box` or `Hull`. Never `PreciseConvexDecomposition` on decorative meshes.
- No constraints (Hinge, Rope, Spring) in MVP.

### Meshes
- One MeshPart per logical prop (no 50-part decorations)
- Texture target: 256×256 or 512×512, never 2048+
- `RenderFidelity = Automatic` for LOD
- Decorative meshes: `CollisionFidelity = Box`, `CanCollide = false`

### Scripts
- Event-driven logic preferred
- CollectionService tags for runtime queries
- Single Heartbeat aggregator for all enemy AI
- Throttled checks (never per-frame unless justified)
- Server-authoritative for all gameplay-critical state

### Networking / Security
- Client may request actions. Server validates and decides.
- Client NEVER: names hit targets, decides damage, awards currency, computes the Sleep Meter, decides Freeze outcomes, writes DataStore
- All RemoteEvents have rate limits (see `../docs/TECHNICAL_DESIGN.md` §1.2)
- Anti-teleport: > 30 studs in 0.2s without server teleport → rollback

### VFX
- Pre-cache templates in `ReplicatedStorage/Assets/ParticleTemplates`
- Clone → parent to `Workspace.VFX` → `Debris:AddItem(lifetime + 0.5s)`
- No persistent emitters in world geometry
- Particle `Rate` ≤ 30, `Lifetime` ≤ 2

### UI
- Sleep Meter lerps at 5 Hz (from `NoiseChanged` broadcasts)
- No `Heartbeat`-driven UI updates
- Mobile-first: smallest interactable ≥ 50 px on a 4-inch screen
- No idle animations on critical UI

---

## 4. Scope Control

### What is in MVP (build this)
See `../docs/MVP_SCOPE.md` — the strict contract.

### What is NOT in MVP (do not build)
- Cursed Toy social-deduction
- Multiple minigame types (Battery Hunt, Vacuum, etc.)
- More than 1 toy class (Action Figure is the only one; Plushie is Should-Have)
- Shop, cosmetics, mastery, quests
- Multiple maps
- DataStore (stub only in MVP; real impl is Should-Have Week 7)
- Trading, pets, clans, ranked, story mode, UGC

**Rule:** If it's not in MVP Must-Have, it requires a written justification before building.

---

## 5. AI Output Acceptance Checklists

### Before accepting AI-generated CODE

- [ ] Solves one clear problem
- [ ] Belongs in the correct service/module per `../docs/FILE_STRUCTURE.md`
- [ ] Server-authoritative where needed
- [ ] RemoteEvents validated and rate-limited
- [ ] No unnecessary loops
- [ ] No memory leaks
- [ ] Cleanup logic included
- [ ] Balance values in config (not hardcoded)
- [ ] Does NOT edit unrelated files
- [ ] Test steps included
- [ ] Can be reverted safely via Git

### Before accepting AI-generated ASSETS

- [ ] Readable silhouette
- [ ] Low complexity (fits budget)
- [ ] Matches art style (stylized toy horror)
- [ ] Collision is simple (Box/Hull or none)
- [ ] Anchored if possible
- [ ] No tiny details invisible at play distance
- [ ] Reusable
- [ ] Mobile-friendly

### Before accepting AI-generated UI

- [ ] Readable on 360×640 mobile
- [ ] Shows only important information
- [ ] Warnings are obvious (especially Sleep Meter and Freeze)
- [ ] Does not obscure gameplay
- [ ] Layout is simple
- [ ] Buttons ≥ 50 px on mobile

---

## 6. Prompt Templates for AI Agents

### System prompt (prepend to any AI working on this project)

```
You are helping build Toybox After Dark, a Roblox wave-survival game where players become tiny toys at midnight and must avoid waking a giant kid.

Priorities:
1. Playable core loop (Sleep Meter + Freeze + combat + waves + Giant Hand boss)
2. Mobile performance (mid-tier Android ≥ 30 FPS)
3. Clean modular Roblox Luau code (one file, one job)
4. Simple optimized assets
5. Modern readable UI
6. Strict scope control

Hard constraints:
- Do not create huge all-in-one scripts.
- Do not add non-MVP features unless explicitly asked.
- Do not use unnecessary physics — anchor by default.
- Do not create complex mesh collision.
- Do not create excessive particles (≤8 active emitters) or lights (≤6 dynamic).
- Do not trust the client for rewards, currency, cooldowns, noise, damage, or win states.
- Use server-authoritative logic for gameplay-critical systems.
- Use config tables for all balance values.
- Include test instructions.
- Include cleanup logic.
- Avoid scope creep.

Current MVP:
- One bedroom arena (The Bedroom)
- One player class: Action Figure (melee 3-hit combo + dash)
- One enemy: Shadow Toy (chase + bite)
- 5 waves (Wave 5 = Giant Hand boss)
- Sleep Meter (noise → Freeze → Giant Hand)
- Upgrade pedestals between waves (3 upgrades)
- Battery currency (round-scoped, no DataStore in MVP)
- HUD: health, Sleep Meter, wave counter, battery counter
- Solo + 1–4 player co-op via private server

When generating output:
- State what file it belongs in (per docs/FILE_STRUCTURE.md).
- Keep the change small.
- Explain assumptions.
- List performance risks.
- List test steps.
- Do not modify unrelated systems.
```

### Negative prompt (for asset generation)

```
Avoid: high-poly geometry, excessive tiny details, loose physics objects, complex collision, realistic gore, visual clutter, too many lights, too many particles, unreadable silhouettes, messy topology, thin fragile pieces, overly realistic textures, noisy patterns, unnecessary moving parts, non-mobile-friendly design, unanchored decorative props.
```

---

## 7. Red Flags — STOP and FIX

If any of these occur, stop adding features and fix the problem:

1. Server step time > 16 ms
2. Client framerate < 30 on mobile during a wave
3. Memory growing > 5 MB/min over 10 minutes
4. RemoteEvent throughput > 60 KB/s/player
5. Any `GetDescendants()` in a hot path
6. Any per-frame pathfinding
7. Particle count growing across waves (cleanup missing)
8. UI stutters during Freeze

---

## 8. Human Review Gates

### Gate 1: Core Loop (before adding polish)
Can a player complete a full round? Does Sleep Meter work? Does Freeze work? Does Giant Hand work? Can they replay?

### Gate 2: Fun (before adding more content)
Is the combat satisfying? Do players understand the Sleep Meter? Do they laugh/panic during Freeze? Do they want another round?

### Gate 3: Performance (before public testing)
Does it run ≥ 30 FPS on mobile? Are most props anchored? Are particles controlled? Are scripts event-driven?

### Gate 4: Release (before soft-launch)
Is onboarding clear? Does the game recover from players leaving? Are rewards server-side? Are bugs logged?

---

## 9. Cross-references

- Definitive performance numbers → `../docs/TECHNICAL_DESIGN.md` §3
- Definitive scope → `../docs/MVP_SCOPE.md`
- Remote specs and exploit prevention → `../docs/TECHNICAL_DESIGN.md` §1 + §4
- File structure → `../docs/FILE_STRUCTURE.md`
- System architecture → `../docs/SYSTEM_ARCHITECTURE.md`
- Creative context → `ORIGINAL_GAME_VISION.md`
- Workflow process → `AI_WORKFLOW_AND_PRODUCTION.md`
