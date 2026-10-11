# Script Reference: Hitboxes and Health

> For developers extending the system. This page documents `UCS_Hitbox`, `UCS_PlayerHitbox`, `UCS_PlayerHealthObjectBase`, `UCS_HitboxUpdater`, and the health bar UI trackers. Most of this is new since the older in-repo docs, which only described a single-argument `HitEvent(int damage)` override pattern — the real system is a richer team/player/damage-type-aware health pipeline. See [Health System Setup](Health-System-Setup) for the lay-user setup flow.

---

## Class Hierarchy

```
UdonSharpBehaviour
  └── UCS_Hitbox                    (abstract-ish base — override HitEvent for damage)
        └── UCS_PlayerHitbox        (player-specific: team filtering, forwards to health object)

UdonSharpBehaviour
  ├── UCS_PlayerHealthObjectBase    (health, LOD hitbox sets + distances, death handoff, synced/shadow health, hit sound + damage vignette)
  ├── UCS_HitboxUpdater             (per-frame bone tracking + avatar-scale sizing + distance LOD switching, shared across all players)
  ├── UCS_HealthBarsManager         (desktop/VR health bar fill + color, desktop ammo display)
  ├── UCS_HeadTracker                (screen-camera/head-tracked anchor for the desktop HUD; fits its canvas to the screen)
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
| `TorsoBox = 100` | Synthetic box spanning Hips→Neck, oriented along that axis; width/depth from the upper-arm span (`torsoWidthMultiplier` / `torsoDepthMultiplier`) |
| `LegBox = 101` | Synthetic box spanning Hips→(midpoint of both feet), extended down to the soles, oriented along that axis |
| `FullBodyPill = 102` | Single capsule from the soles of the feet to the top of the measured head, width from the upper-arm span |

The `Head` value (10) is used by the shipped head box on LOD 1; its size comes from `UCS_HitboxUpdater`'s per-avatar head measurement (see below) rather than a fixed scale.

`UCS_PlayerHitbox.targetBone` (also a `HitboxTrackingType`) is used alongside `trackingBone` for hitboxes that stretch **between** two bones (e.g. a forearm capsule between elbow and wrist) — `UCS_HitboxUpdater` sizes the hitbox's Y scale to the distance between `trackingBone` and `targetBone`.

---

## HitboxLODLevel Enum

Defined in `UCS_PlayerHealthObjectBase.cs`:

| Value | Meaning |
|---|---|
| `Pill = 0` | Single full-body capsule. Cheapest, least precise. Shipped. |
| `SegmentedPill = 1` | Separate head, torso (`TorsoBox`) and legs (`LegBox`) boxes. Shipped, and the prefab's `maxLOD`. |
| `Articulated = 2` | Per-bone hitboxes (head, chest, each limb). Most expensive, most precise. Supported, but the prefab ships no LOD 2 hitboxes. |

Higher LOD = more active colliders per player = more precise hit detection at higher performance cost. The active LOD for each remote player is picked by distance from the local player (`UCS_PlayerHealthObjectBase.GetLODForDistance`), capped by that object's `maxLOD`:

```
distance <= articulatedMaxDistance (15 m)   → Articulated
distance <= segmentedPillMaxDistance (40 m) → SegmentedPill
otherwise                                   → Pill
then clamped to maxLOD
```

`UCS_HitboxUpdater` re-evaluates **one** tracked player per frame in round-robin order and calls `SwitchPlayerLOD` only when the level changes, so LOD switching costs a single distance check per frame regardless of player count.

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
| `boneOffset` | Vector3 | Offset from the tracked bone in bone-local space, in multiples of eye height (e.g. Y 0.05 lifts a head box). Scales with the avatar; on the head box it scales with the measured head size instead. |

| Method | Description |
|---|---|
| `SetTrackedPlayer(VRCPlayerApi)` / `GetTrackedPlayer()` | Which player this hitbox instance currently represents. |
| `SetTeamID(int)` / `GetTeamID()` | Team assignment; setting it also propagates to sibling hitboxes found in `hitboxes`. |
| `HitEvent(damage, BlamedPlayerID, attackerTeamID, damageType)` | Override. Ignores the hit unless the **local player is the attacker** (`localPlayer.playerId == BlamedPlayerID`). Also ignores same-team hits via `ShouldApplyHitFromTeam`. Applies `DamageMultiplier`, then calls `healthObject.SendCustomNetworkEvent(All, "ApplyDamage", damage, BlamedPlayerID, attackerTeamID, damageType)`. |

> **Damage is shooter-authoritative.** Every client runs the firing code for every shot, so every client's copy of a bullet may hit a hitbox, but only the shooter's client turns that into damage. That's why slightly different bullet paths on other clients (for example simulated bullets landing a frame apart) never cause double hits or missed hits: the shooter's view decides, then `ApplyDamage` is broadcast so it runs everywhere.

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
| `articulatedMaxDistance` | float | Within this distance (m) use LOD 2. Default 15. |
| `segmentedPillMaxDistance` | float | Within this distance (m) use LOD 1; beyond it LOD 0. Default 40. |
| `localHitAudioSource` | AudioSource | 2D source for the local hit sound (`LocalHitAudio` in the prefab; its VRC Spatial Audio Source has spatialization off) |
| `localBulletHitSounds` | AudioClip[] | Random clip played when the local player takes `DamageType.Bullet` damage |
| `damageVignette` | Renderer | Renderer using `UCS/DamageVignette` (see [Script Reference: Effects and Projectiles](Script-Reference-Effects-and-Projectiles#damage-vignette)) |
| `vignetteHoldSeconds` | float | Seconds the vignette stays at full strength after a hit (default 0.4) |
| `vignetteFadeSeconds` | float | Seconds it then takes to fade out (default 2) |

| Method | Description |
|---|---|
| `GetLODForDistance(float)` | Returns the LOD level (0/1/2) for a distance, clamped to `maxLOD`. |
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

#### Local damage feedback

Two effects run only on the victim's own client:

- **Hit sound:** in `ApplyDamage`, if `damageType` is `Bullet` and this object's tracked player is the local player, a random `localBulletHitSounds` clip plays on `localHitAudioSource`.
- **Damage vignette:** `PushLocalHealthBarUpdate()` (the same owner + local player path that feeds the health bar) works out the target strength as `1 - health / maxHealth`. When that rises (the player took damage), the vignette jumps to it, holds for `vignetteHoldSeconds`, then fades to 0 over `vignetteFadeSeconds` via a self-scheduling `_FadeDamageVignette` loop that stops once faded. A drop in target (healing, respawn) only ever lowers it. The renderer is disabled whenever the strength is 0, so a healthy player pays nothing for it.

---

### UCS_HitboxUpdater

**File**: `Runtime/Scripts/Hitboxs/UCS_HitboxUpdater.cs` | **Sync**: `NoVariableSync`

Single shared component (one per scene) that drives all players' hitbox positions and handles LOD switching. Uses fixed-size arrays (`maxHitboxCapacity`, `maxPlayerCapacity`) sized up front rather than dynamic lists, for Udon performance reasons.

| Field | Type | Description |
|---|---|---|
| `maxHitboxCapacity` | int | Max simultaneously-active hitboxes across all players (default 800) |
| `maxPlayerCapacity` | int | Max tracked players (default 80) |
| `torsoWidthMultiplier` / `torsoDepthMultiplier` | float | Torso box width/depth as a multiple of the upper-arm root span (defaults 1.3 / 0.75) |
| `headToEyeRatio` | float | Head bone → eye midpoint distance on a realistic adult, as a fraction of eye height (default 0.075). Lower = bigger heads. |
| `eyeSpanRatio` | float | Left eye → right eye distance on a realistic adult, as a fraction of eye height (default 0.04). Lower = bigger heads. |
| `maxHeadScaleRatio` | float | Cap on the measured head size, in multiples of eye height (default 3). Guards against avatars with misplaced eye bones. |
| `headSizeMultiplier` | float | Flat multiplier on the head box after measuring (default 1.15) |
| `logHeadSizing` | bool | Log each avatar's head measurements, for tuning the ratios above |

**Per-avatar head sizing:** when a player's avatar is sized, the updater measures the distance from the head bone to the midpoint of the eyes and the distance between the eyes, compares each to what a realistic adult of that eye height would have (`headToEyeRatio`, `eyeSpanRatio`), and scales the head box by the larger result, capped by `maxHeadScaleRatio`. It never goes below a realistic head for that eye height, so only bigger-than-realistic heads grow; avatars with big stylised heads get a correspondingly big head box. Avatars without eye bones fall back to eye height alone. The head box's `boneOffset` scales with the measured head instead of eye height, and the same measurement decides how far the `FullBodyPill` capsule extends above the eyes.

| Method | Description |
|---|---|
| `PostLateUpdate()` (VRC callback) | For every currently active (subscribed) hitbox, repositions its `scalePoint`/transform based on `trackingBone` (direct bone position for 0–18, or the `TorsoBox`/`LegBox`/`FullBodyPill` synthetic logic for 100+), applying `boneOffset`. Boxes are oriented with a full rotation, not just an up vector, so their width and depth axes stay stable as the player turns. Then re-evaluates the LOD of one tracked player (round robin). Runs after avatar bones update each frame. |
| `RegisterPlayer(GameObject)` / `UnregisterPlayer(GameObject)` | Adds/removes a `UCS_PlayerHealthObjectBase` from tracking; register starts it at LOD 0. |
| `SwitchPlayerLOD(healthObj, newLOD)` | Unsubscribes the old LOD's hitboxes (and deactivates its root), subscribes the new LOD's hitboxes (and activates its root). |
| `SetPlayerHitboxesActive(healthObj, active)` | Subscribes/unsubscribes the current LOD's hitboxes without changing LOD. |
| `OnAvatarEyeHeightChanged(player, prevEyeHeight)` (VRC callback) | Queues that player for a resize pass about 1 second later (so avatar bones have settled), which recomputes hitbox scale (`ApplySizingForPlayer`/`ApplySizingToTier`) for `FullBodyPill`, `TorsoBox`, `LegBox`, the head box, and two-bone-span hitboxes from the new eye height and live bone measurements (upper-arm span, head and eye bones). Several players changing avatars at once are batched into the same pass. |

Only hitboxes belonging to the *currently active LOD* for each player are in the per-frame position-update set — this is the actual performance-saving mechanism behind the LOD system (inactive-LOD hitboxes aren't repositioned or collider-checked).

---

### UCS_HealthBarsManager

**File**: `Runtime/Scripts/Hitboxs/healthUI/UCS_HealthBarsManager.cs` | **Sync**: `None`

Drives the fill amount and color of the local player's health bar, shows/hides the desktop vs. VR bar based on `Networking.LocalPlayer.IsUserInVR()`, and runs the desktop ammo display.

| Field | Type | Description |
|---|---|---|
| `desktopHealthSystem` / `vrHealthSystem` | GameObject | Root objects shown/hidden based on VR state |
| `desktopHealthFill` / `vrHealthFill` | Image | The fillable UI images |
| `desktopHealthBar` | GameObject | The desktop bar inside the head-tracked root. Kept hidden for VR users even while they borrow the root for heads-up messages. |
| `highHealthColor` / `mediumHealthColor` / `lowHealthColor` | Color | Thresholds at >66%, >33%, and ≤33% health. `lowHealthColor` is also used for low ammo. |
| `ammoPanel` | GameObject | Bottom-right desktop ammo panel; shown only while the local desktop player holds a gun |
| `ammoCountText` / `ammoCapacityText` / `reloadKeyText` | TextMeshProUGUI | Rounds in the gun, `/ magazine size`, and the reload key badge text |
| `ammoColor` | Color | Normal ammo count color |
| `promptActiveColor` | Color | Reload key color when the gun is empty (VRChat HUD green) |
| `ammoPollSeconds` | float | How often the held gun is checked (default 0.1) |

| Method | Description |
|---|---|
| `PushHealthUpdate(currentHealth, maxHealth)` | Called by `UCS_PlayerHealthObjectBase.PushLocalHealthBarUpdate()` (owner + local player only) whenever `shadowHealth` changes. Recomputes fill percent and color for both bars and refreshes visibility. |
| `_AcquireHeadHud()` / `_ReleaseHeadHud()` | Borrow the head-tracked HUD root for a heads-up message (turns it on for VR users too). Counted, so overlapping messages don't hide each other. |
| `_PollAmmo()` | Desktop only, self-scheduling every `ammoPollSeconds`. Finds the gun in the local player's right (then left) hand via `GetPickupInHand`, checking the pickup and its parent for a `UCS_BaseGun` (the pickup is normally the gun's `Primary Grip` child), and updates the panel from `GetAmmoCount()` / `GetAmmoCapacity()` / `HasInfiniteAmmo()`. Text only changes when a value changes. Guns need no HUD wiring. |

All HUD graphics use always-on-top materials (`Runtime/Materials/UI.mat` for images, `LiberationSans SDF - HUD Overlay` for TextMeshPro) so a held gun close to the camera can't hide them.

---

### UCS_HeadTracker

**File**: `Runtime/Scripts/Hitboxs/healthUI/UCS_HeadTracker.cs` | **Sync**: `None`

Anchors the desktop HUD to the local player's viewpoint every `PostLateUpdate()`: uses the active screen camera if present, otherwise falls back to head tracking data.

On desktop it also **fits `fitCanvas` to the screen**: whenever `VRCCameraSettings.ScreenCamera`'s FOV or aspect changes, it sets the canvas to `canvasReferenceHeight` units tall by `canvasReferenceHeight × aspect` wide and scales it so it exactly covers the camera's view at the canvas's local Z distance. Corner-anchored HUD elements therefore stay in the corners at any FOV, window size or aspect ratio. Fitting is disabled for VR users (checked once in `Start()`), so in VR the canvas keeps its authored size and only center-anchored elements are meaningful.

| Field | Type | Description |
|---|---|---|
| `fitCanvas` | RectTransform | World-space canvas child to fit to the screen on desktop (the prefab's `Canvas`). Leave empty to disable fitting. |
| `canvasReferenceHeight` | float | Canvas height in UI units (default 1000); width follows the screen aspect |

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
