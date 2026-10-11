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

`UCS_BaseGun.SpawnImpactEffects` calls this on both `HitEffectsPool` (decal) and `BulletSparkPool` (spark) whenever a raycast or simulated bullet hits something on `EffectLayers`. See the firing pipeline in [Script Reference: Guns](Script-Reference-Guns).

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

Object pool for physical projectile GameObjects (each expected to carry a `Rigidbody`). Used by `UCS_BaseGun` in **Rigidbody Projectile** bullet mode, in place of raycasting. For ordinary bullets, [simulated projectiles](#simulated-projectiles-and-tracers) give travel time and drop far more cheaply; reserve this for objects that should behave physically (grenades, rockets).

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

---

### Simulated projectiles and tracers

Simulated bullets are not a separate script: they live in `UCS_BaseGun` (**Simulated Projectile** bullet mode). Each bullet is a few array entries on the gun, stepped once per frame with one raycast covering that frame's travel. The full loop is documented under [Simulated projectile mode](Script-Reference-Guns#simulated-projectile-mode).

How they compare:

| | Raycast | Simulated | Rigidbody (`UCS_ProjectileManager`) |
|---|---|---|---|
| Work per shot | 2 raycasts, once | 1 raycast per frame while in flight | Activate a pooled GameObject |
| Cost while flying | None | One small Udon loop pass per bullet per frame | Physics simulation + collision callbacks |
| Objects per bullet | None | None (tracers are reused) | GameObject + Rigidbody + collider |
| Cost when idle | None | None (the loop stops) | None |
| Travel time / drop | No | Yes | Yes |
| Tunnelling at high speed | Impossible | Impossible | Needs continuous collision detection |

Cost grows with *bullets in flight × frames each one lives*. Most bullets hit something within a fraction of a second; the worst case is spraying into open sky, where every bullet lives its full Lifetime. **Lifetime** and **Max In Flight** cap that.

**Tracers** come from `TracerTemplate`, a world-space LineRenderer cloned once per in-flight slot the first time the gun fires (the template is then hidden). Each tracer stretches over the distance its bullet moved in the last frame, which reads as a motion streak, so its length grows with bullet speed and frame time. Only every `TracerEveryNthRound`-th round lights one up; the others still fly and hit normally. `Runtime/Materials/BulletTracer.mat` is an additive material that suits them. Each visible tracer is roughly one draw call.

---

### Damage vignette

**Files**: `Runtime/Shaders/DamageVignette.shader` (`UCS/DamageVignette`), `Runtime/Materials/DamageVignette.mat`

Fullscreen low-health overlay driven by `UCS_PlayerHealthObjectBase` (see [Local damage feedback](Script-Reference-Hitboxes-and-Health#local-damage-feedback)). No post-processing is involved, so it works the same for every player.

How it draws: the material sits on a Cube with **no collider**, scaled to 10000 so the camera is always inside its bounds and it's never culled. The vertex shader ignores the geometry and maps the cube's +Z face straight onto the screen (other faces are sent off-screen), so it covers each eye's view exactly in VR, regardless of FOV, and the screen on desktop. It uses `ZTest Always` in the Overlay queue, skips mirrors and the VRChat camera via `_VRChatMirrorMode` / `_VRChatCameraMode`, and draws nothing when `_Intensity` is 0.

It multiplies a damage texture over the screen (`Blend DstColor Zero`): white leaves the view untouched, darker areas darken it. The default texture is the legacy VRChat combat system's `damageGreyNoAlpha`, referenced from the VRChat SDK (`Packages/com.vrchat.base/.../Textures/`) rather than copied into UCS.

| Property | Description |
|---|---|
| `_MainTex` | Damage texture, white = clear. `damageGRNoAlpha` (same SDK folder) is the red version. |
| `_Intensity` | 0 = full health, 1 = near death. Set at runtime on a material instance; leave at 0 on the asset. |
| `_Contrast` | Darkness: the texture is raised to this power (default 2) |
| `_ZoomAtLowIntensity` | How far the texture is zoomed into its clear center at low intensity (default 0.45); it zooms out to 1 as intensity rises, so the veined frame closes in |
| `_MaskStart` | Radial mask start (default 0.3). The texture's flat grey only applies past this radius, so the effect stays at the edges instead of greying the whole view. |
