# UI_PLAN.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §15.
> Every UI screen and element for the Toybox After Dark MVP.

---

## 1. Visual Style

- **Palette**
  - Background: deep navy `#0B1428` to indigo `#1A1F3A`
  - Toybox accent: warm amber `#FFB347`
  - Battery / currency: yellow `#FFE066`
  - Health: green `#5DD96E` (full) → red `#E84545` (low)
  - Sleep Meter: gradient green → yellow → orange → red as it fills
  - Freeze warning: pure red `#FF1F2D` with white text
- **Typography:** Roblox built-in `Gotham` family. Bold for state, regular for body.
- **Tone:** clean, modern, mobile-first. Big readable numbers. Minimal panels overlapping gameplay.

---

## 2. UX Rules (binding)

1. **Sleep Meter is sacred** — never obscured by other UI.
2. **No more than 2 modal screens** in MVP (Upgrade, RoundEnd). Modals pause input but not the game.
3. **Optimistic UI:** all taps/clicks that send remotes update locally immediately. Server confirmation rolls back on rejection.
4. **Mobile-first:** smallest interactable element ≥ 50 px on a 4-inch screen. Test on emulator at 360×640.
5. **No idle animations on critical UI.** Sleep Meter doesn't bob — it lerps once per server tick (5 Hz).

---

## 3. Layout Sketch (single ScreenGui, anchored zones)

```
+------------------------------------------------------------+
|                                                            |
|              [WAVE 3 / 5]    <- top center, big             |
|                                                            |
|   [============ SLEEP METER =============]   <- top, wide   |
|   green                                  red                |
|                                                            |
|                  (gameplay viewport)                       |
|                                                            |
|  HP:  [#######...]                          [BAT] 42       |
|       <- bottom-left                          ^ bottom-right |
|                                                            |
|                              [ATTACK]  [DASH]  <- mobile    |
+------------------------------------------------------------+
```

**During Freeze:** red translucent overlay + centered "FREEZE — DON'T MOVE" + countdown.
**During Hand telegraph:** large red shadow blob on the floor at the strike location, pulsing for 1.5 s.

---

## 4. Element Catalog

| Element                    | Purpose                                            | When shown                                  | Data source                                | Client module                | Listens to                    | Phase  |
| -------------------------- | -------------------------------------------------- | ------------------------------------------- | ------------------------------------------ | ---------------------------- | ----------------------------- | ------ |
| **Health Bar**             | Show current player HP                              | Always during round                         | `PlayerStateUpdated.hp`                    | `HUDController`              | `PlayerStateUpdated`          | MVP    |
| **Sleep Meter**            | Show kid's sleep level — signature UI               | Always during Wave/BetweenWaves/Boss         | `NoiseChanged`                             | `SleepMeterController`       | `NoiseChanged`                | MVP    |
| **Wave Counter**           | "Wave 3 / 5"                                        | During and between waves                     | `WaveStarted` + state                       | `HUDController`              | `WaveStarted`, `WaveCleared`  | MVP    |
| **Battery Counter**        | Round battery total                                 | Always during round                         | `PlayerStateUpdated.roundBatteries`        | `HUDController`              | `PlayerStateUpdated`          | MVP    |
| **Dash Button (mobile)**   | Touch button for dash                                | Mobile only                                  | `PlayerStateUpdated.dashCooldownExpiresAt` | `MobileButtons`              | `PlayerStateUpdated`          | MVP    |
| **Attack Button (mobile)** | Touch button for attack                              | Mobile only                                  | n/a (input)                                | `MobileButtons`              | n/a                           | MVP    |
| **Interact Prompt**        | "[E] Buy Sharper Stick — 5"                         | Within 8 studs of pedestal during BetweenWaves | distance + state + `UpgradeConfig`        | `UpgradeUIController`        | proximity tick + state         | MVP    |
| **Upgrade Screen**         | Choose 1 of 3 upgrade options                        | Pressing E at a pedestal in BetweenWaves    | `UpgradeConfig` + player state             | `UpgradeUIController`        | `PurchaseResult`              | MVP    |
| **Freeze Overlay**         | Full-screen red flash + "FREEZE" text + audio sting | `FreezeStarted`                              | server                                      | `FreezeController`           | `FreezeStarted`, `FreezeEnded` | MVP    |
| **Wave Banner**            | Big "WAVE 3 — START" / "WAVE 3 CLEAR"               | Wave start + wave clear (1.2 s each)         | server                                      | `HUDController`              | `WaveStarted`, `WaveCleared`  | MVP    |
| **Hand Telegraph**         | Red shadow on floor where the hand will strike      | `HandTelegraph`                              | server                                      | `ClientFXService`            | `HandTelegraph`               | MVP    |
| **Punish Mini-UI**         | Big tap-to-mash button + escape progress bar        | While in Laundry Basket                      | local progress + server `PunishProgress`   | `PunishUIController`         | `PunishProgress`              | MVP    |
| **Round End Screen**       | Win/Lose + Loudness Report + Play Again             | `RoundEnded`                                 | server                                      | `RoundEndController`         | `RoundEnded`                  | MVP    |
| **Loading Screen**         | First-frame loading splash                           | On join, until first `PlayerStateUpdated`   | n/a                                         | `LoadingScreen.client`        | none                          | MVP    |
| **Debug Overlay**          | F9: noise, FPS, server tick                          | Always for allow-listed UserIds              | local + server tick remote                 | `Bootstrap.client`           | local                          | MVP    |
| **Settings Screen**        | Music/SFX volume, screen shake toggle               | Pause menu                                   | `profile.settings`                          | (later)                       | (later)                        | Should |
| **Tutorial Prompts**       | First-time-user hints                                | Only when `firstTimeUser == true`           | profile                                     | (later)                       | first-round events             | Should |
| **Shop Screen**            | Cosmetics                                            | Hub                                          | (later)                                     | (later)                       | (later)                        | Later  |

---

## 5. Modal Behavior

| Modal               | Pauses input? | Pauses game? | Dismiss                                  |
| ------------------- | ------------- | ------------ | ---------------------------------------- |
| Freeze Overlay      | No (movement only matters server-side) | No  | Auto, after `FreezeEnded`                 |
| Upgrade Screen      | Yes (input outside the modal blocked)   | No  | Buy a card, press Esc, or BetweenWaves ends |
| Punish Mini-UI      | Yes            | No           | Mash to escape, or auto-respawn after 10 s |
| Round End Screen    | Yes            | No (RoundEnd phase is the "game") | Click Play Again or auto-return after 8 s |

---

## 6. Mobile Considerations

- Attack and Dash are large circular buttons in the bottom-right (96 px each)
- Joystick uses Roblox's default mobile thumbstick (no custom controller)
- All HUD text scales by ScreenSize; HP and Battery counters stay readable on a 4-inch phone
- Verify on a 360 × 640 emulator (Studio's mobile emulator) every Friday — see [`TESTING_PLAN.md`](./TESTING_PLAN.md)

---

## 7. UI Construction

- Build templates in `assets/ui/UITemplates.rbxmx` (one ScreenGui with template Frames inside)
- Sync into `ReplicatedStorage.Assets.UITemplates` via Rojo
- `Client/UI/UIBuilder.lua` clones templates into the player's `MainUI` ScreenGui at runtime
- Each UI controller in `Client/Controllers/` owns one element only

This isolates art changes from logic — re-skinning never touches Lua.

---

## 8. Cross-references

- What the UI is reacting to → [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md), §2.7 UI Update Flow
- Remote payloads the UI listens to → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md), §1
- UI assets to produce → [`ASSET_LIST.md`](./ASSET_LIST.md)
- Where UI files live → [`FILE_STRUCTURE.md`](./FILE_STRUCTURE.md)
