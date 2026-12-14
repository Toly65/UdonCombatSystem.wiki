# Script Reference: Magazines

> For developers extending the system or interfacing with UCS's magazine/ammo pipeline.

See also [Script Reference: Guns](Script-Reference-Guns) for how `UCS_ComplexGun` and `UCS_MagSocket` consume these scripts, and [Gun Setup](Gun-Setup) for the lay-user setup flow.

---

## Magazine System Overview

Each gun declares an accepted mag type ID string (via its `UCS_MagPool`, e.g. `"Pistol"`, `"Rifle"`). Magazines and pools sharing that ID are compatible; mismatched IDs are rejected at insertion.

```
UCS_MagPool  (wraps a VRCObjectPool-style child pool)
  │  magTypeId = "Pistol"
  │  maxAmmo   = 17
  │
  ├─ spawns ──► UCS_Mag  (one per pool slot, pre-instantiated as children)
  │               currentAmmo (synced)
  │               isHeld / isSocketed / isInUse state
  │               lifetimeAfterNonInteraction (auto-despawn when dropped and forgotten)
  │
  └─ consumed by ──► UCS_MagBelt    (presents a preview mag at the hip holster)
                      UCS_MagSocket (accepts a mag into the gun)
                        └─ notifies ──► UCS_ComplexGun.OnMagazineInserted()
                                          CurrentAmmo = mag.GetCurrentAmmo()
                                          slideCycleNeedsChamber = true
```

When a magazine is ejected (`UCS_MagSocket.EjectMag()`), the gun's remaining `CurrentAmmo` is transferred back into the mag via `UCS_ComplexGun.TransferAmmoToMag()`. Dropped mags auto-return to the pool after `lifetimeAfterNonInteraction` seconds (default 30s), or immediately if dropped near a `UCS_MagBeltTrigger` holster zone.

### Ammo Inventory

`UCS_AmmoInventory` is an optional per-player reserve keyed by type ID string. `UCS_MagBelt.OnMagPickedUpFromBelt` fills a preview mag from the inventory (and consumes that amount) when the player grabs it; `UCS_MagSocket` spawns reload mags through `UCS_MagPool.AcquireMagWithInventory`; ejected mags, mags returned to the belt and `UCS_MagPool.ReturnMagToPool(UCS_Mag)` deposit their remaining rounds back. See [Ammo System](Ammo-System) for setup, the full flow and the testing toggle. `UCS_MagInventory` is an empty subclass of `UCS_AmmoInventory` — same behaviour, just a distinct type name for use where a semantically-named field is clearer.

---

## Script Reference

### UCS_Mag

**File**: `Runtime/Scripts/Guns/MagFed/Mags/UCS_Mag.cs` | **Sync**: `Manual`

Data and state for a single magazine instance. Tracks ammo count (synced), held/socketed/in-use state, and manages its own lifetime (auto-return to pool when dropped and uncollected).

| Field | Type | Description |
|---|---|---|
| `magPool` | UCS_MagPool | The pool this mag belongs to |
| `lifetimeAfterNonInteraction` | float | Seconds before auto-despawn once dropped (default 30) |
| `ammoInventory` | UCS_AmmoInventory | Optional inventory reference (currently informational; the belt/pool drive actual inventory draws) |
| `magPickupRoot` | GameObject | Root GameObject holding the `VRC_Pickup`/`UCS_MagPickup` — toggling this enables/disables grabbability |
| `magPickupVisual` | GameObject | The visible mesh — can be hidden independently of the pickup root (e.g. hidden while socketed but still grabbable) |

Synced fields: `magId` (int, -1 when unassigned/pooled), `syncedInUse`, `currentAmmo`, `syncedPickupRootActive`, `syncedPickupVisualActive`, `syncedSocketed`.

| Method | Description |
|---|---|
| `GetMagId()` / `SetMagId(int)` | Unique ID assigned by the pool on spawn, used to resolve the same mag instance across clients. |
| `GetCurrentAmmo()` / `SetCurrentAmmo(int)` | Ammo count, clamped to `GetMaxAmmo()`. Serializes if owner. |
| `GetMaxAmmo()` | Returns max ammo from the owning pool's definition (falls back to 1 if no pool). |
| `GetMagTypeId()` | Returns the type ID string from the pool. |
| `IsHeld()` / `SetHeld(bool)` | Whether a player is currently holding the mag pickup. |
| `IsSocketed()` / `SetSocketed(bool)` | Whether the mag is currently inserted in a gun. Also toggles pickup rigidbody gravity/kinematic state and visual visibility. |
| `SetSocket(UCS_MagSocket)` / `ClearSocket()` / `GetSocket()` | Track which socket currently holds this mag. |
| `IsInUse()` / `SetInUse(bool)` | Whether this mag slot is actively "spawned" (vs. sitting idle in the pool). |
| `Pickup()` / `Drop()` | Called by `UCS_MagPickup` on grab/release; `Drop()` schedules `DespawnIfExpired`. |
| `MarkDropped()` | Records drop time and schedules despawn; also handles auto-return-to-belt if `SetReturnToPool` was previously called and the mag is still near the holster. |
| `SetReturnToPool(pool, holsterPoint, maxDistance)` / `ClearReturnToPool()` | Registers/clears an auto-return-to-belt-on-drop rule (set by `UCS_MagBeltTrigger`). |
| `ResetForPool()` | Resets all state for reuse — clears ID, refills ammo to max, hides pickup/visual, restores default physics. Called before a mag is considered "in the pool" again. |
| `SetPickupUseGravity(bool)` / `SetPickupKinematic(bool)` | Direct control of the pickup's `Rigidbody` physics state. |
| `GetMagPickup()` | Returns the cached `UCS_MagPickup` component from `magPickupRoot` (or children). |
| `GetPickupRootTransform()` | Returns `magPickupRoot.transform`, or this object's transform if no separate root is set. |

---

### UCS_MagPool

**File**: `Runtime/Scripts/Guns/MagFed/Mags/UCS_MagPool.cs` | **Sync**: `NoVariableSync`

Manages a fixed set of pre-instantiated `UCS_Mag` children (found by scanning `transform` children on enable/start), gating spawns by type ID and handling ammo initialization. The custom Inspector has a **Generate Pool** button that populates the pool's children automatically from an example prefab.

| Field | Type | Description |
|---|---|---|
| `magTypeId` | string | Identifies compatible mag types (e.g. `"Pistol"`) |
| `maxAmmo` | int | Maximum ammo per magazine (minimum 1) |
| `ammoInventory` | UCS_AmmoInventory | Optional inventory to draw/deposit ammo |
| `ammoInventoryTypeId` | string | Overrides `magTypeId` for inventory lookups if set |
| `poolExample` | GameObject | Template prefab used by **Generate Pool** |
| `poolSize` | int | Number of child instances to generate |

| Method | Description |
|---|---|
| `GetMagTypeId()` / `GetMaxAmmo()` | Pool definition accessors. |
| `AcquireFullMag(VRCPlayerApi owner)` | Spawns a fully-loaded magazine, owned by `owner` if given. Used when the pool has no `ammoInventory`, and by dispensers in VR. |
| `AcquireMag()` | Convenience wrapper for `AcquireFullMag(null)`. |
| `AcquireMagWithInventory(VRCPlayerApi owner)` | Spawns a magazine whose ammo is drawn from `ammoInventory` (capped at `maxAmmo` and at what's available). Returns null when the reserve is empty. `UCS_MagSocket` uses this whenever the pool has an inventory. |
| `AcquireMagWithAmmo(int)` | Spawns a magazine with a specific ammo count. |
| `FindActiveMagById(int)` | Locates a currently-in-use mag by its assigned `magId` (used to resolve synced state across clients). |
| `FindActiveMagNear(Vector3, float)` | Locates a currently-in-use mag near a world position (fallback resolution path). |
| `ReturnMagToPool(GameObject)` / `ReturnMagToPool(UCS_Mag)` | Takes local ownership, deposits remaining ammo to the inventory (if any), and resets the mag via `ResetForPool()`. |

---

### UCS_MagBelt

**File**: `Runtime/Scripts/Guns/MagFed/Mags/UCS_MagBelt.cs` | **Sync**: `NoVariableSync`

Hip-mounted holster that tracks the local player's hip bone every `PostLateUpdate()` and presents a preview magazine at a holster point. Auto-scales with avatar eye height and can be mirrored for left-handed setups.

| Field | Type | Description |
|---|---|---|
| `BeltHipBone` | Transform | Driven every frame to match `HumanBodyBones.Hips` position (and yaw, or full rotation) |
| `MagazineHolsterPoint` | Transform | Where the preview mag appears |
| `ammoInventory` | UCS_AmmoInventory | Fills the preview mag from inventory when it's picked up |
| `requestedMagTypeId` | string | The mag type currently being presented (set via `SetRequestedMagSource`) |
| `flipBelt` | bool | Mirror the belt for a left-handed setup |
| `UseFullHipRotation` | bool | Match the hip's full rotation vs. yaw-only (yaw-only is more stable for most avatars) |

| Method | Description |
|---|---|
| `SetRequestedMagSource(typeId, pool)` | Called by `UCS_ComplexGun.Pickup()` — sets which pool/type to present at the holster and spawns a preview mag. |
| `ClearRequestedMag()` | Called on drop — removes the preview mag and clears the pool reference. |
| `RequestMagType(string)` | Internal — returns any existing preview mag to the pool and spawns a fresh preview of the requested type. |
| `OnMagPickedUpFromBelt(UCS_Mag)` | Called when the player grabs the preview mag — fills it from `ammoInventory` (consuming that amount) and schedules a replacement preview. |
| `ReturnMagToBelt(UCS_Mag)` | Returns an unsocketed mag to its pool and respawns the preview. |
| `IsMagCloseToHolster(mag, maxDistance)` | Distance check used by `UCS_MagBeltTrigger`. |
| `GetMagazineHolsterPoint()` | Returns the holster Transform. |

---

### UCS_MagBeltTrigger

**File**: `Runtime/Scripts/Guns/MagFed/Mags/UCS_MagBeltTrigger.cs`

Trigger-volume companion to `UCS_MagBelt` — detects when a held or dropped magazine enters/exits the holster zone (scaled by the local player's eye height) and marks it to auto-return to the belt's pool when dropped nearby, via `UCS_Mag.SetReturnToPool()`/`ClearReturnToPool()`.

| Field | Type | Description |
|---|---|---|
| `holsterReturnDistance` | float | Base distance (scaled by eye height) within which a dropped mag auto-returns |
| `magBelt` | UCS_MagBelt | The belt this trigger serves |

---

### UCS_MagPickup

**File**: `Runtime/Scripts/Guns/MagFed/Mags/UCS_MagPickup.cs` | **Sync**: `None` | **Requires**: `VRC_Pickup`

Sits on a mag's pickup root. Bridges `VRC_Pickup` events to `UCS_Mag` state, and controls whether the mag is currently grabbable (`pickupable`) based on socketed/held state — a socketed mag is only grabbable while the gun holding it is itself held by its owner.

| Field | Type | Description |
|---|---|---|
| `mag` | UCS_Mag | The mag this pickup represents |
| `magPool` | UCS_MagPool | Used for desktop drop-to-return-to-pool behaviour |
| `magPickup` | VRC_Pickup | Auto-found via `GetComponent` if left null |

| Method | Description |
|---|---|
| `SetGunHeld(bool)` | Updates whether the gun holding this (socketed) mag is currently held, affecting grabbability. |
| `OnPickup()` (VRC callback) | If the mag was socketed, tells the socket to eject it first; restores pickup physics; notifies the source belt if it came from one. |
| `OnDrop()` (VRC callback) | On desktop, may return the mag straight to its pool; otherwise marks it dropped and restores world-visible physics. |
| `Despawn()` | Resets the mag for pooling and returns it to its pool immediately. |

---

### UCS_AmmoInventory

**File**: `Runtime/Scripts/Guns/MagFed/Mags/UCS_AmmoInventory.cs`

Local (unsynced) ammo reserve keyed by an arbitrary type ID string, backed by parallel arrays (`ammoTypeIds`, `ammoCounts`) that grow as new type IDs are used. The serialized arrays are the starting counts. Includes a simple dirty-flag system for downstream systems (e.g. a UI) that want to know when to refresh. Setup and usage: [Ammo System](Ammo-System).

| Field | Type | Description |
|---|---|---|
| `ammoTypeIds` / `ammoCounts` | string[] / int[] | Starting reserve per type. Filled by the inspector's **Prefill From Scene Mag Pools** button, or by hand. |
| `unlimitedAmmo` | bool | Testing bypass: every type reports `UnlimitedAmmoCount` (9999), consumes succeed without changing counts, and deposits are ignored. |
| `unlimitedAmmoToggleKey` | KeyCode | Optional desktop hotkey that toggles `unlimitedAmmo`. `None` disables it. |
| `prefillMagsPerType` | int | Full mags per type written by **Prefill From Scene Mag Pools** (default 5). |

| Method | Description |
|---|---|
| `GetAmmoCount(ammoTypeId)` | Returns the current count for a type (0 if unknown, 9999 while unlimited). |
| `SetAmmoCount(ammoTypeId, count)` | Sets the count directly, clamped to ≥ 0, and marks it dirty. |
| `AddAmmo(ammoTypeId, amount)` | Adds to the count (creates the type slot if needed). Ignored while unlimited. |
| `ConsumeAmmo(ammoTypeId, amount)` | Subtracts if enough is available; returns false and makes no change otherwise. Always succeeds without subtracting while unlimited. |
| `IsUnlimitedAmmo()` / `SetUnlimitedAmmo(bool)` | Read or set the testing bypass. Changing it marks every type dirty. |
| `_ToggleUnlimitedAmmo()` / `_EnableUnlimitedAmmo()` / `_DisableUnlimitedAmmo()` | Event wrappers for UI Buttons and `SendCustomEvent`. |
| `_ResetToStartingAmmo()` | Restores every type to the counts captured at `Start`. |
| `MarkAmmoCountDirty(ammoTypeId)` / `IsAmmoCountDirty(ammoTypeId)` / `IsInventoryDirty()` / `GetDirtyVersion()` / `ClearDirtyFlags()` | Change-tracking helpers. |

`UCS_MagInventory` (`Runtime/Scripts/Guns/MagFed/Complex/UCS_MagInventory.cs`) is an empty subclass of this class with no additional members — use it interchangeably where a more specific type name is preferred.
