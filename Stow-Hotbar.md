# Stow Hotbar

> **No coding required.** The stow hotbar is a desktop HUD strip along the top of the screen that shows what is in the player's stow points. It reads the companion [Udon Stow System](https://github.com/Toly65/Udon-Stow-System/wiki), so that package must be installed (the combat system depends on it, so it already is). VR players don't see it, since their stow points are physical.

## What players see

- One semi-transparent tile per **key**. Each tile has the item's icon, a small circle in the top-right showing the slot's size, and the key to press in the bottom-left.
- Slots that share a key form a **column**. Collapsed, a column shows one tile: the item most recently stowed or cycled to. While a player uses that key, the column drops down to show every slot in it, and the slot in front of them is lit with a green key.
- An item with no icon shows the first letter of its name instead.
- Tapping a key brings the slot in front of the player for a moment (see **Display Linger Seconds** in the [stow setup](https://github.com/Toly65/Udon-Stow-System/wiki/Setup)), so they can tap, then click the item.

## Setting it up

`Combat System Setup.prefab` already contains the hotbar, wired to the prefab's stow points, so for most worlds there is nothing to do.

To add or rebuild it in another scene:

1. The scene needs the health system (the ammo counter's canvas) and a stow manager with its stow points assigned.
2. Choose **Tools > UCS > Create Stow HUD**.
3. It builds the hotbar under the ammo panel's canvas, using the same panel look, and wires it to the scene's stow manager. Running it again replaces the old hotbar instead of adding another.

Inside the Combat System Setup prefab instance, the menu rebuilds the hotbar in the prefab itself rather than adding overrides to the instance.

### Moving and resizing

Select `StowHud` under the health system's canvas. Its **Anchored Position** sets where it sits. The default tucks it level with the top of VRChat's own desktop HUD, which lives in the corners. Tile size is set on the tile template inside it.

## With several stow layouts

If the world lets players pick a stow layout with a `StowLayoutSwitcher` (see the [stow system's Layout Switcher page](https://github.com/Toly65/Udon-Stow-System/wiki/Layout-Switcher)), the hotbar should follow it:

1. Select `StowHud` and assign the switcher to its **Switcher** field.
2. On the switcher, add the `StowHud` to **Changed Event Targets**.

After each switch the hotbar rebuilds its columns and tiles for the new layout. Without this it keeps showing the layout it started with.

## Where the icons come from

The hotbar reads each stowed item's `StowableManager`: its **Stow Icon** and **Stow Name**. For pooled guns and grenades, the pool supplies them from its **Item Icon** and **Item Name**, so you set the icon once per pool. See [Item icons](Spawners-and-Pools#item-icons).

Items that aren't pooled can set **Stow Icon** and **Stow Name** on their own `StowableManager`.

## It isn't showing, or looks wrong

Run **Tools > UCS > Check Setup**. It reports a stow manager with no stow points (the usual cause of an empty hotbar), a missing or duplicate hotbar, an unassigned stow manager on the hotbar, and pools without icons. See [Check Setup](Check-Setup).

| Symptom | Likely cause |
|---|---|
| No hotbar at all | VR user, no stow manager or stow points, or the hotbar object missing. |
| Two hotbars on top of each other | A duplicate `StowHud` from rebuilding on a prefab instance. Delete the extra one. |
| Tiles show a letter, not an icon | The pool has no Item Icon, or the item isn't in a pool. |
| Hotbar shows the old layout after switching | The HUD's Switcher isn't assigned, or the HUD isn't in the switcher's Changed Event Targets. |
| A column never expands | Its slots don't share a number key. Check the stow manager's key list. |
