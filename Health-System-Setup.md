# Health System Setup

> **No coding required.** This guide walks you through giving your players health, hitboxes, teams, death handling, and a health bar UI using `HealthSystem.prefab`.

For developer-level detail on the scripts mentioned here, see [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health) and [Script Reference: Death Handlers](Script-Reference-Death-Handlers).

---

## Step 1 — Drag in the prefab

Find `Prefabs/HealthSystem.prefab` and drag one copy into your scene **per player slot** (or however your world spawns player-tracking objects — this depends on your world's player-object system). Its hierarchy looks like this:

```
HealthSystem                        ← UCS_PlayerHealthObjectBase lives here
  ├── SimpleDeathHandler             ← a death handler component (Teleport/Ragdoll/Station)
  ├── LOD 0 (pill)                   ← lowest-detail hitbox tier
  │     └── Pill Hitbox              ← UCS_PlayerHitbox + collider, scaled by Pill ScalePoint
  ├── PlayerHealthObject              ← (grouping object)
  ├── DesktopHeadTracker              ← head-tracked desktop health bar anchor
  │     └── DesktopHealthbarBackground / Canvas / Image
  ├── WristTracker / WristPoint       ← wrist-tracked VR health bar anchor
  │     └── VRHealthbarBackground / Canvas (1) / Image
  └── HealthBarSystem                 ← UCS_HealthBarsManager, ties the two bars together
```

> **LOD 0 (pill) is currently the only tier that's implemented.** The `UCS_PlayerHealthObjectBase` script has fields for LOD 1 (segmented) and LOD 2 (articulated) hitbox sets, and `UCS_HitboxUpdater` already knows how to switch between tiers, but no LOD 1/2 hitbox sets are built or shipped yet — the shipped prefab only wires up LOD 0. Those higher-detail tiers are planned for a future update; for now, leave Max LOD at 0 and don't expect LOD 1/2 to do anything even if you assign fields there.

> **You only need one `HealthSystem` object per player — not one per gun, per world region, etc.** Hitboxes are assigned through VRChat's built-in player object system: your world's player-object manager instantiates one `HealthSystem` (or whatever object it lives on) per player automatically, and that instance permanently belongs to (is network-owned by) the player it was created for. There's no need to hand-place multiple hitbox setups or duplicate this prefab per gun/room — one per player slot is the whole system.

---

## Step 2 — Hook up UCS_PlayerHealthObjectBase

Select the root `HealthSystem` object. This is where `UCS_PlayerHealthObjectBase` lives — it tracks a player's health, drives hitbox LOD switching, and reports to the local health bar and death handler.

| Field | What it does |
|---|---|
| Max Health | Health pool for this player (default 100) |
| Sync Interval Seconds | How often health changes are networked to other clients (throttled — see below) |
| Respawn Delay Seconds | Time after death before health is restored |
| Hitbox Updater | Drag in the shared `UCS_HitboxUpdater` for your scene (tracks bone positions and LOD switching for all players) |
| Local Health Bar | Drag in this object's `UCS_HealthBarsManager` (the `HealthBarSystem` child) |
| Death Handler | Drag in the death handler you want this player to use (see Step 4) |
| lod0Root / lod0Hitboxes | The LOD 0 root GameObject and its `UCS_PlayerHitbox` array |
| lod1Root / lod1Hitboxes | LOD 1 root/hitboxes (if built) |
| lod2Root / lod2Hitboxes | LOD 2 root/hitboxes (if built) |
| Max LOD | The highest detail level this player object is allowed to use |

### Understanding hitbox LOD levels

UCS can track a player's hittable area at three levels of detail, switched automatically by distance/relevance through `UCS_HitboxUpdater`:

- **LOD 0 — Pill**: a single capsule collider roughly matching the whole body. Cheapest, least precise — good for distant or numerous players. **This is the only tier implemented today.**
- **LOD 1 — Segmented Pill**: a handful of capsules/boxes (e.g. torso box, leg box) — a middle ground. *Planned, not yet built.*
- **LOD 2 — Articulated**: individual hitboxes tracking real bones (head, chest, each limb) for precise, per-limb hit detection — most expensive, most precise. *Planned, not yet built.*

Higher LOD = more colliders actively checked = more precise hit detection but more performance cost. `UCS_HitboxUpdater` is what decides which LOD is active for each tracked player and subscribes/unsubscribes the right hitbox set — the switching logic is already in place and ready for LOD 1/2 content once it's added in a future update.

### Teams and friendly fire

Each `UCS_PlayerHitbox` has a team ID, propagated from its parent. By default, **friendly fire is off**: `UCS_PlayerHealthObjectBase.ApplyDamage` ignores damage where the attacker's team ID matches the defender's team ID (unless both are the "no team" value of `-1`, in which case damage always applies). There's no exposed toggle for friendly fire in the Inspector today — it's a private field defaulting to `false` in the current source, so treat friendly-fire-on as a code-level change if you need it.

Set team IDs by calling `SetTeamID(int)` on the relevant `UCS_PlayerHitbox` (or its parent object) from your own team-assignment logic — this isn't wired to a UI in the base package.

---

## Step 3 — Health bar UI

`UCS_HealthBarsManager` (on `HealthBarSystem`) automatically shows the right bar based on whether the local player is in VR:

- **Desktop** — a screen-space health bar anchored to the camera via `UCS_HeadTracker`, which follows the local player's head/screen camera every frame.
- **VR** — a wrist-mounted health bar anchored via `UCS_WristTracker`, which follows the lower-arm/hand bones and orients itself to sit naturally on the wrist, scaling with avatar size.

Both bars share the same fill color logic: green above 66% health, yellow above 33%, red below that (colors are configurable fields on `UCS_HealthBarsManager`). You generally don't need to touch this beyond making sure the Local Health Bar field on `UCS_PlayerHealthObjectBase` points at it.

---

## Step 4 — Choose a death handler

Attach one death handler component alongside `UCS_PlayerHealthObjectBase` and assign it to the **Death Handler** field. Three are included:

| Handler | What happens on death | Recommended? |
|---|---|---|
| **UCS_TeleportDeathHandler** | Teleports the player to a "death box" transform (e.g. below the map) for a few seconds, then teleports them to a respawn point. Simple, reliable, no VRChat combat API dependency. | **Yes — use this one.** |
| **UCS_LegacyRagdollDeathHandler** | Uses VRChat's built-in legacy Combat API (`CombatSetup`, `CombatSetRespawn`, `CombatSetCurrentHitpoints`) to trigger the platform's native ragdoll-and-respawn behaviour. | **No — avoid.** VRChat's legacy Combat System is old, poorly maintained, and unreliable in practice (inconsistent ragdoll behaviour, the stuck-vignette issue this handler has to work around, etc). It's included for completeness but isn't recommended for a world you actually want to ship. |
| **UCS_StationDeathHandler** | Intended to force the player into a proper death animation/pose by way of a VRChat Station (so their avatar visibly "dies" instead of just vanishing/teleporting), similar to how a sit/seat station takes over the player's pose. | **No — currently an empty, unimplemented stub.** The station-based death animation logic hasn't been written yet. Don't select it expecting any behaviour today. |

**Practical recommendation: use `UCS_TeleportDeathHandler`.** It's the only one of the three that reliably does what you'd expect out of the box.

> **This step is required — don't skip it.** Without a respawn point assigned, a dead player has nowhere to go (teleported into the void, or respawned at the origin).

Both real handlers read respawn points from a `validRespawnTransforms` array. In the Inspector:

1. Select the death handler component (on the `HealthSystem` object, or wherever you attached it).
2. Set the **Valid Respawn Transforms** array size to however many spawn points you want to use.
3. Drag one or more empty Transforms/GameObjects from your scene (positioned where you want players to respawn) into that array.
4. Leave **Pick Random Respawn** off to always use **Specific Respawn Index** (default `0`, the first entry), or turn it on to pick randomly among all entries each time.

You can also set this at runtime from your own scripts via `SetRespawnTransform(Transform)` (overrides the array entirely) or `SetRandomRespawn(bool)` — see [Script Reference: Death Handlers](Script-Reference-Death-Handlers) for details.

---

## Step 5 — Hit effects (HitSparkPoolExample)

`Prefabs/HitSparkPoolExample.prefab` is a working example of a `UCS_HitEffectsPool` (hierarchy: `HitSparkPoolExample` → `Hitspark` → `Spark`). It's a self-contained object pool: drag your hit-effect prefab (e.g. a spark particle system) onto its `Prefab` field, set an `Initial Pool Size`, and drop the whole pool GameObject into a gun's **Hit Effect Pool** or **Bullet Spark Pool** field (see [Gun Setup](Gun-Setup)). The pool grows automatically if every instance is in use when a new effect is requested — you don't need to size it for the worst case.

---

## Next steps

- [Gun Setup](Gun-Setup) — arm your players.
- [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health) — full technical detail on the LOD system, team IDs, and the health sync flow.
- [Script Reference: Death Handlers](Script-Reference-Death-Handlers)
