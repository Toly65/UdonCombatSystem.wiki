# Udon Combat System (UCS)

Tired of point-and-click gunfights? Want guns that feel like actual guns in VRChat?

UCS is a modular, VR-physical combat system for VRChat worlds built with Udon/UdonSharp. Inspired by Boneworks and Bonelab, it supports fully interactive weapons with manual magazine reloading, slide-racking, hit detection, health systems, and hit effects — all networked and synced across players.

Players can pick up and fire guns with semi-auto, full-auto, burst, and safe fire modes; reload physically by ejecting spent mags, grabbing fresh ones from a hip belt, inserting them, and racking the slide; fight with hitscan (raycast), simulated ballistic (travel time, bullet drop, tracers), or physical projectile weapons; hear bullets whizz past and gunshots arrive at the speed of sound; and take/deal damage through a flexible team-aware hitbox and health system with distance-based hitbox LODs, a damage vignette, hit effects, and configurable death behaviour. Desktop players get a screen-fitted HUD with a health bar and ammo counter.

## Installing UCS

1. Add the VPM listing to [VRChat Creator Companion](https://vrchat.com/home/download): [Add Repo](https://toly65.github.io/vpm/add-repo.html)
2. Add "Udon's Combat System" to your world project from the Creator Companion.
3. Open your world scene in Unity and continue with [Getting Started](Getting-Started).

Need help or want to report a bug? Join the Discord: [https://discord.gg/cvF8JEhrq7](https://discord.gg/cvF8JEhrq7)

## Getting Started

New to UCS? Start here, in order:

1. [Getting Started](Getting-Started) — install the package and drop in the core combat prefab.
2. [Health System Setup](Health-System-Setup) — set up player health, hitboxes, teams, death handling, damage feedback, and the health bar and ammo UI.
3. [Gun Setup](Gun-Setup) — configure the included G17 (one-handed) and M4 (two-handed) gun prefabs, choose a bullet mode, or build your own.
   - [Arcade Gun Setup](Arcade-Gun-Setup): the simpler arcade versions, reloaded by a key, a VR gesture or automatically.

## Guides

- [Spawners and Pools](Spawners-and-Pools): the Gun Spawner menu, dispensers, return bin, pool item rules and item icons.
- [Ammo System](Ammo-System): reserve ammo per player, how mags fill and refund, starting ammo, and the Unlimited Ammo testing toggle.
- [Stow Hotbar](Stow-Hotbar): the desktop HUD strip showing what is in the player's stow points.
- [Check Setup](Check-Setup): a window that lists what is missing or miswired in your scene, guns included.

## Script Reference

For creators extending UCS or writing custom guns, hitboxes, or effects:

- [Script Reference: Guns](Script-Reference-Guns) — `UCS_BaseGun`, `UCS_MagFedGun`, `UCS_ArcadeGun`, `UCS_ComplexGun`, slide/socket/grip helper scripts, the firing pipeline (raycast, simulated and rigidbody bullets), bullet audio, and [spawning guns from a pool](Script-Reference-Guns#spawning-guns-from-a-pool).
- [Script Reference: Magazines](Script-Reference-Magazines) — `UCS_Mag`, `UCS_MagPool`, `UCS_MagBelt`, `UCS_MagBeltTrigger`, `UCS_MagPickup`, `UCS_AmmoInventory`.
- [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health) — `UCS_Hitbox`, `UCS_PlayerHitbox`, `UCS_PlayerHealthObjectBase`, `UCS_HitboxUpdater`, health bar and ammo UI, LOD system, damage vignette, teams, and damage types.
- [Script Reference: Effects and Projectiles](Script-Reference-Effects-and-Projectiles) — `UCS_HitEffectsPool`, `UCS_HitEffectBase`, `UCS_ProjectileManager`, simulated projectiles and tracers, and the `UCS/DamageVignette` shader.
- [Script Reference: Death Handlers](Script-Reference-Death-Handlers) — `UCS_DeathHandlerBase`, `UCS_TeleportDeathHandler`, `UCS_LegacyRagdollDeathHandler`, `UCS_StationDeathHandler`.

