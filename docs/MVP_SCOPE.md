# MVP_SCOPE.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §5 + §25.
> This file is the strict scope contract for the **Toybox After Dark** 8-week prototype.
> If a feature is not on the *MVP Must-Have* list below, it does not get built this prototype.

---

## Identity (locked, do not redesign)

- **Title:** Toybox After Dark
- **Genre:** Round-based arena wave survival with a stealth-tension overlay
- **Theme:** Tiny toys at midnight in a giant child's bedroom; soft moonlight, creepy shadows, no gore
- **Signature mechanic:** Sleep Meter → Freeze event → Giant Hand boss
- **Target session length:** 6–8 minute round, 2–4 rounds per sitting
- **Audience:** Roblox 9–16, mobile-first

---

## MVP Must-Have (Weeks 1–5, vertical slice by end of Week 4)

This is the contractual MVP. Every item is required.

| Area              | Item                                                                                |
| ----------------- | ----------------------------------------------------------------------------------- |
| Map               | The Bedroom — single arena, anchored block-out + a few hero meshes                  |
| Player class      | Action Figure (default Roblox R15 rig retextured + scaled)                          |
| Weapon            | Popsicle-Stick Sword — 3-hit melee combo                                            |
| Ability           | Dash — 0.4s tween, 18-stud distance, 3s cooldown                                    |
| Enemy             | Shadow Toy — chase + melee bite                                                     |
| Wave structure    | Waves 1–4 (escalating Shadow Toys) + Wave 5 = Giant Hand boss                       |
| Sleep Meter       | 0–100 server-authoritative noise meter, 4 thresholds (Green/Yellow/Orange/Red)      |
| Freeze            | Red overlay + 4-second hold-still check; movers grabbed by Giant Hand               |
| Giant Hand        | Telegraph → Tween-strike → Recovery; sends grabbed players to Laundry Basket        |
| Laundry Basket    | 10-second tap-to-mash escape; respawn on success                                    |
| Currency          | Batteries — server-authoritative, **round-scoped only** (no DataStore in MVP)       |
| Upgrade pedestals | 3 pedestals × 3 upgrade types (Sharper Stick / Tougher Plastic / Soft Soles)        |
| HUD               | Health bar, Sleep Meter, wave counter, battery counter                              |
| Round end         | Result + wave reached + batteries earned + Loudness Report + Play Again             |
| Multiplayer       | Solo and 2-player co-op via private server (no public matchmaking)                  |
| Networking        | All combat, currency, upgrade, freeze logic server-authoritative                    |
| Debug tooling     | Chat commands gated to UserId allow-list (`/wave`, `/noise`, `/grab`, `/skip`)      |

> Note: §5 of the master blueprint says "2-player co-op" while §6 says "1–4 player". MVP target is **1–4 supported by the architecture, validated up to 2 in playtests** (cheaper to test). See *Contradictions Backlog* in [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md).

---

## Prototype Should-Have (Weeks 7–8 if time)

These are nice-to-haves and ship only if Week 5 MVP is clean:

- Second class: **Plushie** (slow, -50% movement noise)
- Second weapon: **Battery Pistol** (ranged, loud, ammo-limited)
- Second enemy: **Squeaker** (fast; +20 noise burst on death)
- Persistent batteries via DataStore (basic save/load)
- Polished animations on Action Figure (idle, run, attack combo, dash, hit reaction, death)
- Round-end Play-Again auto-queue
- Mobile touch controls fully tuned
- Sound pass: 6–10 essential SFX + ambient bedroom track

---

## Later Expansion (NOT this prototype)

Anything below is pushed past the 8-week window. Mention it in design docs only as a forward-looking note.

- Toy classes: Robot, Jack-in-the-Box, Toy Soldier, Doll, Race Car, Block Creature
- Multiple minigame round types (Don't-Wake-the-Kid red-light/green-light, Battery Hunt, The Vacuum)
- **Cursed Toy social-deduction mode**
- Shop (cosmetic skins, trails, emotes)
- Toy mastery / per-class XP
- Daily and weekly quests
- Additional bedrooms (Playroom, Attic, Daycare, Toy Store)
- Seasonal events
- Gamepasses (VIP Toybox, Loadout Slot, Effects Pack)
- Badges, achievements

---

## Do Not Build Yet

Hard "no" for this project window. Adding any of these requires a written justification.

- Trading or player-to-player economy
- Pets or follower system
- Open-world or multi-bedroom traversal
- Procedural map generation
- Player-built rooms or UGC
- Voice chat features
- Ranked / competitive matchmaking
- Story mode with cutscenes
- **Custom character controllers** — use default Roblox Humanoid
- Anything from the Toolbox without inspection + script-strip

---

## Final Recommendation Summary (from §25 of master)

1. **Direction:** Round-based arena wave-survival + Sleep Meter / Freeze / Giant Hand overlay.
2. **Theme:** Stylized toy horror.
3. **MVP scope:** As above.
4. **Most important systems** (in order of project-ending risk if they fail):
   1. NoiseService + Freeze + Giant Hand (the identity)
   2. Combat + Damage + Hitbox (the core verb)
   3. Round + Wave (the loop)
   4. PlayerStateService (truth-source)
   5. Reward + Upgrade (engagement hook)
5. **Build order:** Strict §23 task list — do not jump ahead.
6. **Feature freeze:** Day 1 of Week 8.

---

## Cross-references

- Player experience and mechanics: [`GAME_DESIGN.md`](./GAME_DESIGN.md)
- 8-week schedule and 25 first tasks: [`ROADMAP.md`](./ROADMAP.md)
- Map: [`MAP_PLAN.md`](./MAP_PLAN.md)
- UI: [`UI_PLAN.md`](./UI_PLAN.md)
- Assets: [`ASSET_LIST.md`](./ASSET_LIST.md)
- Architecture and remotes: [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md), [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md)
- File layout: [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md)
- Tests: [`TESTING_PLAN.md`](./TESTING_PLAN.md)
