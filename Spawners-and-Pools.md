# Spawners and Pools

> **No coding required.** This page covers handing guns and grenades to players from a pool: the ready-made **Gun Spawner** menu, the single-item **dispenser**, the **return bin**, and the rules that return idle items. For writing your own spawner against the pool, see [Spawning guns from a pool](Script-Reference-Guns#spawning-guns-from-a-pool).

## The pieces

| Piece | What it is |
|---|---|
| `BulkPreOrderPool` | Holds a set of ready-made items (guns, grenades) and hands them out to players. Every spawner talks to one of these. |
| `UCS_PoolDispenser` | A button that gives the local player one item from a pool and pops it out at a spawn point. |
| `UCS_PoolSpawnerMenu` + `UCS_PoolSpawnerTile` | A world-space menu with one row per pool: icon, name, quantity selector, spawn and a "how many left" count. |
| `UCS_PoolReturnBin` | A trigger that sends a dropped item back to its pool. |
| `UCS_PoolItemRules` | Optional rules on a pool: return idle items, return a leaver's items, who may pick an item up. |

## The Gun Spawner prefab

`Prefabs/Gun Spawner/Gun Spawner.prefab` is a working menu that dispenses the M4, Glock 17, M67 frag, M84 flashbang and T13 impact grenade, with a return bin. The table, screen and bin are placeholder cubes, so swap in your own models.

1. Drag the prefab into your scene.
2. Replace the placeholder meshes with your own. Keep the menu, dispensers and bin objects, which carry the scripts.
3. Press play and use the menu to check it dispenses.

### Adding or removing an item

The menu reads three arrays that must stay in the same order: **Pools**, **Dispensers** (one `UCS_PoolDispenser` per pool, which is the spawn engine) and the tiles. Name and icon come from each pool, so they never need entering on the menu itself.

To add an item, build its pool (below), add a dispenser for it, then append the pool and dispenser to the menu's arrays. The menu makes a tile for each pool at start, reusing any tiles already under the **Tile Container** before copying the **Tile Prefab**.

## Setting up a pool

A `BulkPreOrderPool` on its own GameObject lists the items it manages.

| Field | Meaning |
|---|---|
| **Managed Objects** | The items, in slot order. They should start inactive. Every item should carry a `StowableManager` if it is meant to be holstered. |
| **Item Name** | Shown on the spawner tile and on the stow hotbar. Left empty, baking fills it from the first object's name (minus a trailing copy number). |
| **Item Icon** | The picture shown on the spawner tile and the stow hotbar. See [Item icons](#item-icons). |
| **Result Receivers** / **Notify Event Name** | Optional behaviours told when a reservation or spawn result lands for the local player. |
| **Retry Delay Seconds** / **Max Retries** | How long a request waits, and how many times it retries, if a master handover drops it. |

The pool never moves ownership around, so two players asking at once cannot be given the same item.

### Item icons

Each pool has an **Item Icon** sprite. You can set it three ways:

- **Bake Icon** under the field on the pool. It renders the pool's first object to a PNG in `Assets/ItemPreviews` and assigns it. The button greys out until the pool has objects, and reads "Re-bake Icon" once an icon exists.
- Press **Bake Icon** under Item Icon on the pool, or **Tools > UCS > Bake All Pool Icons** for every pool in the open scene.
- Assign your own sprite. A hand-made icon is never overwritten.

Icons that are still missing are baked automatically just before you enter play mode or build for VRChat, so an unset icon does not ship as a blank tile. This only reaches pools in open scenes; a pool inside a prefab you haven't opened needs the Bake Icon button.

At start a pool hands its Item Name and Item Icon to each item's `StowableManager`, which is how the [stow hotbar](Stow-Hotbar) knows what to draw. An icon set on the item itself wins over the pool's.

## The dispenser

`UCS_PoolDispenser` sits on the root of a dispenser prefab. Its `Button` child carries a `UCS_DispenserButton` and needs a collider, so players can Interact with it.

| Field | Meaning |
|---|---|
| **Pool** | The `BulkPreOrderPool` to draw from. |
| **Size** | Body width, height and depth in metres, used to place the item (the tooltip lists suggested values for a grenade, pistol and rifle). |
| **Spawn Point** | Where the item appears. Its forward is the direction the item pops out. Rotate it to orient the item (guns lie across the tray). |
| **Pop Speed** | How fast the item leaves. |
| **Button Visual**, **Button Travel**, **Dispense Audio** | Optional feedback while a dispense runs. |
| **Poll Seconds**, **Max Polls** | How often it checks the synced pool for the result, and how long it waits. |

When the pool is empty the dispenser recycles an item nobody is holding or has stowed. Grenades that are live or spent are left alone, since they return themselves after detonating.

## The return bin

`UCS_PoolReturnBin` is a trigger volume. List the pools it serves in **Pools**. A pickup dropped in goes back to the listed pool that owns it. Only the client that owns the pickup acts, so each item is returned once, and a stowed item is released from its holster first.

## Automatic returns and pickup rules

Put `UCS_PoolItemRules` on a pool's GameObject. The pickup scripts find it automatically, so there is nothing to wire.

| Field | Meaning |
|---|---|
| **Return When Idle**, **Idle Seconds** | Send an item back to the pool after it has sat unheld, unstowed and unmoved this long (default 300). |
| **Check Seconds**, **Moved Metres** | How often idle items are checked, and how far counts as "moved". |
| **Return On Player Left** | Return a leaving player's items and free their reservations. |
| **Swap Owner On Pickup** | If someone other than the dispenser's target picks an item up, hand it to them. Off keeps it with the dispenser. |
| **Owner Only Pickup** | Only the player the item was dispensed to can pick it up. Anyone else is made to drop it. |

## Checking your setup

**Tools > UCS > Check Setup** flags pools with no icon or name, items with missing stow references, and other pool problems. See [Check Setup](Check-Setup).
