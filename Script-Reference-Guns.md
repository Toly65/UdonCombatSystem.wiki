# Script Reference: Guns

> For developers extending the system, adding new gun types, or interfacing with UCS from other scripts.

---

## Class Hierarchy

```
UdonSharpBehaviour
  └── UCS_BaseGun                  (feed-agnostic firing core: fire modes, raycast/simulated/rigidbody bullets, bullet audio, haptics, animation hooks)
        └── UCS_MagFedGun          (detachable box-magazine feed model: MagazineSize, whole-mag reload)
              ├── UCS_ArcadeGun    (single-stage reload: desktop key, VR gesture or auto)
              └── UCS_ComplexGun   (physical slide + mag socket, VR-physical reload)

UdonSharpBehaviour
  ├── UCS_SliderHandler            (VRCPhysBone-driven slide event source, drives animator params)
  ├── UCS_PhysbonePoller           (polls/simulates PhysBone stretch, fires threshold events on the gun)
  ├── UCS_MagSocket                (trigger-based mag insertion/ejection, lives in Guns/MagFed/Complex)
  ├── UCS_TwoHandedManager         (two-handed grip: reparenting + look-at rotation)
  ├── UCS_FrontGripScript          (secondary-grip pickup relay to UCS_TwoHandedManager)
  └── UCS_PickupEventTransferer    (routes VRC_Pickup events to a target UdonBehaviour + UCS_TwoHandedManager)
```

Magazine-side scripts (`UCS_Mag`, `UCS_MagPool`, `UCS_MagBelt`, `UCS_MagBeltTrigger`, `UCS_MagPickup`, `UCS_AmmoInventory`) are documented in [Script Reference: Magazines](Script-Reference-Magazines).

> **Correction vs. older docs:** `MagazineSize`, `refillAmmoOnDisable`, and `bulletInChamberAddsToMag` were previously documented as `UCS_BaseGun` fields. In the current source they live on **`UCS_MagFedGun`** (the class between `UCS_BaseGun` and `UCS_ArcadeGun`/`UCS_ComplexGun`). `UCS_BaseGun`'s own Inspector even guards against a null `MagazineSize`/`refillAmmoOnDisable`/`bulletInChamberAddsToMag` SerializedProperty, since feed-agnostic guns (tube-fed, revolver, break-action) that extend `UCS_BaseGun` directly don't have them.

---

## FireSelection Enum

Defined in `UCS_BaseGun.cs`.

| Value | Description |
|---|---|
| `Safe` | Trigger does nothing |
| `Semi` | One shot per trigger pull |
| `Auto` | Fires continuously while trigger is held |
| `Burst` | Fires `BurstCount` shots then stops |

---

## Firing Pipeline

### Hitscan (Raycast mode)

```
TriggerPull()
  → checks (InfiniteAmmo || InfiniteMagazine || bulletChambered) && !isReloading
  → ComplexGun additionally blocks firing while the slide is locked back or held
  → switch FireMode:
      Semi  → SendCustomNetworkEvent(All, "FireGun")   [rate-limited via CycleTime]
      Auto  → SendCustomNetworkEvent(All, "StartAuto") → FireAuto() self-scheduling loop
      Burst → SendCustomNetworkEvent(All, "FireBurst") → FireGun() × BurstCount, BurstDelay apart
      Safe  → nothing

FireGun()  [runs on ALL clients — invoked via network event]
  → for each muzzle (MuzzlePoint, or all of MuzzlePoints if multipleBarrels): FireFromMuzzle(muzzle)
      UseProjectiles && ProjectileManager set → ProjectileManager.SpawnProjectile(pos, dir, ProjectileSpeed) per pellet
      else SimulatedProjectiles              → SpawnSimulatedProjectile(pos, dir) per pellet
      else Raycast                           → BulletRaycast(muzzle)
      (pellets = PelletsPerShot with ProjectileSpreadAngle spread when shotgunMode, else 1)
  → GunAnimator.SetBool("IsFiring"/"IsFiringLock", ...)
  → FireSound: played now if the listener is within ~7 m, otherwise delayed by distance / SpeedOfSound
  → MuzzleFlashParticleSystem.Play(), BulletEjectParticleSystem.Play()
  → haptic feedback (local player only, via hapticFeedback fields)
  → [owner only] ConsumeFiredRound() → CurrentAmmo--; if empty, SetChamberEmpty network event + optional AutoReload
  → if FireMode == Burst: decrement burstShotsRemaining, re-schedule FireGun after BurstDelay while > 0
```

`BulletRaycast(muzzle)` fires two separate `Physics.Raycast` calls:

1. Against `HitLayers` — `ApplyBulletHit` applies an impulse (`ImpactForce`) to any hit `Rigidbody` (taking ownership of it for the firing player first) and, if the collider has a `UCS_Hitbox` component, calls:
   ```csharp
   hitbox.HitEvent((int)Damage, cachedPickupOwner != null ? cachedPickupOwner.playerId : -1, -1, (int)DamageType.Bullet);
   ```
   The attacker team ID argument is currently always passed as `-1` (unused/reserved) from `UCS_BaseGun` — team-aware damage is implemented on the receiving side by `UCS_PlayerHitbox` (see [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health)).
2. Against `EffectLayers` — `SpawnImpactEffects` places hit decal (`HitEffectsPool`) and bullet spark (`BulletSparkPool`) effect instances at the impact point/normal and plays a `SurfaceImpactSounds` clip there. If this ray misses but the damage ray hit, the damage ray's hit point is used as a fallback for effect placement.

Because `FireGun` runs on every client, every client raycasts every shot. Only the shooter's client turns a hitbox hit into damage (see `UCS_PlayerHitbox.HitEvent` in [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health)), while effects and rigidbody impulses happen everywhere.

### Simulated projectile mode

When `SimulatedProjectiles` is enabled (and no rigidbody projectile manager is in use), each pellet becomes a simulated bullet: a slot in a set of arrays on the gun (position, velocity, expiry time, in-flight flag, whizz flag, tracer). No GameObject, Rigidbody or collider is created per bullet.

```
SpawnSimulatedProjectile(pos, dir)   [on every client, inside FireGun]
  → first use: allocate MaxSimulatedProjectiles slots; clone TracerTemplate once per slot
  → take the next slot (round robin; reuses the oldest bullet when all are in flight)
  → velocity = dir × SimulatedProjectileSpeed, expiry = now + SimulatedProjectileLifetime
  → tracer on for every TracerEveryNthRound-th round
  → whizz allowed only if the gun's holder is not the local player
  → start the loop if it isn't running: SendCustomEventDelayedFrames(_SimulateProjectiles, 1)

_SimulateProjectiles()   [self-scheduling, once per frame while any bullet is in flight]
  for each in-flight bullet:
    velocity += Physics.gravity × SimulatedGravityMultiplier × dt
    step = velocity × dt
    whizz check: closest point on this step's segment to the local head; within WhizzRadius → play once there
    Physics.Raycast(pos, step, |step|, HitLayers | EffectLayers)
      hit on HitLayers    → ApplyBulletHit (same as raycast mode)
      hit on EffectLayers → SpawnImpactEffects (sparks, decal, impact sound)
      any hit             → bullet ends
    past expiry → bullet ends
    otherwise advance; tracer drawn over this frame's travel
  reschedule for next frame if anything is still in flight, else stop
```

Each frame's raycast starts where the previous one ended, so even a 900 m/s bullet can't pass through a thin wall between frames. The loop uses `SendCustomEventDelayedFrames` rather than `Update`, so an idle gun costs nothing and subclasses with their own `Update` (like `UCS_ComplexGun`) aren't affected.

Unlike raycast mode, a simulated bullet stops at the **first** collider on either layer mask. Effects only spawn on `EffectLayers` hits, so a bullet hitting a player hitbox (normally on a hit-only layer) does damage but no spark or impact sound, matching raycast mode.

Every client simulates its own copy of each bullet, so copies can land slightly differently between clients. Damage stays consistent because only the shooter's copy counts. Bullets are not synced and are not visible to players who join mid-flight.

### Rigidbody projectile mode

When `UseProjectiles` is enabled and a `ProjectileManager` is assigned, `FireGun` calls `ProjectileManager.SpawnProjectile(position, direction, speed)` per pellet and does **not** raycast; hit detection and damage are up to the projectile prefab. If `UseProjectiles` is enabled but no manager is assigned, the gun falls back to raycasting if `Raycast` is also enabled. With no bullet mode enabled, nothing happens on fire but the animation/audio/haptics still play.

### Gunshot audio and the speed of sound

`FireGun` plays `FireSound` on `barrelAudioSource` immediately for listeners within about 7 m (including the shooter). For anyone further away it schedules `_PlayDelayedFireSound` after `distance / SpeedOfSound` seconds, measured from the local player's head. Each queued shot plays independently, so automatic fire stays in rhythm. Set `SpeedOfSound` to 0 to make gunshots instant.

### Auto fire loop

```
StartAuto() → isAutoFiring = true → (waits out cooldown if needed) → FireAuto()
FireAuto()  → re-checks isAutoFiring/isReloading/ammo/cooldown each pass
            → MarkFireCycleUsed(); FireGun(); SendCustomEventDelayedSeconds("FireAuto", CycleTime)
StopAuto()  → isAutoFiring = false  (next FireAuto() call exits silently)
```

`StartAuto`/`StopAuto`/`FireBurst`/`FireGun` are all sent as network events (`NetworkEventTarget.All`) so every client's local copy of the gun fires and animates in lockstep.

---

## Networking Model

- Guns use **Manual sync** (`BehaviourSyncMode.Manual`). Synced fields on `UCS_BaseGun`: `CurrentAmmo`, `isReloading`, `bulletChambered`. `UCS_ComplexGun` additionally syncs `syncedMagazineVisualVisible` and `syncedMagazineId`.
- Firing, chamber state, and hit/impact effects propagate via `SendCustomNetworkEvent(All, ...)` rather than variable sync, so every client sees the same muzzle flash, sound, and animation without needing late-join catch-up for those transient events.
- Simulated bullets add no network traffic: the `FireGun` event is the only message, and each client simulates its own copies.
- Ammo deduction only runs on the **owner** of the gun's ownership pickup (`GetOwnershipPickup()` / `IsPickupOwner()`). Non-owners follow chamber state via the `SetChamberLoaded`/`SetChamberEmpty` network events.
- Ownership transfers to the local player automatically on pickup (`Pickup()` calls `Networking.SetOwner` if not already owner).

---

## Spawning Guns From a Pool

> The single most-asked integration question. If you are writing a spawner, a
> pickup pool, or an inventory that hands out guns, read this.

### The hierarchy is not negotiable

A UCS gun's synced logic lives on a **parent** of the pickup, not on the pickup
object itself. With the companion [Udon Stow System](https://github.com/Toly65/Udon-Stow-System)
installed, `StowableManager` sits on that same root — this is the out-of-the-box
prefab layout, not something you have to assemble:

```
GunRoot        <- UCS_ComplexGun + StowableManager      (ALWAYS ACTIVE)
  Pickup       <- VRC_Pickup + StowablePickup + Rigidbody (toggled to spawn/despawn)
```

A disabled GameObject receives no network events in Udon. If your spawner
disables the gun root to despawn it, that gun stops deserializing: remote clients
freeze on whatever ammo, slide, and stow state they last saw, and it can never
sync its way back. **Keep the root active for the whole session and toggle only
the pickup child.**

### What a spawner must call

On spawn:

```csharp
Networking.SetOwner(player, gunRoot);
Networking.SetOwner(player, pickupChild);   // does NOT propagate from the parent
stowableManager.ResetStowedState();         // clear stale stow state from the last life
stowableManager.SetItemSpawned(true);
complexGun.ClearMagazineForSpawner();       // reset ammo/chamber/slide, return any socketed mag
pickupChild.SetActive(true);
RequestSerialization();                     // ONE sync for all of the above
```

On despawn:

```csharp
stowableManager.ForceUnstowEverywhere();    // BEFORE hiding anything
stowableManager.SetItemSpawned(false);
if (pickup.IsHeld) pickup.Drop();
pickupChild.SetActive(false);
RequestSerialization();
```

`ForceUnstowEverywhere()` is the one that catches people out. Stow points are
local-only — every client tracks the items stowed in its own holsters, and your
despawn runs on one client. Without the broadcast, a player who had that gun
stowed still has it locked to their hip, and their attachment loop drags it back
out of the pool the next frame.

Transferring ownership of the pickup child separately matters because
`Networking.SetOwner` does not propagate to children. If the pickup has its own
`VRCObjectSync`, the previous owner's transform sync snaps it back to the pool
position instead of your spawn point.

### Don't track pool state from the pickup's active state

Pools commonly ask "is this entry active?" to decide what is in the pool. That
is unreliable with the stow system: a stowed gun is hidden on every client that
does not own it, and the desktop stow flow hides the pickup while it is held in
front of the camera. A pool reading `activeSelf` will hand the same gun out
twice.

Keep a `[UdonSynced] bool` on the gun root that you set explicitly on spawn and
despawn, and mirror it in `OnDeserialization`. `UCS_Mag` does exactly this with
`syncedInUse` — see [Script Reference: Magazines](Script-Reference-Magazines) for
a working implementation.

Full worked example (two complete scripts, pool + item) and the reasoning behind
each rule:
[Udon Stow System wiki — Script Reference](https://github.com/Toly65/Udon-Stow-System/wiki/Script-Reference).

---

## Script Reference

### UCS_BaseGun

**File**: `Runtime/Scripts/Guns/Base/UCS_BaseGun.cs` | **Sync**: `Manual` | **Extended by**: `UCS_MagFedGun`

Feed-agnostic firing core. Handles fire modes, raycast/simulated/rigidbody firing, bullet audio, haptics, and animator hooks. Subclass this directly only for feed models UCS doesn't already provide (tube-fed, revolver, break-action); otherwise use `UCS_MagFedGun`.

#### Inspector Fields

**Muzzle Settings**

| Field | Type | Description |
|---|---|---|
| `multipleBarrels` | bool | Fire from every transform in `MuzzlePoints` simultaneously instead of one `MuzzlePoint` |
| `MuzzlePoints` | Transform[] | Used when `multipleBarrels` is true |
| `MuzzlePoint` | Transform | Used when `multipleBarrels` is false |
| `DesktopFaceFiring` | bool | On desktop, aim toward the player's head/camera direction rather than strict muzzle-forward |
| `DesktopFaceRaycastAiming` | bool | On desktop, raycast from the camera toward what's under the crosshair and aim the shot there instead of just using head direction |

**Fire Mode Settings**

| Field | Type | Description |
|---|---|---|
| `FireMode` | FireSelection | `Safe`, `Semi`, `Auto`, or `Burst` |
| `BurstCount` | int | Shots per burst (Burst mode only) |
| `BurstDelay` | float | Seconds between burst shots |
| `shotgunMode` | bool | Fire multiple pellets per shot. Spread applies to simulated and rigidbody projectiles; raycast mode fires a single ray per muzzle. |
| `PelletsPerShot` | int | Number of pellets/projectiles when `shotgunMode` is true |

**Bullet Settings**

The custom Inspector shows these behind a single **Bullet Mode** dropdown (None / Raycast / Simulated Projectile / Rigidbody Projectile). The dropdown writes the three bools below; runtime priority if several are set is Rigidbody (with a manager assigned) > Simulated > Raycast.

| Field | Type | Description |
|---|---|---|
| `Raycast` | bool | Hitscan mode |
| `SimulatedProjectiles` | bool | Simulated ballistic mode (see [Simulated projectile mode](#simulated-projectile-mode)) |
| `UseProjectiles` | bool | Rigidbody projectile mode |
| `Range` | float | Max raycast distance in meters (Raycast mode) |
| `HitLayers` | LayerMask | Layers that register damage hits |
| `EffectLayers` | LayerMask | Layers that spawn hit effects, sparks and impact sounds |
| `Damage` | float | Damage value passed to `UCS_Hitbox.HitEvent` |
| `ImpactForce` | float | Impulse applied to hit rigidbodies |
| `HitEffectsPool` | UCS_HitEffectsPool | Pool for hit decal effects |
| `BulletSparkPool` | UCS_HitEffectsPool | Pool for bullet spark effects |
| `HitEffectOffset` | float | Surface-normal offset for placing the hit decal |
| `BulletSparkOffset` | float | Surface-normal offset for placing the spark |
| `SimulatedProjectileSpeed` | float | Muzzle velocity in m/s (Inspector: Muzzle Velocity). Default 150. |
| `SimulatedGravityMultiplier` | float | Scales `Physics.gravity` for bullet drop. Default 1. |
| `SimulatedProjectileLifetime` | float | Seconds before a bullet that hit nothing is removed. Default 3. |
| `MaxSimulatedProjectiles` | int | In-flight slots per gun; the oldest is reused when full. Default 32. |
| `TracerTemplate` | LineRenderer | Optional world-space, 2-point LineRenderer cloned once per slot on first fire. The template itself is hidden. |
| `TracerEveryNthRound` | int | 1 = every round, 3 = every third, 0 = no tracers. Default 3. |
| `ProjectileManager` | UCS_ProjectileManager | Pool managing rigidbody projectile instances |
| `ProjectileSpeed` | float | Velocity applied to spawned rigidbody projectiles |
| `ProjectileSpreadAngle` | float | Max random spread angle in degrees for shotgun pellets (simulated and rigidbody) |

**Bullet Audio** (Raycast and Simulated modes)

| Field | Type | Description |
|---|---|---|
| `BulletAudioTemplate` | AudioSource | 3D AudioSource cloned into a voice pool on first use; impact and whizz sounds play from these clones at the right world position |
| `BulletAudioVoices` | int | Size of that pool (default 6); round robin, so extra overlapping sounds cut off the oldest |
| `SurfaceImpactSounds` | AudioClip[] | Random clip played at the impact point on `EffectLayers` hits |
| `WhizzSounds` | AudioClip[] | Random clip played once when another player's simulated bullet passes within `WhizzRadius` of the local player's head. Empty = whizz checks are skipped entirely. |
| `WhizzRadius` | float | Near-miss distance in meters (default 2.5) |

**Gun Settings**

| Field | Type | Description |
|---|---|---|
| `RoundsPerMinute` | float | Determines `CycleTime = 60 / RPM`, computed in `Start()` |
| `ReloadTime` | float | Total reload duration in seconds |
| `InfiniteAmmo` | bool | Never consume ammo; always fire |
| `InfiniteMagazine` | bool | No reload required; ammo isn't tracked (this flag lives on `UCS_BaseGun` even though it's a feed concept, because the firing path itself gates on it) |
| `AutoReload` | bool | Automatically call `StartReload()` when ammo runs out |

**Audio**

| Field | Type | Description |
|---|---|---|
| `barrelAudioSource` | AudioSource | For fire and empty-fire sounds |
| `magazineAudioSource` | AudioSource | For mag pull/insert sounds |
| `firemechanicsAudioSource` | AudioSource | For slide sounds |
| `FireSound` | AudioClip | Played on each shot, delayed by distance for far listeners (see `SpeedOfSound`) |
| `SpeedOfSound` | float | Gunshot delay speed in m/s (default 343). 0 = instant for everyone. |
| `EmptyFireSound` | AudioClip | Played when the trigger is pulled with an empty chamber |
| `magpullSound` | AudioClip | Played when pulling the magazine |
| `maginsertSound` | AudioClip | Played when inserting the magazine |
| `slideBackSound` | AudioClip | Played when the slide is pulled back |
| `slideForwardSound` | AudioClip | Played when the slide goes forward |

**Haptic Feedback**

| Field | Type | Description |
|---|---|---|
| `hapticFeedback` | bool | Enable VR controller haptics on fire |
| `hapticFeedbackDuration` | float | Duration in seconds |
| `hapticFeedbackAmplitude` | float | Strength 0–1 |
| `hapticFeedbackFrequency` | float | Frequency 0–1 |
| `hapticFeedbackOnManualReload` | bool | Also trigger haptics during manual reload |

**Animations & Particles**

| Field | Type | Description |
|---|---|---|
| `GunAnimator` | Animator | Animator controller on the gun |
| `CycleAnimation` | AnimationClip | Fire-cycle animation clip (base gun only; `UCS_ComplexGun` drives its animator via states instead, see below) |
| `MuzzleFlashParticleSystem` | ParticleSystem | Plays on each shot |
| `BulletEjectParticleSystem` | ParticleSystem | Ejects spent casing on fire |
| `UnfiredBulletEjectParticleSystem` | ParticleSystem | Ejects an unfired round when the slide is cycled manually |

Base gun animator parameters set directly by name: `IsFiring` (bool), `IsFiringLock` (bool — true on the last round).

#### Public Methods

| Method | Description |
|---|---|
| `TriggerPull()` | Call when the player presses fire. Routes to the correct fire mode. Virtual — `UCS_ComplexGun` overrides to block firing while the slide is held/locked. |
| `TriggerRelease()` | Call when the player releases fire. Sends `StopAuto` if in Auto mode. |
| `FireGun()` | Network event — fires one shot on all clients. |
| `StartAuto()` / `StopAuto()` | Network events — begin/end the auto-fire loop. |
| `FireBurst()` | Network event — resets burst counter and calls `FireGun()`. |
| `StartReload()` | Begins the reload sequence (guards against double-reload); calls `ReloadGun()`. |
| `CompleteReload()` | Virtual. Feed-agnostic default just clears `isReloading`/`needsReload` and re-syncs. Overridden per feed model. |
| `ReloadGun()` | Virtual. Feed-agnostic default does nothing; feed subclasses drive the actual sequence. |
| `SetChamberLoaded()` / `SetChamberEmpty()` | Network events — update `bulletChambered` and call `UpdateBulletVisibility`. |
| `Pickup()` / `Drop()` | Virtual. Base implementation takes/clears network ownership. |
| `GunDropped()` | Call on drop to force a `RequestSerialization()` (sync ammo/reload state on ownership change). |
| `GetCachedPickupOwner()` | Public accessor for other systems (mag sockets, belt) to query the gun's current pickup owner. |
| `GetAmmoCount()` | Read-only `CurrentAmmo` (magazine plus chamber), for HUDs. |
| `GetAmmoCapacity()` | Virtual. Magazine size for HUDs; 0 on the base class (no fixed magazine). `UCS_MagFedGun` returns `MagazineSize`. |
| `HasInfiniteAmmo()` | `InfiniteAmmo \|\| InfiniteMagazine`. |
| `_SimulateProjectiles()` | Internal per-frame loop for simulated bullets; scheduled by the gun itself. Not a network event (underscore prefix). |
| `_PlayDelayedFireSound()` | Internal; plays `FireSound` after the speed-of-sound delay. |

#### Protected / Virtual Members

| Member | Description |
|---|---|
| `CycleTime` | Seconds per shot, computed from `RoundsPerMinute` in `Start()`. |
| `CurrentAmmo` | `[UdonSynced]` ammo count. |
| `isReloading` | `[UdonSynced]` reload flag. |
| `bulletChambered` | `[UdonSynced]` chamber state. |
| `InitializeAmmoState()` | Virtual. Derives initial chamber state from `CurrentAmmo`. `UCS_MagFedGun` overrides to pre-fill `CurrentAmmo` from magazine capacity first. |
| `ConsumeFiredRound()` | Virtual. Decrements `CurrentAmmo`, marks the chambered round fired, triggers `SetChamberEmpty` + resync when empty. |
| `UpdateBulletVisibility(bool)` | Virtual, empty by default. Override to drive an animator bool for chamber visibility. |
| `EjectChamberedRound()` | Removes the chambered round and decrements ammo without firing. |
| `ConsumeChamberedRound()` | Ejects an unfired chambered round (plays `UnfiredBulletEjectParticleSystem`), decrements ammo. |
| `ConsumeMagazineRound()` | Feeds a round from the magazine into the chamber without changing total ammo count (chamber + magazine are tracked as one `CurrentAmmo` total). |
| `GetOwnershipPickup()` | Virtual, returns null by default. Override to return the `VRC_Pickup` whose owner should be treated as this gun's holder (`UCS_ComplexGun` returns `gunPickup`). |

---

### UCS_MagFedGun

**File**: `Runtime/Scripts/Guns/MagFed/UCS_MagFedGun.cs` | **Inherits**: `UCS_BaseGun` | **Extended by**: `UCS_ArcadeGun`, `UCS_ComplexGun`

Detachable box-magazine feed model. Sits between the feed-agnostic firing core and the concrete mag-fed guns. Reloading refills/swaps the whole magazine at once (as opposed to a tube-fed gun that would load rounds individually — not implemented here, but this is the extension point for it).

| Field | Type | Description |
|---|---|---|
| `MagazineSize` | int | Rounds a full magazine holds, not counting the chamber |
| `refillAmmoOnDisable` | bool | If true and not `InfiniteMagazine`, refills `CurrentAmmo` to max whenever the gun is disabled (e.g. dropped/despawned) |
| `bulletInChamberAddsToMag` | bool | If true, `GetMaxAmmo()` returns `MagazineSize + 1` (the chambered round is extra capacity beyond the magazine) |

| Method | Description |
|---|---|
| `GetMaxAmmo()` | Protected. Returns `MagazineSize + (bulletInChamberAddsToMag ? 1 : 0)`. |
| `GetAmmoCapacity()` | Override. Returns `MagazineSize`, used by the desktop ammo display. |
| `InitializeAmmoState()` | Override — pre-fills `CurrentAmmo` to max capacity if it wasn't already set, then calls the base implementation to derive chamber state. |
| `InsertMagazine()` / `PullMagazine()` | Protected. Play the configured mag-insert/mag-pull sounds on `magazineAudioSource`. |
| `CompleteReload()` | Override — for a non-infinite magazine, refills `CurrentAmmo` to max, sets chamber loaded/empty accordingly via network event, clears `isReloading`, takes ownership if needed, and resyncs. |
| `ReloadGun()` | Override — plays the pull sound, then schedules `InsertMagazine` at `ReloadTime / 2` and `CompleteReload` at `ReloadTime`. `UCS_ArcadeGun` replaces it with a networked version (sounds on every client); `UCS_ComplexGun` overrides `ReloadGun`/`CompleteReload` again to require the physical mag socket flow instead. |
| `OnDisable()` | Unity lifecycle — applies `refillAmmoOnDisable`. |

---

### UCS_ArcadeGun

**File**: `Runtime/Scripts/Guns/MagFed/Arcade/UCS_ArcadeGun.cs` | **Inherits**: `UCS_MagFedGun` | **Sync**: `Manual` | **Editor**: `Editor/UCS_ArcadeGunEditor.cs`

Mag-fed gun with a single-stage reload and no physical magazine. Setup guide: [Arcade Gun Setup](Arcade-Gun-Setup). Prefabs: `Prefabs/Guns/G17 Arcade setup.prefab`, `Prefabs/Guns/M4 Arcade setup.prefab`.

#### Additional Inspector Fields

| Field | Type | Description |
|---|---|---|
| `gunPickup` | VRC_Pickup | The pickup holding the gun (Primary Grip). Ownership and "is the local player holding it" checks use it. Auto-found in children if null |
| `desktopReloadKeyEnabled` | bool | Desktop players can reload with `desktopReloadKey` |
| `desktopReloadKey` | KeyCode | Default `Q` |
| `vrReloadGesture` | `UCS_ArcadeReloadGesture` | `None`, `PointDown`, `PointUp` or `PointUpOrDown` |
| `gestureReference` | Transform | Forward axis = barrel direction, normally the MuzzlePoint. Falls back to the gun transform |
| `gestureAngle` | float | Degrees from straight down/up that still count as the gesture (default 30) |
| `gestureHoldTime` | float | Seconds the pose must be held before reloading (default 0.2) |
| `reloadClipLength` | float | Hidden. Length of the Reload clip in the gun's arcade animator, kept up to date by the inspector. Used for `ReloadSpeed`; 0 means normal speed |

Automatic reload on empty is the base `AutoReload` field.

#### Public Methods

| Method | Description |
|---|---|
| `RequestReload()` | Starts a reload for the local owner. Ignored when not the owner, already reloading, `InfiniteMagazine`, or the magazine is full. Callable from UI buttons or other behaviours |
| `ReloadGun()` | Override. Serializes `isReloading`, sends `NetworkedReloadStarted` to all, and schedules `CompleteReload` after `ReloadTime` |
| `NetworkedReloadStarted()` / `NetworkedReloadStartedLeft()` | All clients: mag-pull sound, mag-insert sound at `ReloadTime / 2`, sets `LeftHanded`, `ReloadSpeed` and `IsReloading`. The holder picks which one to send from `gunPickup.currentHand`, since other clients don't know the hand |
| `CompleteReload()` | Override. Skipped unless the local player is the owner and a reload is running, then refills through `UCS_MagFedGun.CompleteReload()` |
| `Pickup()` / `Drop()` | Overrides. Start/stop the local input loop |

#### Input loop

`_PollReloadInput` is a self-rescheduling one-frame delayed event that only runs while the local player holds the gun. It is started on pickup (one frame later, so ownership has landed) and on `OnOwnershipTransferred`, and stops itself when the gun is dropped or changes hands. VR players run the gesture check, desktop players the key check. The gesture fires once per entry into the pose.

#### Animator Parameters

| Parameter | Type | Written by |
|---|---|---|
| `IsFiring` | Trigger | `UCS_BaseGun.FireGun()` on every client, for every shot but the last |
| `IsFiringLock` | Bool | Set true by `FireGun()` on the last round. Cleared on every client when the reload completes: `SetChamberLoaded` (network event) calls the overridden `UpdateBulletVisibility(true)` |
| `IsReloading` | Bool | Set true by `NetworkedReloadStarted`, false with `IsFiringLock`. `OnDeserialization` re-applies the synced `isReloading` for late joiners |
| `ReloadSpeed` | Float | `reloadClipLength / ReloadTime`, set when a reload starts |
| `LeftHanded` | Bool | Set when a reload starts: true if the holder's gun hand is the left. Late joiners default to right |
| `BulletVisible` | Bool | `UpdateBulletVisibility` |

Every parameter is only written when the Animator has it, so a controller without them logs no warnings.

#### Arcade animator template

`Runtime/Guns/Arcade/UCS_ArcadeTemplate.controller` holds the whole state machine (Idle, Fire, Fire Empty, Reload, Reload Left; Write Defaults on). Guns use an `AnimatorOverrideController` of it that replaces the placeholder clips (`Arcade Idle`, `Arcade Fire`, `Arcade Fire Empty`, `Arcade Reload`, `Arcade Reload Left`). An unset left slot is filled with the right-hand reload clip. `UCS_ArcadeGunEditor.BuildMirroredClip` makes the left clip by negating position X and rotation Y/Z. `UCS_ArcadeGunEditor` creates the override (**Create Arcade Animator**, borrowing clips from a previous controller by state name) and exposes the four slots. See [Arcade Gun Setup: Animations](Arcade-Gun-Setup#step-5-animations).

---

### UCS_ComplexGun

**File**: `Runtime/Scripts/Guns/MagFed/Complex/UCS_ComplexGun.cs` | **Inherits**: `UCS_MagFedGun` | **Sync**: `Manual`

Full VR-physical gun. Overrides the reload flow to require manual magazine insertion (via `UCS_MagSocket`) and slide cycling (via `UCS_SliderHandler`/`UCS_PhysbonePoller`), plus a desktop-friendly simulated equivalent. Spawns empty (`CurrentAmmo = 0`, unchambered) on `Start()` regardless of what `UCS_MagFedGun.InitializeAmmoState` would otherwise do, so every client begins from the same unloaded state.

#### Additional Inspector Fields

| Field | Type | Description |
|---|---|---|
| `reloadAnimation` | AnimationClip | Optional reload animation, played at the start of `ReloadGun()` |
| `gunPickup` | VRC_Pickup | The pickup this gun's ownership tracks; auto-found via `GetComponent` if left null |
| `desktopReloadCompatibility` | bool | Enables the desktop key-press reload path |
| `desktopReloadKey` | KeyCode | Key that triggers desktop reload (default `Q`) |
| `magSocket` | UCS_MagSocket | The socket that accepts/ejects magazines |
| `slidePhysBone` | VRCPhysBone | The PhysBone on the slide |
| `sliderHandler` | UCS_SliderHandler | Notified of slide position thresholds |
| `desktopSlideAnimDuration` | float | Duration of the simulated slide pull/release used for desktop reload |
| `magBelt` | UCS_MagBelt | Optional hip belt to source magazines from |
| `requiredMagPool` | UCS_MagPool | Only mags from this pool (matching type ID) are accepted |
| `desktopMagEjectDuration` | float | Delay before the fresh mag is inserted during desktop reload |
| `magazineVisualRoot` | GameObject | Shown/hidden based on whether a mag is inserted |
| `magazinePickupAnchor` | Transform | Where the magazine snaps when socketed in the gun |

> **Correction vs. older docs:** a `prefillFromInventory` field / `GetPrefillFromInventory()` method were previously documented here. They do not exist in the current source — a code comment in `UCS_MagSocket.PreInsertMag()` explicitly notes *"the prefill-from-inventory concept has been removed"*; the socket always spawns a full magazine via `UCS_MagPool.AcquireFullMag()`. Use `UCS_AmmoInventory`/`UCS_MagBelt.OnMagPickedUpFromBelt` if you want inventory-gated ammo (see [Script Reference: Magazines](Script-Reference-Magazines)).

#### Public Methods

| Method | Description |
|---|---|
| `OnMagazineInserted(UCS_Mag)` | Called by `UCS_MagSocket` — adopts the mag's ammo count into `CurrentAmmo`; does **not** chamber a round (the next slide cycle does that). |
| `TransferAmmoToMag(UCS_Mag)` | Copies `CurrentAmmo` into the mag and zeros the gun's count; also transfers physics ownership of the mag pickup. Called on ejection. |
| `DumpMagazine()` | Immediately clears the magazine-inserted flag, hides the visual, and zeros ammo — does **not** touch the socketed mag itself. |
| `ClearMagazineForSpawner()` | Called by spawner/stow systems to reset the gun to a freshly-spawned, empty state: calls `UCS_MagSocket.ClearSocketForSpawner()` (ejecting and pool-returning any socketed mag) and zeros all ammo/chamber/slide-lock state. Use this rather than `DumpMagazine()` when a gun object is being recycled from a pool, since it also clears the socket. |
| `SetMagazineInserted(bool)` / `SetMagazineVisualVisible(bool)` | Update and (for the visible flag) sync internal magazine state. |
| `GetInsertedMagId()` / `SetInsertedMagId(int)` | Synced ID of the currently socketed mag, used to resolve/reattach state across clients. |
| `OnEjectionThresholdCrossed()` | Called by `UCS_PhysbonePoller` — ejects the chambered round (plays fired/unfired eject particle depending on `bulletInChamberWasFired`). |
| `OnSlidePulledBack()` | Called when the slide reaches full rear — handles slide-lock-back logic and sounds. |
| `OnSlideForward()` | Called when the slide reaches forward — plays the slide-forward sound if the player pulled it. |
| `OnSlideInsertionThesholdCrossed()` | Chambers the next round (`ConsumeMagazineRound()`) if a magazine is present and the chamber is empty. |
| `OnSlideReleasePressed()` | Releases a locked-back slide (e.g. from a bolt-release interaction). |
| `GetAcceptedMagTypeId()` / `GetRequiredMagPool()` / `GetMagazinePickupAnchor()` | Accessors used by `UCS_MagSocket`/`UCS_MagBelt`. |
| `PerformDesktopReload()`, `DesktopPerformMagSwap()`, `DesktopFinishSlideRack()` | Desktop-only simulated reload sequence, triggered by `desktopReloadKey`. |

#### Animator Parameters

In addition to the base gun parameters (`IsFiring`, `IsFiringLock`):

| Parameter | Type | Description |
|---|---|---|
| `BulletVisible` | bool | Whether a round is visible in the chamber |
| `SlideStretch` | float | Current PhysBone stretch (0–1), set by `UCS_PhysbonePoller` |
| `SlideLocked` | bool | True when the slide is locked back |

The gun also expects a `FireCycleLayer` animator layer with states `FireIdle`, `FireCycle`, `FireCycleLock` for the fire-cycle visuals.

---

### UCS_SliderHandler

**File**: `Runtime/Scripts/Guns/MagFed/Complex/UCS_SliderHandler.cs` | **Sync**: `None`

Thin wrapper around the slide's `VRCPhysBone` that exposes `OnPhysBoneGrabbed`/`OnPhysBoneReleased` VRChat callbacks, drives the `SlideLocked` animator bool, and provides programmatic simulation entry points (`SimulatePullBack`, `SimulateRelease`) used by the desktop reload flow. Delegates the actual per-frame stretch polling and threshold detection to a child `UCS_PhysbonePoller`.

| Field | Type | Description |
|---|---|---|
| `physBone` | VRCPhysBone | The slide's PhysBone |
| `gunAnimator` | Animator | The gun's animator |
| `complexGun` | UCS_ComplexGun | The gun to notify |
| `physbonePoller` | UCS_PhysbonePoller | Auto-found in children if left null |
| `simDuration` | float | Default duration for `SimulatePullBack()`/`SimulateRelease()` overloads with no explicit duration |
| `ejectionThreshold` | float | Stretch at which the spent casing is ejected (default 0.35) |
| `fullRearThreshold` | float | Stretch at which "fully back" is triggered (default 0.95) |

| Method | Description |
|---|---|
| `LockSlideBack()` / `ReleaseSlide()` | Set/clear the `SlideLocked` animator bool. |
| `SimulatePullBack([duration])` / `SimulateRelease([duration])` | Drives the poller to smoothly animate stretch to full-rear or to 0 over the given duration (used for desktop reload). |
| `OnGunDropped()` | Cancels any in-progress simulation on drop. |
| `SetOwnerDesktopMode()` / `SetOwnerVrMode()` | Switch the poller between reading the real PhysBone (VR) and running simulated stretch (desktop). |

---

### UCS_PhysbonePoller

**File**: `Runtime/Scripts/Guns/MagFed/Complex/UCS_PhysbonePoller.cs` | **Sync**: `None`

Per-frame driver that reads (VR) or simulates (desktop) the slide PhysBone's `Stretch` value, writes it to the `SlideStretch` animator parameter, and calls the appropriate `UCS_ComplexGun` threshold methods as the value crosses `ejectionThreshold` and `fullRearThreshold` in either direction. Deactivates itself (`gameObject.SetActive(false)`) when idle at rest to save Update() cost, and is reactivated automatically via `HandlePhysBoneGrabbed()`/`BeginSimulation()`.

| Method | Description |
|---|---|
| `BeginSimulation(targetStretch, duration, resetThresholds)` | Starts a smoothed simulated stretch animation toward `targetStretch`. |
| `SetOwnerDesktopMode()` / `SetOwnerVrMode()` | Switch between simulated and real PhysBone-driven stretch. |
| `HandlePhysBoneGrabbed()` / `HandlePhysBoneReleased()` | Called by `UCS_SliderHandler`'s PhysBone callbacks. |
| `OnGunDropped()` | Stops any active simulation and resets to VR/PhysBone mode. |

---

### UCS_MagSocket

**File**: `Runtime/Scripts/Guns/MagFed/Complex/UCS_MagSocket.cs` | **Sync**: `None`

Trigger-volume component handling physical magazine insertion and ejection for `UCS_ComplexGun`. Detects nearby held magazines via `OnTriggerEnter` (desktop physical insertion can be disabled since desktop users go through the simulated reload flow instead).

| Field | Type | Description |
|---|---|---|
| `gun` | UCS_ComplexGun | The gun that owns this socket |
| `magBelt` | UCS_MagBelt | Optional belt to configure on gun pickup |
| `magazineVisualObject` | GameObject | Additional visual shown when a mag is present |
| `vrReinsertLockSeconds` | float | Brief cooldown after a VR player pulls a mag out, before that same mag can be immediately reinserted (avoids accidental re-triggering) |
| `disableDesktopPhysicalInsertion` | bool | If true, desktop players never trigger physical insertion via collider overlap (they use the simulated reload key instead) |
| `magSocketAnchor` | UCS_MagSocketAnchor | Companion behaviour that positions the socketed mag every frame; the socket enables/disables its GameObject as needed (see below) |

| Method | Description |
|---|---|
| `InsertMag(UCS_Mag)` | Inserts a magazine — ejects any existing one first, snaps to anchor, notifies the gun. |
| `EjectMag()` | Ejects the current magazine — transfers ammo back to the mag, re-enables its physics. |
| `HasCurrentMag()` | Returns true if a magazine is currently socketed. |
| `ReloadMag()` / `ReloadMagDelayed(delay)` | Eject then (after an optional delay) pre-insert a fresh magazine from the required pool. |
| `RefreshSocketedMagFromGunState()` | Reconciles local socket state with the gun's synced `GetInsertedMagId()`, resolving the actual `UCS_Mag` instance via the pool when needed (handles late joiners / ownership handoff). |
| `TryReattachSocketedMag()` | Called on pickup — re-establishes the socket/mag relationship if ownership transferred without `InsertMag` running locally. |
| `ClearSocketForSpawner()` | Explicit reset for external systems (e.g. a gun rack/spawner) — unlike `OnEnable`, this always clears any socketed mag. |
| `SetSocketedMagGunHeld(bool)` | Propagates gun-held state to the socketed mag's pickup, controlling whether it can be grabbed. |
| `GetGun()` / `GetCurrentMag()` | Accessors used by `UCS_MagSocketAnchor` to resolve the gun and the currently socketed mag. |

> The per-frame work of snapping the mag to the anchor point used to live in `UCS_MagSocket` itself. It's now split out into `UCS_MagSocketAnchor`, a separate `UdonSharpBehaviour` referenced via the `magSocketAnchor` field. `UCS_MagSocket.UpdateAnchorState()` toggles that GameObject active/inactive — active only while a mag is socketed **and** the local player owns the gun — which stops its `PostLateUpdate` loop from running the rest of the time, rather than every mag socket in the scene ticking every frame regardless of state.

---

### UCS_MagSocketAnchor

**File**: `Runtime/Scripts/Guns/MagFed/Complex/UCS_MagSocketAnchor.cs` | **Sync**: `None`

Drives the socketed mag's position/rotation to match the gun's `magazinePickupAnchor` every frame, via `PostLateUpdate()`. Lives as a child object of (or alongside) its `UCS_MagSocket` and is enabled/disabled by that socket's `UpdateAnchorState()` — see the note above — so the loop only runs while it's actually needed.

| Field | Type | Description |
|---|---|---|
| `magSocket` | UCS_MagSocket | The socket this anchor serves |

| Method | Description |
|---|---|
| `CacheAnchorTransform()` | Resolves and caches the gun's `magazinePickupAnchor` transform via `magSocket`. Called on `Start()`. |
| `GetAnchorTransform()` | Returns the cached anchor transform. |

`PostLateUpdate()` re-resolves the anchor each frame (the gun's anchor reference may change), then does nothing further if there's no socketed mag, no gun, or the local player doesn't own the gun — non-owners must not fight `VRCObjectSync`, since `PostLateUpdate` runs after sync updates and would otherwise win visually. Only the gun owner snaps the mag's pickup root to the anchor's position/rotation.

---

### UCS_TwoHandedManager

**File**: `Runtime/Scripts/Guns/Base/UCS_TwoHandedManager.cs` | **Sync**: `None`

Manages two-handed grip state and a look-at rotation for the gun's visual root. See [Gun Setup — Two-handed setup](Gun-Setup#two-handed-setup-m4--rifles) for the practical wiring.

| Field | Type | Description |
|---|---|---|
| `primaryGripPickup` / `secondaryGripPickup` | VRC_Pickup | The two hand grips |
| `primaryGripPoint` | Transform | Local marker for where the primary hand should sit |
| `gunVisual` | Transform | The visual root reparented between grips at runtime |
| `frontGripPoint` | Transform | Local marker for the front grip on the gun mesh |
| `rotationRange` | Vector2 | Max pitch/yaw (degrees) the visual can rotate to track the off-hand |
| `followSpeed` | float | `SmoothDamp` time constant for the look-at rotation |

| Method | Description |
|---|---|
| `PrimaryPickup()` / `PrimaryDrop()` | Called (typically via `UCS_PickupEventTransferer`) when the main-hand grip is picked up/dropped. |
| `SecondaryPickup()` / `SecondaryDrop()` | Called (via `UCS_FrontGripScript`) when the off-hand grip is picked up/dropped. |

Internally, when only the secondary grip is held it reparents the primary grip onto the gun visual (so the gun doesn't fall) and swaps physics between kinematic (anchored) and normal depending on which hand(s) are actually held.

---

### UCS_FrontGripScript

**File**: `Runtime/Scripts/Guns/Base/UCS_FrontGripScript.cs` | **Sync**: `None`

Sits on the secondary (off-hand) `VRC_Pickup`. Forwards `OnPickup`/`OnDrop` to `UCS_TwoHandedManager.SecondaryPickup()`/`SecondaryDrop()` and toggles its own `pickupable` flag so it can't be grabbed with both controllers at once. Sets `AutoHold` based on VR vs. desktop.

| Field | Type | Description |
|---|---|---|
| `twoHandedManager` | UCS_TwoHandedManager | The manager to notify |

---

### UCS_PickupEventTransferer

**File**: `Runtime/Scripts/Guns/Base/UCS_PickupEventTransferer.cs` | **Sync**: `None`

Routes `VRC_Pickup` events (`OnPickup`, `OnDrop`, `OnPickupUseDown`, `OnPickupUseUp`) from this object to named events on a target `UdonBehaviour`. Useful when the actual gun logic lives on a different object than the primary pickup (and, on the M4-style two-handed gun, also notifies `UCS_TwoHandedManager` of primary grip changes).

| Field | Type | Description |
|---|---|---|
| `targetBehaviour` | UdonBehaviour | The behaviour to relay events to (typically the `UCS_ComplexGun`) |
| `twoHandedManager` | UCS_TwoHandedManager | Optional — notified of `PrimaryPickup`/`PrimaryDrop` |
| `pickupUseDownEvent` | string | Event name sent on `OnPickupUseDown` (default `"TriggerPull"`) |
| `pickupUseUpEvent` | string | Event name sent on `OnPickupUseUp` (default `"TriggerRelease"`) |
| `pickupDropEvent` | string | Event name sent on `OnDrop` (default `"Drop"`) |
| `pickupEvent` | string | Event name sent on `OnPickup` (default `"Pickup"`) |

On `OnPickup`, it also takes network ownership of `targetBehaviour.gameObject` and disables its own `pickupable` flag (so the player can't accidentally re-grab the transferer object from their own hand).
