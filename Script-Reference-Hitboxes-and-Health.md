# Script Reference: Hitboxes and Health

> For developers extending the system. This page documents `UCS_Hitbox`, `UCS_PlayerHitbox`, `UCS_PlayerHealthObjectBase`, `UCS_HitboxUpdater`, and the health bar UI trackers. Most of this is new since the older in-repo docs, which only described a single-argument `HitEvent(int damage)` override pattern — the real system is a richer team/player/damage-type-aware health pipeline. See [Health System Setup](Health-System-Setup) for the lay-user setup flow.

---

## Class Hierarchy

```
UdonSharpBehaviour
  └── UCS_Hitbox                    (abstract-ish base — override HitEvent for damage)
        └── UCS_PlayerHitbox        (player-specific: team filtering, forwards to health object)

UdonSharpBehaviour
  ├── UCS_PlayerHealthObjectBase    (health, LOD hitbox sets, death handoff, synced/shadow health)
  ├── UCS_HitboxUpdater             (per-frame bone tracking + avatar-scale sizing + LOD subscription, shared across all players)
  ├── UCS_HealthBarsManager         (desktop/VR health bar fill + color, shown per local player)
  ├── UCS_HeadTracker                (screen-camera/head-tracked anchor for the desktop bar)
  └── UCS_WristTracker               (lower-arm/hand-tracked anchor for the VR wrist bar)
```

---

## DamageType Enum

Defined in `UCS_Hitbox.cs`:

```csharp
public enum DamageType
{
    Bullet,
    explosion,
    melee,
    other
}
```

> Note the inconsistent casing in the current source (`Bullet` is capitalized; `explosion`, `melee`, `other` are not) — this is a quirk of the shipped enum, not a documentation typo. `UCS_BaseGun.BulletRaycast` always passes `(int)DamageType.Bullet` for hitscan damage.

---

## HitboxTrackingType Enum

Defined in `UCS_PlayerHitbox.cs`. Values `0`–`18` map directly to `UnityEngine.HumanBodyBones` indices and are used by `UCS_HitboxUpdater` to position a hitbox at that bone every frame. Values `100`+ are synthetic (non-bone) tracking modes:

| Value | Meaning |
|---|---|
| `None = -1` | No tracking |
| `Hips = 0` … `RightHand = 18` | Direct `HumanBodyBones` mapping (Hips, LeftUpperLeg, RightUpperLeg, LeftLowerLeg, RightLowerLeg, LeftFoot, RightFoot, Spine, Chest, Neck, Head, LeftShoulder, RightShoulder, LeftUpperArm, RightUpperArm, LeftLowerArm, RightLowerArm, LeftHand, RightHand) |
| `TorsoBox = 100` | Synthetic box spanning Hips→Neck, oriented along that axis |
| `LegBox = 101` | Synthetic box spanning Hips→(midpoint of both feet), oriented along that axis |
| `FullBodyPill = 102` | Single capsule following the player's root position, sized from shoulder/arm span and head proportion |

`UCS_PlayerHitbox.targetBone` (also a `HitboxTrackingType`) is used alongside `trackingBone` for hitboxes that stretch **between** two bones (e.g. a forearm capsule between elbow and wrist) — `UCS_HitboxUpdater` sizes the hitbox's Y scale to the distance between `trackingBone` and `targetBone`.

---

## HitboxLODLevel Enum

Defined in `UCS_PlayerHealthObjectBase.cs`:

| Value | Meaning |
|---|---|
| `Pill = 0` | Single full-body capsule — cheapest, least precise. **The only tier actually built/shipped today.** |
| `SegmentedPill = 1` | A handful of boxes/capsules (torso, legs, etc.) — middle ground. *Planned; the enum value and switching logic exist, but no LOD 1 hitbox content ships yet.* |
| `Articulated = 2` | Per-bone hitboxes (head, chest, each limb) — most expensive, most precise. *Planned; not yet built.* |

Higher LOD = more active colliders per player = more precise hit detection at higher performance cost. `UCS_PlayerHealthObjectBase.maxLOD` caps how detailed a given player object is allowed to get; `UCS_HitboxUpdater` decides the active LOD per tracked player and calls `SwitchPlayerLOD`. The LOD 1/Segmented and LOD 2/Articulated switching machinery is fully implemented and ready — it's only the actual hitbox prefab content for those tiers that's outstanding, so a future update can add them without further engine-level work.

---

## Script Reference

### UCS_Hitbox

**File**: `Runtime/Scripts/Hitboxs/UCS_Hitbox.cs`

Base class for damage receivers. Attach (or, more commonly, subclass) for anything that should react to being hit by a gun's raycast.

| Field | Type | Description |
|---|---|---|
| `hitboxes` | Collider[] | Colliders toggled as a group by `EnableHitboxes()`/`DisableHitboxes()` |

| Method | Description |
|---|---|
| `HitEvent(int damage, int BlamedPlayerID, int attackerTeamID, int damageType)` | Virtual, empty by default. Called by `UCS_BaseGun.BulletRaycast` when a raycast hits a collider owning this component. **This is the corrected signature** — older docs listed `HitEvent(int damage)`, which is stale. `damageType` is a `DamageType` enum value cast to `int`. |
| `EnableHitboxes()` / `DisableHitboxes()` | Enable/disable every collider in `hitboxes`. |

---

### UCS_PlayerHitbox

**File**: `Runtime/Scripts/Hitboxs/UCS_PlayerHitbox.cs` | **Inherits**: `UCS_Hitbox` | **Sync**: `Manual`

The concrete hitbox used by the player health system. Represents one collider/tracking-bone pairing (e.g. "head hitbox tracking the Head bone") and forwards valid hits to a shared `UCS_PlayerHealthObjectBase`.

| Field | Type | Description |
|---|---|---|
| `healthObject` | UCS_PlayerHealthObjectBase | The health object this hitbox reports damage to |
| `DamageMultiplier` | int | Multiplies incoming damage before forwarding (e.g. for headshot multipliers) |
| `teamID` | int (hidden) | This hitbox's team; propagated from the parent via `SetTeamID`/`PropagateTeamIDToAttachedHitboxes` |
| `trackingBone` | HitboxTrackingType | Which bone/synthetic mode this hitbox's `scalePoint` follows |
| `targetBone` | HitboxTrackingType | Second bone for two-bone-span hitboxes (see above); `None` if not applicable |
| `scalePoint` | Transform | The transform actually moved/scaled by `UCS_HitboxUpdater` (may differ from this GameObject's own transform) |

| Method | Description |
|---|---|
| `SetTrackedPlayer(VRCPlayerApi)` / `GetTrackedPlayer()` | Which player this hitbox instance currently represents. |
| `SetTeamID(int)` / `GetTeamID()` | Team assignment; setting it also propagates to sibling hitboxes found in `hitboxes`. |
| `HitEvent(damage, BlamedPlayerID, attackerTeamID, damageType)` | Override. Ignores the hit unless the **local player** is the one being blamed for owning this hitbox's tracked player (`localPlayer.playerId == BlamedPlayerID`) — i.e. each client only processes hits against itself. Also ignores same-team hits via `ShouldApplyHitFromTeam`. Applies `DamageMultiplier`, then calls `healthObject.SendCustomNetworkEvent(All, "ApplyDamage", damage, BlamedPlayerID, attackerTeamID, damageType)`. |

> Note: despite the parameter name `BlamedPlayerID`, this is actually checked as "does this hitbox belong to me" — the local-player gate ensures damage processing is client-authoritative per victim, then gets broadcast via network event so `ApplyDamage` runs identically everywhere.

---

### UCS_PlayerHealthObjectBase

**File**: `Runtime/Scripts/Hitboxs/UCS_PlayerHealthObjectBase.cs` | **Sync**: `Manual`

Owns a player's health, hitbox LOD sets, and hooks into a death handler. One instance per tracked player slot.

> **Why only one instance per player is needed:** hitbox assignment rides on VRChat's built-in player object system. Whatever object `UCS_PlayerHealthObjectBase` lives on is instantiated once automatically per player by that system, and the instantiated copy is permanently network-owned by the player it was created for — there's no scenario where a player needs (or should have) more than one hitbox/health setup simultaneously, and no need to manually spawn or duplicate this per gun, per room, or per encounter.

| Field | Type | Description |
|---|---|---|
| `health` | float (synced) | Authoritative networked health |
| `maxHealth` | float | Health pool ceiling (default 100) |
| `syncIntervalSeconds` | float | Minimum time between `RequestSerialization()` calls (throttling — see below) |
| `respawnDelaySeconds` | float | Time after death before health auto-restores |
| `_hitboxUpdater` | UCS_HitboxUpdater | Shared updater this object registers/unregisters with |
| `_localHealthBar` | UCS_HealthBarsManager | Health bar to push local-player updates to |
| `_deathHandler` | UCS_DeathHandlerBase | Death handler invoked when health reaches 0 |
| `lod0Root` / `lod0Hitboxes` | GameObject / UCS_PlayerHitbox[] | LOD 0 (Pill) tier |
| `lod1Root` / `lod1Hitboxes` | GameObject / UCS_PlayerHitbox[] | LOD 1 (Segmented Pill) tier |
| `lod2Root` / `lod2Hitboxes` | GameObject / UCS_PlayerHitbox[] | LOD 2 (Articulated) tier |
| `maxLOD` | HitboxLODLevel | Highest LOD this object is allowed to switch to |

| Method | Description |
|---|---|
| `GetShadowHealth()` / `GetSyncedHealth()` | See "Shadow health vs. synced health" below. |
| `SetTrackedPlayer(VRCPlayerApi)` | Assigns which player this object represents; propagates to all LOD hitbox arrays and registers/unregisters with `_hitboxUpdater`. |
| `GetLODRoot(level)` / `GetLODHitboxes(level)` | Accessors by numeric LOD level (0/1/2). |
| `SetHitboxesActive(bool)` / `AreHitboxesActive()` | Globally enable/disable this player's active-LOD hitbox root (e.g. to make a player briefly invulnerable/untargetable). |
| `ApplyDamage(int damage, int BlamedPlayerID, int TeamID, int damageType)` | `[NetworkCallable]`. Applies friendly-fire gating (same non-`-1` team ⇒ ignored unless friendly fire is enabled), updates `shadowHealth` immediately on every client, and — **only on the owner** — updates the authoritative `health`, checks for death, and queues a sync. |
| `RespawnRestoreHealth()` | Owner-only. Resets both `health` and `shadowHealth` to `maxHealth`, clears the death-handled flag, and queues a sync. Scheduled automatically `respawnDelaySeconds` after death. |
| `QueueHealthSync()` / `FlushHealthSync()` | Throttled sync — see below. |

#### Shadow health vs. synced health

`shadowHealth` is a **local, immediate** float every client computes for itself as soon as it processes a damage event (or on deserialization) — it's what drives the local health bar UI instantly, without waiting on network round-trips. `health` is the **authoritative synced** value, only ever mutated on the owning client, and only pushed to the network at most once per `syncIntervalSeconds` via the dirty-flag/throttle pair `QueueHealthSync()`/`FlushHealthSync()`:

```
ApplyDamage() [runs on every client via NetworkCallable broadcast]
  → shadowHealth -= damage   (every client, immediately, drives UI)
  → if owner: health -= damage; check death; healthDirty = true; QueueHealthSync()

QueueHealthSync()
  → if owner and not already queued: schedule FlushHealthSync after syncIntervalSeconds

FlushHealthSync()
  → if owner and healthDirty: RequestSerialization()   (actually pushes `health` to other clients)
```

This means all clients see damage feedback (numbers/bar movement) instantly via the network-called `ApplyDamage`, while the actual `[UdonSynced] health` variable — which is what late-joiners and reconnecting clients pick up — is only serialized at a throttled rate to avoid spamming sync traffic on rapid-fire weapons.

---

### UCS_HitboxUpdater

**File**: `Runtime/Scripts/Hitboxs/UCS_HitboxUpdater.cs` | **Sync**: `NoVariableSync`

Single shared component (one per scene) that drives all players' hitbox positions and handles LOD switching. Uses fixed-size arrays (`maxHitboxCapacity`, `maxPlayerCapacity`) sized up front rather than dynamic lists, for Udon performance reasons.

| Field | Type | Description |
|---|---|---|
| `maxHitboxCapacity` | int | Max simultaneously-active hitboxes across all players (default 800) |
| `maxPlayerCapacity` | int | Max tracked players (default 80) |

| Method | Description |
|---|---|
| `PostLateUpdate()` (VRC callback) | For every currently active (subscribed) hitbox, repositions its `scalePoint`/transform based on `trackingBone` — direct bone position for 0–18, or the `TorsoBox`/`LegBox`/`FullBodyPill` synthetic logic for 100+. Runs after avatar bones update each frame. |
| `RegisterPlayer(GameObject)` / `UnregisterPlayer(GameObject)` | Adds/removes a `UCS_PlayerHealthObjectBase` from tracking; register starts it at LOD 0. |
| `SwitchPlayerLOD(healthObj, newLOD)` | Unsubscribes the old LOD's hitboxes (and deactivates its root), subscribes the new LOD's hitboxes (and activates its root). |
| `SetPlayerHitboxesActive(healthObj, active)` | Subscribes/unsubscribes the current LOD's hitboxes without changing LOD. |
| `OnAvatarEyeHeightChanged(player, prevEyeHeight)` (VRC callback) | Queues that player for a delayed resize pass (one frame's delay lets avatar bones settle) which recomputes hitbox scale (`ApplySizingForPlayer`/`ApplySizingToTier`) for `FullBodyPill`, `TorsoBox`, `LegBox`, and two-bone-span hitboxes based on the new eye height and live bone measurements (shoulder/upper-arm span, head-to-neck proportion, etc). |

Only hitboxes belonging to the *currently active LOD* for each player are in the per-frame position-update set — this is the actual performance-saving mechanism behind the LOD system (inactive-LOD hitboxes aren't repositioned or collider-checked).

---

### UCS_HealthBarsManager

**File**: `Runtime/Scripts/Hitboxs/healthUI/UCS_HealthBarsManager.cs` | **Sync**: `None`

Drives the fill amount and color of the local player's health bar, and shows/hides the desktop vs. VR bar based on `Networking.LocalPlayer.IsUserInVR()`.

| Field | Type | Description |
|---|---|---|
| `desktopHealthSystem` / `vrHealthSystem` | GameObject | Root objects shown/hidden based on VR state |
| `desktopHealthFill` / `vrHealthFill` | Image | The fillable UI images |
| `highHealthColor` / `mediumHealthColor` / `lowHealthColor` | Color | Thresholds at >66%, >33%, and ≤33% health |

| Method | Description |
|---|---|
| `PushHealthUpdate(currentHealth, maxHealth)` | Called by `UCS_PlayerHealthObjectBase.PushLocalHealthBarUpdate()` (owner + local player only) whenever `shadowHealth` changes. Recomputes fill percent and color for both bars and refreshes visibility. |

---

### UCS_HeadTracker

**File**: `Runtime/Scripts/Hitboxs/healthUI/UCS_HeadTracker.cs` | **Sync**: `None`

Anchors the desktop health bar to the local player's viewpoint every `PostLateUpdate()` — uses the active screen camera if present, otherwise falls back to head tracking data. No configurable fields.

---

### UCS_WristTracker

**File**: `Runtime/Scripts/Hitboxs/healthUI/UCS_WristTracker.cs` | **Sync**: `None`

Anchors the VR wrist health bar to the local player's forearm/hand every `PostLateUpdate()`. Computes a stable local offset from lower-arm to hand bone once (recalculated on avatar/eye-height change), then derives a "barrel roll" rotation around the forearm axis from the hand's tracked orientation so the bar stays legible as the wrist rotates. Also rescales itself proportionally to the player's eye height.

| Field | Type | Description |
|---|---|---|
| `rightWrist` | bool | Track the right arm instead of the left |
| `wristPoint` | Transform | The transform actually positioned/rotated/scaled (defaults to this object's own transform if unset) |

| Method | Description |
|---|---|
| `SetRightWrist(bool)` | Switches which arm's bones are tracked and recalculates the offset. |
