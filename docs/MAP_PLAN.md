# MAP_PLAN.md

> **Master source:** [`../PROJECT_BLUEPRINT.md`](../PROJECT_BLUEPRINT.md), §7.
> The single arena for the Toybox After Dark MVP: **The Bedroom**.

---

## 1. The Bedroom — One Arena, Built Manually

- **Theme:** A child's messy bedroom at midnight, viewed from a 4-inch-tall toy. Soft blue moonlight from one window, warm orange glow from a nightlight.
- **Visual style:** Stylized low-poly. Roblox materials (Plastic, Fabric, Wood) doing most of the work. Anchored — no physics piles.
- **Size:** ~400 × 400 studs of *playable area*. The "ceiling" of the room is invisible (skybox-only) for performance.
- **Verticality:** Light. One raised platform (book stack ~12 studs up). No multi-floor verticality in MVP.

### Performance limits for the whole map

| Resource                    | Cap                                     |
| --------------------------- | --------------------------------------- |
| Total parts                 | < 3,500                                  |
| Unique mesh assets          | < 25                                     |
| Dynamic lights              | 3 (window, nightlight, toybox glow)     |
| PointLights/SpotLights total | ≤ 6 at any time                          |
| Real-time shadows on small props | Off                                  |
| StreamingEnabled            | ON, MinRadius 128, TargetRadius 384     |

---

## 2. Top-down ASCII layout

```
+-------------------------------------------------------------+
|                       NORTH WALL                            |
|   +---------+         +-----------+        +------------+   |
|   | CLOSET  |         |    BED    |        |  BOOKSHELF |   |
|   | (spawn) |         | (Hand at  |        |   (cover)  |   |
|   |  zone)  |         |  rest)    |        +------------+   |
|   +----+----+         +-----+-----+                         |
|        |                    |                               |
|     (path)            (under-bed                            |
|                        spawn zone)                          |
|                                                             |
|           +-------------------+                             |
|           |    BOOK STACK     |  <- elevated cover          |
|           |   (high ground)   |                             |
|           +-------------------+                             |
|                                                             |
| W                  +-----------+                          E |
| I                  |  TOYBOX   |   <- player spawn         |
| N    [Pedestal A]  |  + 3      |   [Pedestal B]            |
| D                  | upgrade   |                            |
| O                  | pedestals |                            |
| W                  +-----------+   [Pedestal C]              |
|                                                             |
|              (open carpet — main combat)                    |
|                                                             |
|   +----------+      +------------+       +-------------+    |
|   |  DESK    |      |  TOY PILE  |       |  TOY CHEST  |    |
|   | (under = |      |  (cover    |       |  (enemy     |    |
|   |  tight   |      |   maze)    |       |   spawn)    |    |
|   |  hall)   |      +------------+       +-------------+    |
|   +----------+                                              |
|                       SOUTH WALL                            |
|                  (Laundry Basket portal)                    |
+-------------------------------------------------------------+
```

---

## 3. Areas

| Area                        | Role                                                                            |
| --------------------------- | ------------------------------------------------------------------------------- |
| **The Toybox** (center-west) | Player spawn. 4-stud safety radius (grace period — disabled during waves)        |
| **The Carpet**              | Main combat area, open battlefield                                               |
| **The Toy Pile**            | Multi-level cover area, prevents pure dogpiling                                  |
| **Under-Desk**              | Tight chokepoint enemies must funnel through                                     |
| **Book Stack**              | Elevated cover, ~12 studs up; one-way (jump down to descend)                    |
| **Bed**                     | North wall — Giant Hand's "rest position" sits above it; under-bed is non-walkable |
| **Closet**                  | North enemy spawn zone                                                           |
| **Toy Chest**               | East enemy spawn zone                                                            |
| **Under the Bed**           | South enemy spawn zone                                                           |
| **Three Upgrade Pedestals** | Triangle around the Toybox; visible from spawn                                   |
| **Laundry Basket portal**   | South wall — destination for Hand-grabbed players (Punish loop)                  |
| **Window**                  | West wall, blue moonlight light source                                           |
| **Nightlight**              | Color-changing PointLight; turns red during Freeze                               |

### Boundaries

- The bed, walls, and closet form the perimeter
- Closed-off areas use giant invisible walls
- The space *under* the bed is reserved as the Giant Hand's rest position — non-walkable

---

## 4. Manual vs Scripted Construction

| Element                            | How it's made                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| Bedroom geometry (walls, floor)    | **Manually** in Studio. Anchored Parts, basic materials.                     |
| Furniture (bed, desk, shelf)       | **Manually** in Studio from a small kit of MeshParts.                        |
| Enemy spawn zones                  | Manual placeholder Parts, **tagged** `EnemySpawn` via CollectionService.     |
| Player spawn (Toybox)              | Manual Part **tagged** `PlayerSpawn`.                                        |
| Upgrade pedestals                  | Manual Models **tagged** `UpgradePedestal`. ProximityPrompts attached.       |
| Wave logic, enemy spawning         | **Scripted** server-side; reads tagged spawn zones at runtime.               |
| Sleep Meter                        | **Scripted** server-side state, replicated via RemoteEvent.                  |
| Giant Hand                         | **Scripted** server-side, Tween-based. Visual model in `ServerStorage`.      |
| Lighting baseline (sky, ambient)   | **Manual** in `Lighting`. ColorCorrection Effect tweened by `ClientFXService`. |
| Nightlight color (Freeze)          | Scripted Tween from green → red on Freeze.                                   |

---

## 5. CollectionService Tags Used by the Map

| Tag                | Object Type     | Used By                        |
| ------------------ | --------------- | ------------------------------ |
| `PlayerSpawn`      | Part            | `RoundService.SpawnPlayers`    |
| `EnemySpawn`       | Part            | `WaveService`                  |
| `UpgradePedestal`  | Model           | `UpgradeService`               |
| `LaundryBasket`    | Part            | `PunishService`                |
| `NoiseProp`        | Part            | `NoiseService` (later)         |
| `NightlightLight`  | PointLight      | `ClientFXService`              |
| `HandRestPoint`    | Attachment      | `HandService`                  |
| `HandTargetPoint`  | Attachment      | `HandService`                  |

---

## 6. Construction Rules

### Simple Parts (use these)

Walls, floor, ceiling, toybox, book stack, blocks, ramp colliders, pedestals.

### Meshes (a few hero pieces)

Bed (one mesh), desk (one mesh), teddy bear, plushie pile decor, the player toy character.

### Avoid

- **Mesh collision on decorative meshes** — always use a simple invisible Part collider, or `CollisionFidelity = Box`
- Unanchored decorations (Lego piles, toy car piles)
- Free-model imports without inspecting + script-stripping
- Decals on every face of every part
- More than 2 ImageLabels stacked with transparency

### Reusable map pieces (build once, place many)

`BlockBig`, `BlockMed`, `BookProp`, `LegoBrick`, `BatteryProp`, `TeddyDecorBig`, `TeddyDecorSmall`. Stored as templates in `ServerStorage/MapPieces`.

---

## 7. Lighting

- **Baseline (manual):** Ambient `(60,60,80)`, Brightness 1, ClockTime 0, FogEnd 800
- **Window light:** one PointLight (blue tint)
- **Toybox glow:** one PointLight (warm amber)
- **Nightlight:** one PointLight, color-tweened (green → red on Freeze)
- **ColorCorrection:** one Effect under `Lighting`, tweened by `ClientFXService` for round-state moods

---

## 8. Asset Summary for the Map

(Full list with priorities is in [`ASSET_LIST.md`](./ASSET_LIST.md))

- ~10 furniture / prop meshes (bed, desk, closet, toybox, bookshelf, book stack, lego pile, teddy bear, etc.)
- 1 player toy model
- 1 enemy model (Shadow Toy)
- 1 boss prop (Giant Hand)
- 1 ambient music loop
- ~15 SFX
- ~12 UI icons

---

## 9. Map Building Order (for Week 2)

1. Floor + 4 walls + invisible boundary walls
2. Bed (oversized cube as block-out, mesh later)
3. Desk + Closet + Bookshelf (cubes for now)
4. Toybox + 3 Upgrade Pedestals (placeholder Parts + ProximityPrompts)
5. Book Stack (3 stacked cubes)
6. Three EnemySpawn-tagged Parts (Under-Bed, Closet, Toy Chest)
7. LaundryBasket Part on the south wall
8. Window light + Nightlight
9. Save/export as `assets/map/Bedroom.rbxm`

After Week 2, no further geometry edits without a tasked sprint item — the map is a **block-out target through Week 5**, then receives art polish in Week 6.

---

## 10. Cross-references

- The 8-week schedule that times the map → [`ROADMAP.md`](./ROADMAP.md)
- What gameplay this map has to support → [`GAME_DESIGN.md`](./GAME_DESIGN.md)
- Performance budgets → [`TECHNICAL_DESIGN.md`](./TECHNICAL_DESIGN.md)
- Asset specs → [`ASSET_LIST.md`](./ASSET_LIST.md)
