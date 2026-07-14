# Udon Combat System (UCS)

Tired of point-and-click gunfights? Want guns that feel like actual guns in VRChat?

UCS is a modular, VR-physical combat system for VRChat worlds built with Udon/UdonSharp. Inspired by Boneworks and Bonelab, it supports fully interactive weapons with manual magazine reloading, slide-racking, hit detection, health systems, and hit effects — all networked and synced across players.

Players can pick up and fire guns with semi-auto, full-auto, burst, and safe fire modes; reload physically by ejecting spent mags, grabbing fresh ones from a hip belt, inserting them, and racking the slide; fight with hitscan (raycast) or physical projectile weapons; and take/deal damage through a flexible team-aware hitbox and health system with hit effects and configurable death behaviour.

## Installing UCS

1. Add the VPM listing to [VRChat Creator Companion](https://vrchat.com/home/download): [Add Repo](https://toly65.github.io/vpm/add-repo.html)
2. Add "Udon's Combat System" to your world project from the Creator Companion.
3. Open your world scene in Unity and continue with [Getting Started](Getting-Started).

Need help or want to report a bug? Join the Discord: [https://discord.gg/cvF8JEhrq7](https://discord.gg/cvF8JEhrq7)

## Getting Started

New to UCS? Start here, in order:

1. [Getting Started](Getting-Started) — install the package and drop in the core combat prefab.
2. [Health System Setup](Health-System-Setup) — set up player health, hitboxes, teams, death handling, and health bar UI.
3. [Gun Setup](Gun-Setup) — configure the included G17 (one-handed) and M4 (two-handed) gun prefabs, or build your own.

## Script Reference

For creators extending UCS or writing custom guns, hitboxes, or effects:

- [Script Reference: Guns](Script-Reference-Guns) — `UCS_BaseGun`, `UCS_MagFedGun`, `UCS_ArcadeGun`, `UCS_ComplexGun`, slide/socket/grip helper scripts, and the firing pipeline.
- [Script Reference: Magazines](Script-Reference-Magazines) — `UCS_Mag`, `UCS_MagPool`, `UCS_MagBelt`, `UCS_MagBeltTrigger`, `UCS_MagPickup`, `UCS_AmmoInventory`.
- [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health) — `UCS_Hitbox`, `UCS_PlayerHitbox`, `UCS_PlayerHealthObjectBase`, `UCS_HitboxUpdater`, health bar UI trackers, LOD system, teams, and damage types.
- [Script Reference: Effects and Projectiles](Script-Reference-Effects-and-Projectiles) — `UCS_HitEffectsPool`, `UCS_HitEffectBase`, `UCS_ProjectileManager`.
- [Script Reference: Death Handlers](Script-Reference-Death-Handlers) — `UCS_DeathHandlerBase`, `UCS_TeleportDeathHandler`, `UCS_LegacyRagdollDeathHandler`, `UCS_StationDeathHandler`.

## External Tutorials

* [SparkyRiver's tutorial](https://www.youtube.com/watch?v=lrTGZMADlvo&t)
* [Zenshiro's tutorial](https://www.youtube.com/watch?v=SIDEkL55bC8&t)

These community tutorials contain some inaccuracies with the current version of the package — this wiki is maintained by the creator and has the most accurate, up-to-date information.
