# Script Reference: Death Handlers

> For developers extending the system. Documents `UCS_DeathHandlerBase` and the three included death handler implementations. See [Health System Setup](Health-System-Setup) for the lay-user setup and recommendation between handlers.

---

## Class Hierarchy

```
UdonSharpBehaviour
  └── UCS_DeathHandlerBase          (abstract-ish base — respawn point selection)
        ├── UCS_TeleportDeathHandler        (teleport to death box, then respawn point — recommended)
        ├── UCS_LegacyRagdollDeathHandler   (VRChat legacy Combat API ragdoll + respawn — not recommended, platform API is unreliable)
        └── UCS_StationDeathHandler         (empty stub — meant to force a death animation via a VRChat Station, not yet implemented)
```

`UCS_PlayerHealthObjectBase.TryHandleDeath()` calls `_deathHandler.HandlePlayerDeath(VRCPlayerApi)` once when a player's synced health reaches 0, then schedules `RespawnRestoreHealth()` after `respawnDelaySeconds`.

---

## Script Reference

### UCS_DeathHandlerBase

**File**: `Runtime/Scripts/DeathHandlers/UCS_DeathHandlerBase.cs`

Base class providing shared respawn-point selection logic. Subclass this to implement custom death behaviour (ragdoll, teleport, custom animation, round-based spectate, etc).

| Field | Type | Description |
|---|---|---|
| `validRespawnTransforms` | Transform[] | Candidate respawn points |
| `pickRandomRespawn` | bool | If true, `GetRespawnTransform()` picks randomly from the array |
| `specificRespawnIndex` | int | Index used when `pickRandomRespawn` is false (clamped to array bounds) |

| Method | Description |
|---|---|
| `HandlePlayerDeath()` | Virtual, empty by default. No-argument overload — implementations typically resolve `Networking.LocalPlayer` and forward to the `VRCPlayerApi` overload. |
| `HandlePlayerDeath(VRCPlayerApi player)` | Virtual, empty by default. Override to implement the actual death behaviour for a specific player. |
| `SetRespawnTransform(Transform)` | Sets an explicit override respawn point that takes priority over the array (pass `null` to clear it). |
| `SetRandomRespawn(bool)` | Toggles `pickRandomRespawn` at runtime. |
| `GetRespawnTransform()` | Virtual. Returns the override transform if set, otherwise a random or specific-index pick from `validRespawnTransforms` (or `null` if the array is empty). |

---

### UCS_TeleportDeathHandler

**File**: `Runtime/Scripts/DeathHandlers/UCS_TeleportDeathHandler.cs` | **Inherits**: `UCS_DeathHandlerBase` | **Sync**: `NoVariableSync`

Simple, dependency-free death handling: optionally teleports the player to a "death box" location (e.g. below the map, out of the arena) for a delay, then teleports them to a resolved respawn point. Because `VRCPlayerApi.TeleportTo` only affects the local player when called locally, this handler only actually moves the **local** player when it's their own death being handled — each client teleports itself.

| Field | Type | Description |
|---|---|---|
| `useDeathBox` | bool | If enabled, teleport to `deathBoxTransform` first before respawning |
| `deathBoxTransform` | Transform | Where the player is teleported immediately on death |
| `respawnDelaySeconds` | float | Seconds after death before teleporting back to the respawn point |

| Method | Description |
|---|---|
| `HandlePlayerDeath()` | Resolves `Networking.LocalPlayer` and forwards to the `VRCPlayerApi` overload. |
| `HandlePlayerDeath(VRCPlayerApi player)` | If `useDeathBox` and a death box transform is set: teleports there immediately and schedules `TeleportToSpawn()` after `respawnDelaySeconds`. Otherwise teleports straight to the respawn point. |
| `TeleportToSpawn()` | Resolves `Networking.LocalPlayer` and teleports them to `GetRespawnTransform()`. Called automatically after the delay. |

**Recommended default** for most worlds — simple, robust, and doesn't depend on VRChat's legacy combat API.

---

### UCS_LegacyRagdollDeathHandler

**File**: `Runtime/Scripts/DeathHandlers/UCS_LegacyRagdollDeathHandler.cs` | **Inherits**: `UCS_DeathHandlerBase` | **Sync**: `NoVariableSync`

Uses VRChat's built-in legacy Combat API (`VRCPlayerApi.CombatSetup`, `CombatSetDamageGraphic`, `CombatSetMaxHitpoints`, `CombatSetRespawn`, `CombatSetCurrentHitpoints`) to trigger the platform's native ragdoll-and-respawn behaviour when a player dies.

| Field | Type | Description |
|---|---|---|
| `respawnOnDeath` | bool | Passed to `CombatSetRespawn` — whether the platform should auto-respawn the player |
| `respawnDelaySeconds` | float | Passed to `CombatSetRespawn` as the respawn delay |
| `overrideDamageGraphic` | GameObject | A non-null empty GameObject used to suppress VRChat's default damage vignette (see implementation note below) |

| Method | Description |
|---|---|
| `HandlePlayerDeath()` | Resolves `Networking.LocalPlayer` and forwards to the `VRCPlayerApi` overload. |
| `HandlePlayerDeath(VRCPlayerApi player)` | Broadcasts `ApplyNetworkedDeath(player.playerId)` to all clients via network event. |
| `ApplyNetworkedDeath(int playerId)` | `[NetworkCallable]`. Resolves the player by ID and calls `CombatSetRespawn(...)` then `CombatSetCurrentHitpoints(0)` — this is what actually triggers VRChat's native ragdoll/respawn behaviour for that player on every client. |

**Implementation notes baked into `Start()`** (`InitializeLegacyCombatSystem`):

- `CombatSetup()` **must** run before any other `Combat*` call — every other call is silently a no-op until the combat helper exists.
- Passing `null` to `CombatSetDamageGraphic` does **not** suppress the damage vignette — in-editor/ClientSim, a null graphic makes VRChat fall back to its stock `VRCPlayerVisualDamage` prefab, whose script gets destroyed on spawn and can never fade the vignette out, leaving it stuck on screen. The handler works around this by passing a non-null **empty** GameObject instead, so nothing visible ever displays.
- Max hitpoints is set to a fixed 100 via `CombatSetMaxHitpoints(100f)` regardless of `UCS_PlayerHealthObjectBase.maxHealth` — if you change `maxHealth`, keep this in sync or that mismatch will affect the platform's own damage vignette scaling (UCS's own health/UI numbers are unaffected since they're tracked independently).

**Not recommended in practice.** VRChat's legacy Combat API is old and, by most accounts, poorly maintained at this point — behaviour like the ragdoll trigger and damage vignette is inconsistent across clients/platforms, which is why this handler already has to work around one broken case (the stuck vignette, above) and may hit others. It's kept in the package for completeness / for worlds that specifically want the native ragdoll look, but `UCS_TeleportDeathHandler` is the more dependable choice for anything you plan to ship.

---

### UCS_StationDeathHandler

**File**: `Runtime/Scripts/DeathHandlers/UCS_StationDeathHandler.cs`

> **Empty stub.** The entire implementation is:
> ```csharp
> public class UCS_StationDeathHandler : UdonSharpBehaviour
> {
>     void Start() { }
> }
> ```
> It doesn't even inherit from `UCS_DeathHandlerBase`, and does nothing on death. The intent is for this to use a VRChat Station to force the player into a proper death animation/pose (visibly "killing" the avatar rather than just teleporting or ragdolling it) — similar to how a seat/sit station takes over a player's pose — but that logic hasn't been implemented yet. **Do not assign this as a Death Handler expecting any death behaviour today.**
>
> Of the three handlers, [`UCS_TeleportDeathHandler`](#ucs_teleportdeathhandler) is the recommended one to actually use — see [Health System Setup](Health-System-Setup).
