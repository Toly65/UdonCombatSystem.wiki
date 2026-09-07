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

> **A new gun type needs its own Magpool.** If you're building a gun that takes a different magazine — a different mesh, a different `Mag Type ID`, or a different Max Ammo — it needs a Magpool of its own, and **Required Mag Pool** must point at it. This field is not something you can leave at the prefab default: a gun pointed at the G17's pool will be handed pistol magazines.

> **Multiple copies of the *same* gun can share one Magpool.** If you're placing several G17s (or several M4s) around your world, you don't need a separate Magpool per gun — drag all of them into a single shared `G17Magpool` / `M4 Magpool`'s **Required Mag Pool** field. One pool of, say, 4–8 spare magazines is enough to service many guns of that type. Only give a gun its own Magpool if it needs a genuinely different magazine type (different Mag Type ID or Max Ammo).

### Hit effects

Without these the gun fires silently with no visual feedback. Two pools are needed:

| Field | What it does |
|---|---|
| Bullet Spark Pool | Impacts on **world geometry** — the spark/puff where a bullet hits a wall or the floor |
| Hit Effect Pool | Impacts on **players** — blood splatter and the like |

**Bullet Spark Pool is the one you want at minimum**, since most shots land on the world rather than on a player. A gun with neither assigned fires with no visual feedback at all.

Add a `UCS_HitEffectsPool` component to a GameObject in your scene (see `HitSparkPoolExample.prefab` for a working example — it's a pool GameObject with pooled `Hitspark`/`Spark` instances), assign your prefab and an initial pool size of 4–8, then drag that component into the matching field. You can point both fields at the same pool if you only have one effect prefab and don't care about the distinction. See [Health System Setup](Health-System-Setup) for more on this prefab.

### Audio

Drag your AudioClip assets into FireSound, EmptyFireSound, magpullSound, maginsertSound, slideBackSound, slideForwardSound. AudioSources (`Barrel Audio`, `Mechanics Audio`) are already wired in both prefabs.

### Haptic Feedback

Turn on for VR controller rumble on each shot.

### Fields already wired in the prefabs

Pre-assigned to the matching child objects. If you're using a prefab as-is you can leave them alone:

- Mag Socket → `MagazineSocket` child
- Slide Phys Bone → the slide's VRCPhysBone
- Slider Handler → `UCS_SliderHandler` on the slide object
- Magazine Pickup Anchor → `MagazinePickupAnchor` child

### Fields you must re-assign when building a new gun

These *look* wired because the prefab filled them in, but the value stops being correct as soon as you change the gun:

| Field | Why it needs redoing |
|---|---|
| Magazine Visual Root | Points at the gun's visual root. The moment you swap the visual (Step 3) the old reference is stale — assign the new visual root. |
| Required Mag Pool | Must point at the Magpool for *this* gun's magazine type — see above. |
| Mag Belt | Points at a `MagBelt` object in the scene, so it goes stale whenever you drop the gun into a different scene. Re-assign it there — see Step 7. |
| Hit Effect Pool / Bullet Spark Pool | Scene references, same story: they point at pool objects, not at prefab children. |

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

**Both included prefabs already have working animators.** If you're re-skinning the G17 or M4 — swapping the mesh but keeping the same slide/bolt object structure — skip this step entirely. You only need it when you're building a gun with its own moving parts.

The animator drives the slide/bolt visually. It doesn't decide anything: the gun scripts write a handful of animator parameters, and the animator just renders the result.

### 6a — The parameters the gun scripts write

| Parameter | Type | Written by | Meaning |
|---|---|---|---|
| `SlideStretch` | Float | `UCS_PhysbonePoller` | How far back the slide is. 0 = fully forward, 1 = fully rear. The poller samples the slide's VRCPhysBone stretch every frame and writes it here. |
| `SlideLocked` | Bool | `UCS_SliderHandler` / gun | Slide is latched back (last round, or the player racked and locked it). |
| `SlideGrabbed` | Bool | `UCS_SliderHandler` | Player is holding the slide/charging handle. |
| `IsFiring` | Trigger | gun | One shot fired — plays the fire cycle. It's a Trigger, not a Bool, so rapid fire gets a clean rising edge per shot. |
| `IsFiringLock` | Bool | gun | Fired the last round — the cycle ends held open instead of returning. Optional: guns that don't lock open on the last round (G3) never use it, and the tool skips the state entirely when **Manual Lock Only** is ticked. |
| `BulletVisible` | Bool | gun | Whether the chambered round is visible. |

### 6b — PhysBone setup for `SlideStretch`

The slide is grabbed via a VRCPhysBone with **Allow Grabbing** on (see the `Slide Stuff / PhybonePoller` and `Slider handler and physbone / PhysbonePoller` objects in Step 2). The PhysBone itself is referenced by **`UCS_SliderHandler`**, not by the poller — `UCS_PhysbonePoller` just reports the stretch value that becomes `SlideStretch`.

**Set the stretch range by moving the child bone, not by typing a number.** A PhysBone's rest length is the distance from its root to its child, and a stretch value of 1 means the bone has travelled twice its own length. So place the child GameObject at roughly **half** the slide's anticipated travel distance: pulling the slide its full travel then moves the bone twice its length, which reads as a stretch of 1.

Too close and the slide hits full stretch after a fraction of the pull; too far and it never reaches full stretch at all.

Get this roughly right, because the generated animator uses fixed thresholds — **0.35** for "past the ejection point" and **0.95** for "fully rear". If pulling the slide all the way back only ever reads 0.6, it will never register as fully rear and will never lock. Move the child bone until a full pull lands near 1.0; the thresholds are constants in the tool's source and aren't meant to be edited.

### 6c — What each clip needs to contain

Clips fall into two kinds:

- **Motion-time clips** — the animator scrubs them by `SlideStretch` instead of playing them. Length is irrelevant (1 second is convenient); what matters is that **t=0 is the forward/at-rest pose and t=1 is the fully rear pose**. The curve shape between them is your stretch→position mapping — keep it linear unless you deliberately want a non-linear feel.
- **Pose clips** — a single keyframe holding one position.

| Clip | Kind | What it holds |
|---|---|---|
| **Slide Moving Back** | Motion-time | Forward at t=0 → fully rear at t=1. The main slide travel. |
| **Slide Returning** | Motion-time | **Same direction as Moving Back** — forward at t=0, rear at t=1. The field is labelled "reverse" because the name *Slide Returning* invites you to animate it running backwards from the rear pose; don't. It's motion-time driven by the same `SlideStretch`, so it needs the same mapping. It's a separate clip only so you can give the return stroke different easing — if you don't care, duplicate Moving Back. |
| **Slide Fully Rear** | Pose | Rearmost travel. |
| **Slide Locked Back** | Pose | Slightly **forward** of fully rear — where the slide catch actually holds it. Animate the catch/bolt release lever into the notch here too if it moves. |
| **Slide Forward** | Pose | Closed, at rest. |
| **Fire Cycle** | Plays through | Slide back and fully forward again, plus anything else that reciprocates when firing (hammer, bolt group). **Don't** animate the charging handle on guns where it doesn't reciprocate — that's what the separate Charge Handle layer is for. |
| **Fire Cycle Lock** | Plays through | The same cycle, but ending held in the locked-back position — the last round. Not needed if you tick Manual Lock Only. |
| **Enable Bullet** / **Disable Bullet** | Pose | One key each, showing/hiding the chambered round. Toggling the GameObject's active state or the MeshRenderer's `enabled` both work — whichever is easier on your mesh. |
| **Charge Handle Motion** *(optional)* | Motion-time | The handle's own travel, forward at t=0 → rear at t=1. Only for guns where the handle moves when pulled but not when firing (M4). |
| **Handle Grabbed** / **Handle Not Grabbed** *(optional)* | Pose | Pivoted out vs stowed, for handles that fold (G3). |

Fire Cycle length is **not** tied to Rounds Per Minute. Author it at whatever length looks right; if it turns out too long for your fire rate, set the FireCycle state's **Speed** in the animator afterwards.

> **Animate against the Animator Root.** Every clip stores its paths relative to the object holding the Animator. Select that object in the Hierarchy before recording in the Animation window, or the generated layers will animate nothing.

### 6d — Generating the animator

The [UCS Animator Creator Tool](https://github.com/Toly65/UCS-animator-creator-Tool) wires the states, transitions and parameters for you.

**Install:** it depends on [Animator As Code v1](https://github.com/hai-vr/av3-animator-as-code) — add Hai's VPM listing to VCC/ALCOM ([docs.hai-vr.dev/docs/products/listing](https://docs.hai-vr.dev/docs/products/listing)) and add the Animator As Code package to your project, then drop the tool's `Editor` folder into your project. Without AAC the editor script won't compile.

**Run it:**

1. `Tools > Gun Slide > Animator Generator`.
2. Select your gun's animator object in the Hierarchy and press **Populate From Selected GameObject** to fill Gun Animator and Animator Root. (Or assign them by hand.)
3. Assign an **Asset Container** — the asset the generated clips and state machines are written into. Leave it empty to let AAC choose.
4. Assign your clips from the table above.
5. Tick the options that apply:

| Option | Tick it when |
|---|---|
| **Include Charge Handle Layer** | The charging handle moves when pulled but not when firing (M4). |
| **Manual Lock Only** | The slide latches only when the player racks it, never on the last round (G3). Hides the Fire Cycle Lock field. |
| **Include Charge Handle Grab Layer** | The handle pivots out when grabbed (G3). |

6. **Generate.**

### 6e — What gets generated

- **SlideLayer** — the slide position states: `SlideForward`, `SlideMovingBack`, `SlidePassedEjection`, `SlideFullyRear`, `SlideLockedBack`, `SlideReturning`, driven by `SlideStretch` and `SlideLocked`. `SlidePassedEjection` uses the same clip as `SlideMovingBack`; it exists as a distinct state so Udon can poll the animator and know when the slide has travelled far enough to eject a casing.
- **ChargeHandleLayer** / **ChargeHandleGrabLayer** — optional, per the toggles above.
- **FireCycleLayer** — overrides the slide layer while the gun auto-cycles.
- **BulletLayer** — chambered-round visibility.

### 6f — Things that will bite you

- **Regenerating overwrites the generated layers.** Any hand edits — including a FireCycle state Speed you tuned — are lost. Re-apply them after each regeneration.
- **The tool disables looping on every clip you assign**, editing the clip assets themselves. This is deliberate help, not a side effect: looping clips break this animator setup, since the motion-time and hold-at-end states both depend on a clip that plays once and stays put.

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
