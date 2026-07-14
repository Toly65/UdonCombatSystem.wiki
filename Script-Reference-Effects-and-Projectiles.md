# Script Reference: Effects and Projectiles

> For developers extending the system. Documents the pooled hit-effect and projectile systems used by [Script Reference: Guns](Script-Reference-Guns).

---

### UCS_HitEffectsPool

**File**: `Runtime/Scripts/HitEffects/UCS_HitEffectsPool.cs` | **Sync**: `None`

Self-contained object pool for any GameObject — used for hit decals, bullet sparks, or any other one-shot VFX. Grows automatically (doubling) when every pooled instance is in use. See [Health System Setup](Health-System-Setup) and `Prefabs/HitSparkPoolExample.prefab` for a working example.

| Field | Type | Description |
|---|---|---|
| `Prefab` | GameObject | The prefab to pool |
| `PoolParent` | Transform | Parent Transform for pooled instances (uses this object's own transform if null) |
| `InitialPoolSize` | int | Number of instances created on `Start()` (default 4) |

| Method | Description |
|---|---|
| `AcquireInstance()` | Returns an inactive pooled instance, activates it, and calls `Initialize(this)` on its `UCS_HitEffectBase` component (if present) before returning it. Grows the pool (doubling) if none are free. |

`UCS_BaseGun.BulletRaycast` calls this on both `HitEffectsPool` (decal) and `BulletSparkPool` (spark) whenever a raycast connects — see the firing pipeline in [Script Reference: Guns](Script-Reference-Guns).

---

### UCS_HitEffectBase

**File**: `Runtime/Scripts/HitEffects/UCS_HitEffectBase.cs`

Per-instance behaviour for a pooled hit effect. Handles returning itself to its originating pool automatically after a configured lifetime, so gun code never has to manually deactivate hit effects.

| Method | Description |
|---|---|
| `Initialize(UCS_HitEffectsPool pool)` | Called by `UCS_HitEffectsPool.AcquireInstance()` immediately after activation. Starts the auto-return timer. |

If you write a custom hit-effect prefab, add a component subclassing `UCS_HitEffectBase` (or attach the base class if its default timer behaviour is sufficient) so it returns to the pool instead of running forever or requiring manual cleanup.

---

### UCS_ProjectileManager

**File**: `Runtime/Scripts/Guns/Base/UCS_ProjectileManager.cs`

Object pool for physical projectile GameObjects (each expected to carry a `Rigidbody`). Used by `UCS_BaseGun.FireGun()` when `UseProjectiles` is enabled instead of (or alongside) hitscan raycasting.

| Field | Type | Description |
|---|---|---|
| `ProjectilePrefab` | GameObject | The projectile prefab — should have a `Rigidbody` |
| `ProjectilePoolParent` | Transform | Parent for pooled instances (uses this object's own transform if null) |
| `InitialPoolSize` | int | Starting pool size (default 8) |

| Method | Description |
|---|---|
| `AcquireProjectile()` | Returns an inactive pooled projectile GameObject and activates it. Grows the pool (doubling) if none are free. |
| `SpawnProjectile(Vector3 position, Vector3 direction, float speed)` | Acquires a projectile, places and orients it at `position`/`direction`, and sets its `Rigidbody.velocity = direction * speed`. Returns the spawned GameObject (or null if no prefab is assigned). |

Projectile GameObjects are responsible for their own hit detection/damage and returning themselves to inactive state when done — `UCS_ProjectileManager` only handles pooled spawning, not collision logic. If you build custom projectiles, model any additional payload behaviour (e.g. explosive radius, a `UCS_Hitbox.HitEvent` call on collision) inside the projectile prefab itself.
