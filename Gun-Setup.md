# Gun Setup

> **No coding required.** This guide walks you through dropping a working gun into your VRChat world using the included prefabs.

UCS ships two gun prefabs, both built on `UCS_ComplexGun` — a Boneworks/Bonelab-style VR-physical reload where players manually eject magazines, grab fresh ones, insert them, and rack the slide to chamber a round:

| Prefab | Grip style | Use case |
|---|---|---|
| **G17 setup** (`Prefabs/Guns/G17 setup.prefab`) | One-handed | Pistols |
| **M4 setup** (`Prefabs/Guns/M4 setup.prefab`) | Two-handed | Rifles |

There's also `UCS_ArcadeGun`, described at the bottom — **it is currently a stub and not functional**, so don't build around it yet.

For developer-level detail on every script mentioned here, see [Script Reference: Guns](Script-Reference-Guns) and [Script Reference: Magazines](Script-Reference-Magazines).

---

## Step 1 — Find and duplicate a prefab

In the Project window, locate `G17 setup.prefab` or `M4 setup.prefab` under `Prefabs/Guns/`. Drag the one you want into your scene.

**Do not edit the original prefab asset directly** — duplicate it (Ctrl+D in the Hierarchy) or unpack it as a variant so your changes stay local to your world.

---

## Step 2 — Understand the hierarchy

### G17 (one-handed)

```
G17 setup                    ← VRC_Pickup + UCS_ComplexGun live here (root)
  └── Glock 17 / Gun+animator
        ├── Grip Point        ← where the player's hand attaches
        ├── MuzzlePoint       ← empty Transform pointing out the barrel
        ├── Barrel Audio      ← AudioSource for fire/empty-fire sounds
        ├── Mechanics Audio   ← AudioSource for slide/mechanical sounds
        ├── Bullet Casing     ← particle for ejecting spent casings
        ├── Slide Stuff / PhybonePoller  ← VRCPhysBone + UCS_PhysbonePoller driving the slide
        ├── MagazineSocket    ← trigger volume + UCS_MagSocket for mag insertion
        ├── MagazinePickupAnchor  ← where the mag snaps inside the gun
        └── trigger / trigger_safety / slide_lock_release  ← moving visual parts
G17Magpool                    ← VRCObjectPool + UCS_MagPool, holds pooled PistolMag instances (keep in scene)
```

### M4 (two-handed)

```
M4 setup                      ← VRC_Pickup + UCS_ComplexGun live here (root)
  ├── Primary Grip point / Primary Grip   ← primary hand attachment
  ├── Secondary grip / Exact Gun          ← second hand attachment point
  └── Gun+animator                        ← gun mesh, audio, mechanics
        ├── MuzzlePoint
        ├── Barrel Audio
        ├── Mechanics Audio
        ├── EmptyCasingDischargeParticle
        ├── Slider handler and physbone / PhysbonePoller
        ├── MagazineSocket
        ├── MagazinePickupAnchor
        ├── charging_handle, bolt_release, bolt_group, safety_selector, mag_eject   ← moving parts
        └── vertical_grip, RedDot, PEQ-15, LASER_Cover  ← attachment/rail accessories (swap or hide as needed)
M4 Magpool                     ← keep in scene alongside the gun
```

> `UCS_ComplexGun` and `VRC_Pickup` live on the **root object** of the gun in both prefabs — not on a child. This keeps ownership handling simple and avoids edge-case sync issues.

> **Keep the Magpool in the scene.** It manages the magazines players grab to reload — deleting it breaks reloading.

---

## Step 3 — Swap in your gun mesh

1. Find the mesh under the gun's animator/visual root (`Glock 17` on the G17, the meshes under `Gun+animator` on the M4).
2. Replace or add your 3D model there.
3. Make sure **MuzzlePoint** still points forward out of the barrel — rotate it if needed.
4. **Grip Point** controls where the player's hand snaps. Move it to sit naturally in the hand. The M4 additionally has a **Secondary grip / Exact Gun** point for the off-hand — see the two-handed section below.

---

## Step 4 — Configure UCS_ComplexGun in the Inspector

Select the **root object** of the gun.

### Fire settings

| Field | What it does | Common values |
|---|---|---|
| Fire Mode | Safe, Semi, Auto, or Burst | Semi for pistols, Auto for rifles |
| Rounds Per Minute | Fire rate | 400–600 for pistols, 700–900 for rifles |
| Damage | Damage per bullet | 25 |
| Range | Max bullet range in meters | 100 |
| Magazine Size | Rounds per mag (this field lives on `UCS_MagFedGun`, the parent of `UCS_ComplexGun`) | 17 for pistol, 30 for rifle |

### Ammo type

| Field | What it does |
|---|---|
| Required Mag Pool | Drag in the Magpool from your scene (`G17Magpool` / `M4 Magpool`). When the player picks up the gun, this tells the MagBelt which type of magazine to present at the hip. |

> **Multiple copies of the same gun can share one Magpool.** If you're placing several G17s (or several M4s) around your world, you don't need a separate Magpool per gun — drag all of them into a single shared `G17Magpool` / `M4 Magpool`'s **Required Mag Pool** field. One pool of, say, 4–8 spare magazines is enough to service many guns of that type. Only give a gun its own Magpool if it needs a genuinely different magazine type (different Mag Type ID or Max Ammo).

### Hit effects

Without these the gun fires silently with no visual feedback. Two pools are needed:

| Field | What it does |
|---|---|
| Hit Effect Pool | A `UCS_HitEffectsPool` containing your hit decal prefab — appears where bullets land on surfaces |
| Bullet Spark Pool | A `UCS_HitEffectsPool` containing your bullet spark prefab — the flash on impact |

Add a `UCS_HitEffectsPool` component to a GameObject in your scene (see `HitSparkPoolExample.prefab` for a working example — it's a pool GameObject with pooled `Hitspark`/`Spark` instances), assign your prefab and an initial pool size of 4–8, then drag that component into both fields. You can use the same pool for both if you only have one effect prefab. See [Health System Setup](Health-System-Setup) for more on this prefab.

### Audio

Drag your AudioClip assets into FireSound, EmptyFireSound, magpullSound, maginsertSound, slideBackSound, slideForwardSound. AudioSources (`Barrel Audio`, `Mechanics Audio`) are already wired in both prefabs.

### Haptic Feedback

Turn on for VR controller rumble on each shot.

### Fields already wired in the prefabs

You usually don't need to touch these — they're pre-assigned to the matching child objects:

- Mag Socket → `MagazineSocket` child
- Slide Phys Bone → the slide's VRCPhysBone
- Slider Handler → `UCS_SliderHandler` on the slide object
- Magazine Visual Root → the gun's visual root
- Magazine Pickup Anchor → `MagazinePickupAnchor` child

### Desktop reload compatibility

`UCS_ComplexGun` has a built-in desktop-friendly reload path (no PhysBone hand-tracking needed): `desktopReloadCompatibility` (on by default) lets a desktop player press a key (default **Q**, `desktopReloadKey`) to trigger a simulated mag-swap and slide-rack sequence, timed by `desktopSlideAnimDuration` and `desktopMagEjectDuration`. VR players ignore this and use the physical PhysBone flow instead.

---

## Step 5 — Configure the Magpool

Select the **Magpool** object in your scene (`G17Magpool` or `M4 Magpool`).

| Field | What to set |
|---|---|
| Mag Type ID | Must match the gun's accepted type ID — already set correctly in the prefab |
| Max Ammo | Match this to the gun's Magazine Size |
| Pool Size | How many loose magazines can exist at once — 4 is usually enough |
| Example GameObject | Template magazine prefab used to generate pool children |

> **Don't duplicate the Magpool per gun.** One `G17Magpool` in the scene can supply magazines to every G17 you've placed (same for M4/`M4 Magpool`) — just point each gun's Required Mag Pool at the same shared pool object. Adding a redundant Magpool per gun just means more pooled magazine objects sitting around doing nothing.

If you change Pool Size, click **Generate Pool** in the Inspector to rebuild the child magazine objects.

---

## Step 6 — Set up animations

The gun animator needs several clips to drive the slide and fire cycle. This is the most involved part of setup — see the original setup notes bundled in the package (`Runtime/DOCS/SetupDocs/ComplexGunSetup.md`) for the full clip list (Slide Moving Back, Slide Fully Rear, Slide Locked Back, Slide Returning, Slide Forward, Fire Cycle, Fire Cycle Lock, Enable Bullet, Disable Bullet) and the optional AnimatorAsCode-based generator tool (**Tools → Gun Slide → Animator Generator**) that can wire the animator layers for you automatically. Both included prefabs already have working animators, so you can skip this step entirely if you're just re-skinning the G17 or M4.

---

## Step 7 — Optional: add a MagBelt

A `UCS_MagBelt` is a hip holster that presents a spare magazine for the player to grab. Without it, players must pick up magazines dropped on the ground.

1. Drag `Prefabs/MagBelt.prefab` into your scene (its hierarchy is simply `MagBelt` → `MagSlot` → `Sphere`).
2. Drag it into the **Mag Belt** field on `UCS_ComplexGun`.
3. The belt tracks the player's hip bone automatically and auto-scales to avatar size — no further setup needed.

---

## Two-handed setup (M4 / rifles)

Two-handed grip support is handled by three small scripts working together, layered on top of the normal `UCS_ComplexGun`:

- **`UCS_PickupEventTransferer`** sits on the primary `VRC_Pickup` (the main hand grip) and forwards `OnPickup`/`OnDrop`/`OnPickupUseDown`/`OnPickupUseUp` to the gun's actual logic — useful because the pickup and the gun script don't have to live on the same object.
- **`UCS_TwoHandedManager`** owns the actual two-handed behaviour: it reparents the gun's visual between the primary and secondary grip depending on which hands are holding it, and smoothly rotates the gun visual to point toward the off-hand grip (clamped by a configurable rotation range) so the barrel visually tracks where the support hand is.
- **`UCS_FrontGripScript`** sits on the secondary (off-hand) pickup point and just tells `UCS_TwoHandedManager` when that grip is picked up or dropped.

On the M4 prefab this maps onto **Primary Grip / Primary Grip point** (main hand) and **Secondary grip / Exact Gun** (off hand, under the rail). If you're building your own two-handed gun:

1. Add `UCS_TwoHandedManager` somewhere on the gun and assign its Primary Grip Pickup, Secondary Grip Pickup, Primary Grip Point, and Gun Visual (the mesh root that should reparent/rotate).
2. Put `UCS_PickupEventTransferer` on the primary grip's `VRC_Pickup` and point `targetBehaviour` at your `UCS_ComplexGun`, and set `twoHandedManager`.
3. Put `UCS_FrontGripScript` on the secondary grip's `VRC_Pickup` and assign `twoHandedManager`.
4. Test in VR: grabbing only the primary grip should work like a one-handed gun; grabbing the secondary grip as well should visually bend the barrel toward your off-hand.

---

## UCS_ArcadeGun (not yet functional)

`UCS_ArcadeGun` is meant to be a simpler pick-up-and-shoot gun with automatic reload (no physical magazine handling) but **as of this writing it is a stub** — it only overrides the reload animation call and otherwise falls through to `UCS_MagFedGun`/`UCS_BaseGun` behaviour. There is no dedicated Arcade prefab. Don't build a world around it yet; use `UCS_ComplexGun` (G17/M4) for anything you plan to ship.

---

## How reloading works (for reference)

1. Player fires the last round → slide locks back automatically.
2. Player grabs the magazine inside the gun and pulls it out.
3. Player reaches to their hip belt (or the ground) and grabs a fresh magazine.
4. Player brings the magazine into the **MagazineSocket** trigger volume — it snaps in.
5. Player grabs and releases the slide's PhysBone to rack it and chamber a round.
6. Gun is loaded and ready to fire.

Desktop players do the same conceptual steps but trigger them by pressing the reload key instead of doing it by hand.

---

## Common tweaks

| I want… | What to change |
|---|---|
| Faster fire rate | Increase Rounds Per Minute |
| More damage | Increase Damage |
| Longer range | Increase Range |
| Full auto | Fire Mode → Auto |
| 3-round burst | Fire Mode → Burst, Burst Count = 3 |
| Shotgun spread | Enable Shotgun Mode, set Pellets Per Shot |
| Projectile bullets instead of hitscan | Disable Raycast, enable Use Projectiles, assign a Projectile Manager |
| VR controller rumble | Enable Haptic Feedback |
| Gun resets ammo when dropped | Enable Refill Ammo On Disable (on `UCS_MagFedGun`) |

For field-by-field technical detail, continue to [Script Reference: Guns](Script-Reference-Guns).
