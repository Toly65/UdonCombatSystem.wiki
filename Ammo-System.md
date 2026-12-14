# Ammo System

UCS can run with or without reserve ammo.

- **Without an ammo inventory** (the default), every magazine a player takes from the belt or a reload is full. Spare ammo is effectively infinite; only the rounds in the gun matter.
- **With an ammo inventory**, each player has a reserve of rounds per ammo type. Magazines are filled from that reserve, leftover rounds go back into it, and a player with an empty reserve cannot reload.

The reserve lives in one `UCS_AmmoInventory` object in the scene. It is **local**: every player has their own counts, nothing is synced, and counts reset when the player rejoins.

For the script-level API see [Script Reference: Magazines](Script-Reference-Magazines#ucs_ammoinventory).

---

## How ammo moves

| Action | What happens to the reserve |
|---|---|
| Grab the preview mag from the hip belt (VR) | The mag is filled with up to its capacity from the reserve, and that amount is taken out. |
| Reload (desktop key, or a gun that spawns a mag into its socket) | Same: the new mag is filled from the reserve. With an empty reserve the desktop reload does nothing. |
| Eject a mag | Rounds left in the ejected mag go back to the reserve, and the dropped mag is emptied so it can't be banked twice. |
| Put a mag back on the belt | Its rounds go back to the reserve. |
| A mag returns to its pool (despawn timer, return bin) | Its rounds go back to the reserve. |
| Desktop player picks up a loose mag | It is banked straight into the reserve instead of being held. |
| Press Dispense on an Ammo Dispenser (desktop) | One full mag's worth of rounds is added to the reserve. In VR it pops out a full mag instead. |

The ammo in the gun itself (magazine plus chamber) is tracked by the gun, not the inventory. See [Gun Setup](Gun-Setup).

---

## Setup

1. Add an empty GameObject to the scene (the demo calls it `Ammo Inventory`) and give it a `UCS_AmmoInventory` component.
2. On every `UCS_MagPool` that should use reserve ammo, set **Ammo Inventory** to that object.
3. On the `UCS_MagBelt`, set **Ammo Inventory** to the same object. The belt fills mags from it and deposits returned mags into it.
4. Give players some starting ammo (next section).

[Check Setup](Check-Setup) flags any pool or belt you missed and can assign the inventory for you.

A pool with **Ammo Inventory** left empty keeps the old behaviour: its mags always spawn full. You can mix both in one world.

### Ammo type IDs

The reserve is keyed by a type ID string. By default a pool uses its **Mag Type ID** (for example `Pistol` or `Rifle`). Set **Ammo Inventory Type ID** on the pool to override it, for example to let two rifles with different magazines share one `556` reserve.

### Starting ammo

The inventory's **Ammo Type Ids** and **Ammo Counts** lists are the counts every player starts with. Fill them by hand, or:

1. Set **Prefill Mags Per Type** (default 5) on the inventory.
2. Click **Prefill From Scene Mag Pools** in its inspector.

That finds every `UCS_MagPool` in the open scene that points at this inventory and sets its ammo type to *Prefill Mags Per Type* x the pool's Max Ammo. Types already in the list are overwritten; types no pool uses are left alone. Run it again after adding a gun with a new mag type.

### VR belt readout

`UCS_BeltAmmoDisplay` is a small world-space label in front of the belt's holster that shows the reserve for the mag type on the belt, plus how many full mags that makes. It turns yellow below one full mag and red at zero. It hides when the belt has no ammo inventory or Unlimited Ammo is on. Desktop players use the HUD ammo panel instead (see [Health System Setup](Health-System-Setup#desktop-ammo-display)).

---

## Testing without the inventory

To test guns without running out of ammo, turn on **Unlimited Ammo** on the `UCS_AmmoInventory` rather than unwiring it.

While it is on:

- every ammo type reports plenty of ammo (9999), so reloads and belt grabs always give full mags;
- nothing is taken out of the reserve;
- rounds that would be returned are ignored, so switching it off restores the counts the player had before;
- the VR belt readout is hidden.

Ways to switch it:

| Method | How |
|---|---|
| Inspector | Tick **Unlimited Ammo** on the inventory. Saved with the scene, so it is on for everyone at start. |
| Desktop hotkey | Set **Unlimited Ammo Toggle Key** (for example `F1`). `None` disables the hotkey. |
| World button | Point a UI Button (or any `SendCustomEvent`) at the inventory with `_ToggleUnlimitedAmmo`, `_EnableUnlimitedAmmo` or `_DisableUnlimitedAmmo`. |
| Play mode | The inventory's inspector shows **Enable / Disable Unlimited Ammo** and **Reset To Starting Ammo** buttons. |

`_ResetToStartingAmmo` puts every type back to the counts the inventory had when it started. It is handy on a round-reset button.

> Remember to untick **Unlimited Ammo** before publishing if the world should have limited ammo.

### Removing the inventory completely

Delete the `UCS_AmmoInventory` object (or clear **Ammo Inventory** on every `UCS_MagPool` and on the `UCS_MagBelt`). Mags then always spawn full, and desktop pickups and dispensers fall back to handing out loose mags.

While an inventory exists, [Check Setup](Check-Setup) warns about every pool or belt that is not wired to it, with an **Assign** button to fix it. So either wire everything or remove the inventory object; a half-wired scene gives some mag types limited ammo and others infinite.
