# Getting Started

> **No coding required.** This page gets the core combat system into your world. From here, follow the links at the bottom to set up health and guns.

## Step 1 — Install the package

1. Install [VRChat Creator Companion](https://vrchat.com/home/download) if you haven't already.
2. Add the UCS VPM listing: [Add Repo](https://toly65.github.io/vpm/add-repo.html)
3. In Creator Companion, add "Udon's Combat System" to your world project.
4. Open the project in Unity and open the scene you want to add combat to.

## Step 2 — Drop in the Combat System Setup prefab

In the Project window, find `Packages/UdonCombatSystem/Prefabs/Combat System Setup.prefab` and drag it into your scene Hierarchy.

This prefab bundles the shared scaffolding that the rest of the system hangs off of, including:

- **Visual / attachment points** — bone-tracking sockets used to hold and stow equipment on the player.
- **PlayerStowSphere objects** — pickup/stow zones (this relies on the companion [Udon Stow System](https://github.com/Toly65/Udon-Stow-System)), with the [Stow Hotbar](Stow-Hotbar) for desktop players.
- **DesktopPoller** — helper that keeps desktop (non-VR) players working correctly with the rest of the system.

> Everything in this prefab is pre-wired. You generally don't need to open it up or reconfigure anything inside it — just make sure it's present in your scene.

## Step 3 — Add health and hitboxes

Combat needs someone to shoot at. Head to [Health System Setup](Health-System-Setup) to drag in `HealthSystem.prefab`, pick a hitbox detail level, set up teams, and choose a death handler.

> **Don't forget to assign a respawn point.** Whichever death handler you pick, it needs at least one spawn point Transform dragged into its **Valid Respawn Transforms** array, or dead players won't respawn anywhere sensible. See Step 4 of [Health System Setup](Health-System-Setup) for the exact fields.

## Step 4 — Add guns

Once players can take damage, add weapons. Head to [Gun Setup](Gun-Setup) to drag in the included G17 (pistol, one-handed) or M4 (rifle, two-handed) prefabs and configure fire mode, damage, and hit effects.

## Step 5: Check your setup

Run **Tools > UCS > Check Setup** at any point. It lists anything missing or miswired in the scene, guns and stow points included. See [Check Setup](Check-Setup).

## Where to go next

- [Health System Setup](Health-System-Setup)
- [Gun Setup](Gun-Setup)
- [Spawners and Pools](Spawners-and-Pools): hand guns and grenades to players.
- [Stow Hotbar](Stow-Hotbar): the stow HUD for desktop players.
- If something needs deeper customization, see the [Script Reference](Home#script-reference) pages.
