# ROADMAP.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §22 + §23.
> Eight-week schedule and the first 25 implementation tasks for Toybox After Dark.
> The schedule and the task list are **binding contracts** — deviation needs a written justification.

---

## 1. Schedule Summary

The vertical slice (one playable round, end-to-end) is required by **end of Week 4**. MVP is **end of Week 5**. Weeks 6–8 are polish + Should-Haves.

| Week | Goal                                            | Outcome                                                      |
| ---- | ----------------------------------------------- | ------------------------------------------------------------ |
| 1    | Foundation                                      | Rojo, Bootstrap, Network, utilities, no warnings on Play     |
| 2    | Map block-out + player spawn                    | Two players join, walk every named area, no fall-out          |
| 3    | Combat + one enemy                              | Player can attack and kill a Shadow Toy; Shadow Toy bites back |
| 4    | Sleep Meter + Freeze + Hand (**vertical slice**) | The signature mechanic works end-to-end                       |
| 5    | Wave loop + upgrades + round end (**MVP**)       | Solo run from Wave 1 → Wave 5 → Win → Round End → Play Again  |
| 6    | Polish pass 1 (look + sound + mobile)            | Game feels real on a 4-inch phone at ≥ 30 fps                 |
| 7    | Should-Haves (Plushie + Pistol + DataStore)      | Two classes, two weapons, persistent batteries                |
| 8    | Polish pass 2 + soft-launch prep                 | 10-person playtest, zero stop-the-world bugs, soft-launch link |

```mermaid
gantt
    title Toybox After Dark — 8 Week Plan
    dateFormat  YYYY-MM-DD
    section Foundation
    Rojo + Bootstrap            :a1, 2026-06-01, 7d
    Map Block-out               :a2, after a1, 7d
    section Vertical Slice
    Combat + Shadow Toy         :b1, after a2, 7d
    Sleep Meter + Hand (SLICE)  :b2, after b1, 7d
    section MVP
    Wave Loop + UI (MVP DONE)   :c1, after b2, 7d
    section Polish
    Polish Pass 1               :d1, after c1, 7d
    Plushie + Pistol + DataStore:d2, after d1, 7d
    Polish 2 + Soft Launch      :d3, after d2, 7d
```

---

## 2. Per-Week Plan

### Week 1 — Foundation

- **Systems:** Rojo project, `Bootstrap.server`, `Bootstrap.client`, `Network.lua`, `Logger`, `Signal`, `Maid`, `Tagging`. `RoundService` skeleton (Lobby phase only).
- **Studio:** install Rojo plug-in; sync; verify §8 hierarchy in [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md).
- **Test focus:** Rojo sync clean; client receives one test ping from server.
- **DoD:** `rojo build -o ToyboxAfterDark.rbxlx` produces a non-empty file; pressing Play shows `[BOOT] Server up` + `[BOOT] Client up`, no warnings.
- **Risk:** Rojo path mismatches. Mitigation: build `default.project.json` from the tree by hand and commit it before any code.

### Week 2 — Map Block-out + Player Spawn

- **Systems:** `RoundService` (Lobby + Prep), `PlayerStateService` (HP + spawn), spawn tagging.
- **Studio:** the Bedroom block-out per [`MAP_PLAN.md`](./MAP_PLAN.md), §9 — oversized parts, no meshes yet, all spawn Parts tagged.
- **Test focus:** two players spawn at Toybox; walk every named area; boundaries solid.
- **DoD:** Two players join, spawn at the Toybox, walk to every named area without falling out of bounds.
- **Risk:** scale feels wrong. Mitigation: place a default Roblox dummy next to a real-world reference and eyeball.

### Week 3 — Combat + One Enemy

- **Systems:** `CombatService`, `DamageService`, `HitboxQuery`, `ClientCombat`, `WeaponConfig`, `EnemyController` skeleton, `ShadowToyAI` (Idle + Chase + Attack), `EnemyConfig`, `WaveService:SpawnOne`.
- **Studio:** import or block-out Shadow Toy template into `ServerStorage.EnemyTemplates`; sword stand-in.
- **Test focus:** swing connects in range / misses out of range; damage is server-side; enemy dies + despawns; rate limit triggers on spam.
- **DoD:** I attack a Shadow Toy with the 3-hit combo; it bites me back; one of us dies first.
- **Risk:** hitbox feels mushy. Mitigation: forward `OverlapParams` cylinder, not a single ray. Tune numerically before tuning visuals.

### Week 4 — Sleep Meter + Freeze + Hand (Vertical Slice)

- **Systems:** `NoiseService`, `SleepMeterController`, `FreezeController`, `HandService`, `PunishService`, `PunishUIController`, configs (`NoiseConfig`, `SleepMeterConfig`, `HandConfig`).
- **Studio:** import the Giant Hand model into `ServerStorage.BossTemplates`; set `HandRig` rest position above the bed.
- **Test focus:** spike meter via `/noise 80` → Yellow → Orange → Red → Freeze → Hand strike → Laundry Basket → escape → respawn.
- **DoD:** A 90-second clip exists where two players play the loop end-to-end and one of them gets Hand-grabbed for being loud.
- **Risk:** Freeze feels unfair if camera-only motion triggers it. Mitigation: only check HRP world-position delta.

### Week 5 — Wave Loop + Upgrade Pedestals + HUD (MVP)

- **Systems:** `WaveService` full impl, `RoundService` all phases, `UpgradeService`, `UpgradeUIController`, `UpgradeConfig`, `RewardService`, `BatteryLedger`, `RoundEndController`, full HUD.
- **Studio:** place 3 Upgrade Pedestal Models around the Toybox with ProximityPrompts.
- **Test focus:** play 5 waves solo; battery counts match expected; upgrade prices re-checked server-side; round-end stats correct; Play Again resets.
- **DoD:** Clean solo run from Wave 1 → Wave 5 → Win → Round End → Play Again, no errors. **MVP COMPLETE.**
- **Risk:** boss too easy or impossible. Mitigation: half-day reserved for tuning `HandConfig`.

### Week 6 — Polish Pass 1 (Look + Sound + Mobile)

- **Systems:** `ClientFXService`, `SoundController`, `CameraEffects`, `MobileButtons`, simple animations.
- **Studio:** import P0 audio IDs into `audio_ids.lua`; place hero meshes (bed, desk, toybox); set `Lighting` for night mood.
- **Test focus:** mobile play test on a real phone (or 360×640 emulator); FPS ≥ 30 in busy waves.
- **DoD:** First-time-user can complete a round on a phone without confusion.
- **Risk:** perf dips. Mitigation: profile via MicroProfiler; check budgets in [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §3.

### Week 7 — Should-Haves: Plushie + Battery Pistol + DataStore

- **Systems:** per-class config (extend `WeaponConfig`), simple class-pick UI, `PlayerData` real DataStore impl.
- **Studio:** import Plushie + retex; import Battery Pistol mesh; add a class-select pedestal at the Toybox.
- **Test focus:** Plushie noise reduction; pistol cooldown + ammo; save-on-leave + load-on-join; load failure → no save.
- **DoD:** I can pick Plushie, kill Wave 1 quietly, leave, rejoin, and my battery balance is intact.
- **Risk:** DataStore corruption. Mitigation: `schemaVersion` gate + reject-and-default fallback. Two days of buffer.

### Week 8 — Polish Pass 2 + Soft-Launch Prep

- **Systems:** bug-fix sprint; Loudness Report polish; loading screen; tutorial prompts (FTUE).
- **Studio:** thumbnail + game icon; game-page copy; final lighting pass.
- **Test focus:** 4-player co-op stress test; full regression vs [`TESTING_PLAN.md`](./TESTING_PLAN.md); exploit-simulator pass.
- **DoD:** A 10-person playtest produces zero stop-the-world bugs and at least 5 clip-worthy moments. Ship a private soft-launch link.
- **Risk:** scope add. Mitigation: **feature freeze on Day 1 of Week 8.**

---

## 3. First 25 Implementation Tasks

Build order. Don't jump ahead. Each task has a clear DoD; complete it before moving to the next.

### Task 1 — Initialize Repository and Rojo Project

- **Files:** `default.project.json`, `.gitignore`, `README.md`
- **Output:** A buildable empty Rojo project, version-controlled
- **Test:** `rojo serve` starts; `rojo build` produces a `.rbxlx`
- **DoD:** `rojo build -o ToyboxAfterDark.rbxlx` produces a non-empty file with the §8 hierarchy.

### Task 2 — Add Shared Utilities

- **Files:** `Shared/Util/Signal.lua`, `Maid.lua`, `Logger.lua`, `RateLimit.lua`, `Tagging.lua`, `TweenHelper.lua`
- **DoD:** Each module loads via `require` without error and basic API works.

### Task 3 — Add Network Module + Remotes Bootstrap

- **Files:** `Shared/Network/Network.lua`
- **DoD:** All §13 remotes exist after server boot; Studio shows the tree.

### Task 4 — Server Bootstrap

- **Files:** `Server/Bootstrap.server.lua`
- **DoD:** Pressing Play emits `[BOOT] Server up`. Zero warnings.

### Task 5 — Client Bootstrap + Loading Screen

- **Files:** `Client/Bootstrap.client.lua`, `ReplicatedFirst/LoadingScreen.client.lua`
- **DoD:** Both client and server boot logs visible; no missing-instance errors.

### Task 6 — All Config Files (Stubs)

- **Files:** all `Shared/Config/*.lua` listed in [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md)
- **DoD:** All configs require cleanly. No service depends on them yet.

### Task 7 — Round State Machine (Skeleton)

- **Files:** `Server/Rounds/RoundStateMachine.lua`, `Server/Services/RoundService.lua`
- **DoD:** Server cycles Lobby → Prep → Wave (10 s) → BetweenWaves → Wave → … → RoundEnd → Lobby loop without stopping.

### Task 8 — Bedroom Block-out (Studio)

- **Files:** `assets/map/Bedroom.rbxm` (committed binary), Studio manual edit
- **DoD:** Map matches the [`MAP_PLAN.md`](./MAP_PLAN.md) ASCII diagram approximately; player can walk every named area.

### Task 9 — Spawn Tagging + Player Spawn

- **Files:** `PlayerStateService.lua`, manual tagging in Studio
- **DoD:** Joining always spawns at the Toybox.

### Task 10 — Player State Replication

- **Files:** `PlayerStateService.lua` (extend), `Types/PlayerState.lua`
- **DoD:** Client `print` of received state shows correct HP after a manual damage call.

### Task 11 — HUD Skeleton (Health + Wave + Battery)

- **Files:** `Client/Controllers/HUDController.lua`, `Client/UI/UIBuilder.lua`, UI templates
- **DoD:** All three elements visible and reactive.

### Task 12 — Damage Service

- **Files:** `Server/Combat/DamageService.lua`
- **DoD:** Calling `Apply` works for both player and NPC targets.

### Task 13 — Hitbox Query Helper

- **Files:** `Server/Combat/HitboxQuery.lua`
- **DoD:** Returns a list of distinct Humanoids in front of the player within range.

### Task 14 — Combat Service (Attack Validation)

- **Files:** `Server/Combat/CombatService.lua`
- **DoD:** A 3-hit combo lands within window; out-of-window resets to swing 1; spam dropped silently.

### Task 15 — Client Combat (Animation + Request)

- **Files:** `Client/Combat/ClientCombat.lua`, `Client/Input/InputBinder.lua`
- **DoD:** Visual swing visible; server validates and confirms.

### Task 16 — Shadow Toy Template + Enemy Controller Skeleton

- **Files:** `ShadowToy.rbxm`, `Server/NPC/EnemyController.lua`, `ShadowToyAI.lua`, `PathHelper.lua`
- **DoD:** Two-way combat with a single Shadow Toy works.

### Task 17 — Wave Service

- **Files:** `Server/Services/WaveService.lua`
- **DoD:** Five waves run when triggered manually; `WaveCleared` fires when alive=0 and all spawned.

### Task 18 — RoundService Wires to WaveService

- **Files:** `RoundService.lua` (extend)
- **DoD:** Going from start to RoundEnd works end-to-end without manual commands.

### Task 19 — Reward Service (Round-Scoped Ledger)

- **Files:** `Server/Rewards/BatteryLedger.lua`, `Server/Services/RewardService.lua`
- **DoD:** Battery counter HUD matches expected total per [`GAME_DESIGN.md`](./GAME_DESIGN.md), §7.

### Task 20 — Noise Service + Sleep Meter UI

- **Files:** `Server/Services/NoiseService.lua`, `Client/Controllers/SleepMeterController.lua`
- **DoD:** Meter visible, smooth, and clearly tied to player actions.

### Task 21 — Freeze Event + Punish Loop

- **Files:** `NoiseService.lua` (extend), `Client/Controllers/FreezeController.lua`, `Server/Services/PunishService.lua`, `Client/Controllers/PunishUIController.lua`
- **DoD:** Two distinct outcomes (held still = stay; moved = grabbed) work reliably.

### Task 22 — Hand Service (Boss Strike)

- **Files:** `Server/Services/HandService.lua`, `HandRig` Model in Workspace, `HandConfig.lua`
- **DoD:** Hand cycle is clean and clip-worthy.

### Task 23 — Boss Wave (Wave 5)

- **Files:** `WaveService.lua` (extend), `RoundService.lua` (Boss phase)
- **DoD:** Round ends with Win or Lose state via the Hand.

### Task 24 — Upgrade Pedestals + UI

- **Files:** `Server/Services/UpgradeService.lua`, `Client/Controllers/UpgradeUIController.lua`, place 3 pedestal Models
- **DoD:** A solo player can clear Wave 1, buy an upgrade, and feel it in Wave 2.

### Task 25 — Round End Screen + Play Again

- **Files:** `Client/Controllers/RoundEndController.lua`, `RoundService.lua` (`RoundEnded` payload)
- **DoD:** **MVP COMPLETE.** A full round can be played start-to-finish-to-restart with no errors.

---

## 4. What's Explicitly NOT in the First 25

Anything below is post-Task-25 (Week 6+):

- DataStore (Week 7)
- Plushie / second class
- Battery Pistol / second weapon
- Squeaker / second enemy
- Audio + animation polish (Week 6)
- Mobile button polish (Week 6)
- Shop, cosmetics, mastery, quests (Later Expansion)
- Anything Cursed-Toy-related (Later Expansion)

---

## 5. Biggest Risks (carried from §25 of the master)

| Risk                                     | Severity | Mitigation                                                                  |
| ---------------------------------------- | -------- | --------------------------------------------------------------------------- |
| Freeze feels unfair                      | High     | HRP-only delta check, generous tolerance, clear telegraph + sting          |
| Combat feels mushy                       | High     | Weekly tuning passes; keep numbers in `WeaponConfig`                        |
| Mobile performance dips                  | High     | Enforce budgets (see [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §3); profile every Friday |
| Scope creep                              | High     | [`MVP_SCOPE.md`](./MVP_SCOPE.md) is the contract                            |
| Pathfinding stutter                       | Medium   | 0.5 s repath cap; alive cap of 4                                           |
| Hand feels random                        | Medium   | Always picks loudest player; clear telegraph                                |
| Network exploits                         | Medium   | See [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §1+§4                    |
| DataStore wipe on first save (post-MVP)  | High     | Failed-load → no-save flag; `schemaVersion` gate                             |
| Last-minute polish overrun in Week 8     | Medium   | Hard feature freeze on Day 1 of Week 8                                       |

---

## 6. Cross-references

- Strict scope contract → [`MVP_SCOPE.md`](./MVP_SCOPE.md)
- Test plan to run every Friday → [`TESTING_PLAN.md`](./TESTING_PLAN.md)
- File layout each task touches → [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md)
- Mechanics each task implements → [`GAME_DESIGN.md`](./GAME_DESIGN.md)
