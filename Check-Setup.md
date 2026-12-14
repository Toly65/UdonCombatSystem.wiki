# Check Setup

**Tools > UCS > Check Setup** opens a window listing what is missing or miswired in the open scene. It is the quickest way to find out why a gun won't fire, a magazine won't load or the stow hotbar is empty. Run it after dropping in prefabs or editing references, and press **Check again** after you fix something.

Each line has a **Select** button that selects the object, and some lines have a one-click fix. Red lines are things that stop a feature working; yellow lines are things that probably aren't what you meant. When several copies of a pooled gun share the same problem, they fold into one line ending in "and N more like it".

The checker lives in the combat system package and also checks the stow system, since the combat system depends on it. The stow system has no checker of its own.

## What it checks

### Guns (every gun)

- A **Muzzle Point** (or filled-in Muzzle Points when Multiple Barrels is on).
- A VRC pickup on the gun or its children, and a `UCS_PickupEventTransferer` on it.
- A Projectile Manager when Use Projectiles is on.
- Rounds Per Minute above 0, and Magazine Size above 0 on mag-fed guns.
- A Fire Sound, and a Barrel Audio Source to play it.

### Complex (mag-fed) guns

- A Gun Pickup assigned.
- A **Mag Socket** whose Gun field points back at this gun, with a Mag Socket Anchor that points back at the socket, and the same **Mag Belt** as the gun.
- A **Mag Belt** and a **Required Mag Pool** (unless Infinite Magazine is on). A missing belt is only a warning, since the belt is used by VR players.
- The belt's Hip Bone and Magazine Holster Point, and that its requested mag type matches the pool's.
- That the gun's Magazine Size matches how much the pool's mags hold.
- The **Slider Handler** pointing back at the gun, sharing its Slide Phys Bone, and having a Physbone Poller (pointing back at it) and a Gun Animator.
- Two-handed managers having both grips and the same belt.

### Magazines

- Mag Belt Triggers with a Mag Belt.
- Mag Pools with a Mag Type Id and a Pool Example.
- Mags with a Mag Pool (the one they sit under) and a Mag Pickup Root.
- Mag Pickups with their Mag and VRC Pickup.

### Stow system and hotbar

- A stow manager with no stow points, with a different number of keys than points, with a blank slot, or using a key outside 1 to 0.
- A **Desktop Key Poller** present when there is a stow manager.
- A [stow hotbar](Stow-Hotbar) present (with a **Create HUD** fix), not duplicated, wired to a stow manager, and with its templates intact.
- A health manager with an Ammo Panel assigned.

### Pools and stowables

- Pools without an **Item Icon** (with a **Bake Icon** fix when the pool has objects) or without an **Item Name**. See [Spawners and Pools](Spawners-and-Pools).
- Stowable items with no Pickup Visual Root or Stowable Pickup, or with several stowable pickups sharing one root.

### UdonSharp

- Scripts with no UdonSharp program asset, or with no Udon behaviour behind them. Either one means the script silently does nothing at runtime.

## If it reports something you didn't expect

The checks encode how the shipped prefabs are wired. If you have deliberately built something different, such as a gun with its belt assigned at runtime, a yellow line is only a note. Red lines are worth fixing before you build.
