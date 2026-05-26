# TESTING_PLAN.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §24.
> Practical testing for a one-or-two-person team. Manual + scripted, no test framework dependency.

---

## 1. Daily Solo Test (5 minutes, end of every day)

Run this every day. If anything breaks, fix it before adding new code.

1. `rojo build`, open in Studio, press Play
2. Verify boot logs — no warnings
3. Spawn at Toybox; walk one lap
4. `/wave 1` → kill all enemies → confirm batteries
5. `/noise 95` → Freeze → stand still → confirm "no grab"
6. `/noise 95` → move → confirm grab → Laundry Basket → escape → respawn
7. `/wave 5` → survive or die → confirm Round End screen → Play Again

---

## 2. Local Server Multiplayer Test (15 minutes, end of every week)

1. Start a 2-player local server in Studio
2. Both players join
3. Both run a clean round end-to-end
4. One player intentionally goes loud → verify their noise gets others Hand-grabbed
5. One player leaves mid-round → round continues
6. Remaining player loses → Round End shows correctly

---

## 3. Movement Tests

- Walk every map area; no fall-out, no sticky corners
- Jump on every cover prop; no infinite-jump glitches
- Dash forward / back / sideways; never clips through a wall; cooldown displays correctly
- Dash during Freeze → rejected, no movement

---

## 4. Combat Tests

- 3-hit combo from front; all hits register
- Swing 1, wait 0.7 s, swing 2 → swing 2 should reset to swing 1 (combo window expired)
- Spam attack at max rate → only ≤ 8/sec register; rest dropped silently
- Swing range edge (5.9 vs 6.1 studs) → 5.9 hits, 6.1 misses
- Swing while a wall is between you and target → misses (or document and add a follow-up task)

---

## 5. Enemy AI Tests

- Spawn 4 Shadow Toys → max 4 alive at once, never 5
- Stand on book stack → enemies path around or queue up below; they don't levitate
- Kill all enemies → wave clears within 1 second
- Stand inside an enemy → bite still resolves at 2 studs

---

## 6. Wave Tests

- All 5 waves run in sequence with the correct enemy counts
- BetweenWaves shows for 15 seconds (or until all players are at the Toybox — later)
- Wave 5 routes to Boss, not BetweenWaves

---

## 7. UI Tests

- HP bar matches `PlayerStateUpdated.hp`
- Battery counter matches server ledger
- Sleep Meter never goes < 0 or > 100
- Freeze overlay shows for full 4 seconds
- Upgrade screen shows correct prices; buying re-checks server-side; insufficient batteries → error toast
- Round End screen shows correct stats; Play Again restarts cleanly
- All UI is readable on a 360 × 640 mobile emulator

---

## 8. Saving Tests (Week 7 onward only)

- Earn 50 batteries → leave → rejoin → 50 batteries restored
- Crash the server (`game:Shutdown()`) → players reconnect, data intact
- Simulate DataStore failure (rename data store key on read) → load defaults; in-session saves blocked; rejoining a working state restores correctly
- Schema migration: write a v1 profile manually, set current version to 2, add a v1→v2 migration, verify load applies it

---

## 9. Performance Tests

- Open `View → Stats → MicroProfiler`. Record a 60-second Wave 4 + Boss session.
- Server step ≤ 10 ms average, ≤ 16 ms p99
- Client framerate ≥ 30 on a mid-tier mobile, ≥ 60 on PC
- Memory after 30 minutes of continuous play ≤ 800 MB; watch for monotonic growth
- RemoteEvent throughput ≤ 30 KB/s/player. If higher, audit `NoiseChanged` cadence.

Performance budgets reference: [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §3.

---

## 10. Exploit Simulation Tests

| Attack vector                                   | Expected behavior                                   |
| ----------------------------------------------- | --------------------------------------------------- |
| `RequestAttack` 100/sec via test client          | Server registers ≤ 8/sec; no errors                  |
| `RequestAttack` from outside hit range           | 0 damage applied, no exception                       |
| `RequestPurchase` with 0 batteries               | Rejected                                             |
| `RequestPurchase` from > 8 studs of pedestal     | Rejected                                             |
| Velocity injection via remote                    | `AssemblyLinearVelocity` bounded; no large displacement |
| `RequestDash` 50/sec                             | Server respects 1-per-3-sec cooldown                 |

Full exploit-prevention rules: [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §4.

---

## 11. Friday Regression Checklist

Run before every weekend.

| Item                                                                | Pass? |
| ------------------------------------------------------------------- | ----- |
| Studio Play boots without warnings                                  |       |
| Player spawns at Toybox                                             |       |
| Combat 3-hit combo lands and resets correctly                       |       |
| Wave 1 → Wave 5 runs cleanly with correct enemy counts              |       |
| Sleep Meter rises and decays correctly                              |       |
| Freeze triggers at 90; held-still players stay; movers grabbed      |       |
| Hand telegraph visible; strike grabs only players inside shadow     |       |
| Laundry Basket escape works                                         |       |
| Boss wave win and lose both end the round correctly                 |       |
| Upgrades cost the right amount, max out at correct level            |       |
| Round End screen accurate; Play Again restarts                      |       |
| Mobile play works at 360 × 640                                      |       |
| Two-player co-op completes a round                                  |       |
| Player leaving mid-round doesn't crash the server                   |       |
| Server step time ≤ 16 ms p99 in a busy wave                         |       |
| No memory growth over 10 minutes idle                                |       |

---

## 12. Debug Commands (for testing only — removed before public release)

Available to allow-listed UserIds via chat:

| Command            | Effect                                     |
| ------------------ | ------------------------------------------ |
| `/wave N`          | Skip to wave N                             |
| `/noise N`         | Set Sleep Meter to N (0–100)                |
| `/grab`            | Force-trigger a Hand strike on you          |
| `/skip`            | Force-end current wave                      |
| `/heal`            | Reset HP to max                             |
| `/give N`          | Give N batteries                            |
| `/spawnshadow`     | Spawn one Shadow Toy at the nearest spawn   |
| `/dump`            | Print current `RoundService` state to log   |

---

## 13. What This Plan Does NOT Cover

- **Automated unit tests** — not in MVP. Add post-launch if a regression rate justifies the upkeep.
- **Load/concurrency testing beyond 4 players** — tested in Week 8 only.
- **Localization tests** — no localization in MVP.
- **Accessibility tests** — basic readability only in MVP.

---

## 14. Cross-references

- What systems each test exercises → [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md)
- Networking and validation rules → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md)
- Per-task DoD that should be regression-tested → [`ROADMAP.md`](./ROADMAP.md), §3
- Scope contract (what's even meant to work) → [`MVP_SCOPE.md`](./MVP_SCOPE.md)
