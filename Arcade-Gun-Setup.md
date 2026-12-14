# Arcade Gun Setup

> **No coding required.** This guide sets up `UCS_ArcadeGun`: a pick-up-and-shoot gun with a one-step reload and no physical magazine.

Use the arcade gun when you want guns that are quick to learn, for casual worlds, mixed desktop and VR lobbies, or players new to VR shooters. For Boneworks-style physical reloads, use the complex gun instead ([Gun Setup](Gun-Setup)).

| | Arcade gun | Complex gun |
|---|---|---|
| Reload | One step: key, VR gesture or automatic | Eject mag, grab a new one, insert, rack the slide |
| Magazines | None. The gun refills itself | Physical, pooled, synced |
| Animator | Fire and fire-to-empty | Slide, charging handle, fire cycle, bullet |
| Ammo reserve | Unlimited (`UCS_AmmoInventory` is not used) | Optional, through `UCS_AmmoInventory` |

---

## Step 1: Pick a prefab

Both prefabs are in `Prefabs/Guns/`. Drag one into your scene.

| Prefab | Grip style | Use case |
|---|---|---|
| **G17 Arcade setup** | One-handed | Pistols |
| **M4 Arcade setup** | Two-handed | Rifles |

They are the complex G17 and M4 with the magazine pool, magazine socket and slide PhysBones removed. The magazine model stays on the gun as decoration. Everything else works the same as the complex prefabs: bullet modes, hit effects, audio, stowing, two-handed grip on the M4.

---

## Step 2: Hierarchy

### G17 Arcade setup (one-handed)

```
G17 Arcade setup
└── Glock 17 Arcade          UCS_ArcadeGun (all settings live here), StowableManager
    ├── Primary Grip         VRC_Pickup, VRCObjectSync, UCS_PickupEventTransferer
    │   ├── Gun+animator     Animator (G17 Arcade.controller), the mesh
    │   ├── MuzzlePoint      barrel direction, also the VR gesture reference
    │   └── Mechanics Audio
    ├── BulletTracer
    └── BulletAudio
```

### M4 Arcade setup (two-handed)

```
M4 Arcade setup
└── M4 mod 18 Arcade         UCS_ArcadeGun, StowableManager
    ├── Primary Grip         VRC_Pickup, UCS_PickupEventTransferer (targets the gun, has TwoHandedManager set)
    │   ├── Secondary grip   UCS_FrontGripScript
    │   └── Gun+animator     Animator (M4 Arcade.controller), MuzzlePoint, TwoHandedManager
    ├── BulletTracer
    └── BulletAudio
```

The two-handed parts work exactly as described in [Gun Setup: Two-handed setup](Gun-Setup#two-handed-setup-m4--rifles), with `targetBehaviour` pointing at the `UCS_ArcadeGun` instead of a `UCS_ComplexGun`.

---

## Step 3: Swap in your gun mesh

Replace the mesh under **Gun+animator** with your own, the same way as [Gun Setup: Step 3](Gun-Setup#step-3--swap-in-your-gun-mesh). Then:

- Move **MuzzlePoint** to the end of your barrel. Its forward (blue) axis must point out of the barrel: bullets fly along it, and the VR reload gesture reads it.
- Move **Grip Point** to where the hand holds the gun.
- On the M4, move the secondary grip and its front target onto your handguard.

---

## Step 4: Configure the reload

Select the gun root (**Glock 17 Arcade** / **M4 mod 18 Arcade**). The shared gun settings (fire mode, bullet mode, damage, audio, haptics) are the same as the complex gun, see [Gun Setup: Step 4](Gun-Setup#step-4--configure-ucs_complexgun-in-the-inspector). The arcade settings are under **Arcade Reload** at the bottom, plus a few in **Gun Settings**.

### Ways to reload

You can turn on any combination of these.

| Setting | Where | Who | What it does |
|---|---|---|---|
| **Desktop Reload Key** + **Key** | Arcade Reload | Desktop | Press the key to reload. On by default, key **Q**. |
| **VR Reload Gesture** | Arcade Reload | VR | Point the barrel down, up, or either, to reload. Default: **PointDown**. Set to **None** to turn it off. |
| **Auto Reload** | Gun Settings | Both | Reloads by itself when the last round is fired, or when the trigger is pulled on an empty gun. |

A reload is ignored while one is already running, and when the magazine is already full.

If you turn off every option, the gun can still be reloaded by another behaviour calling `RequestReload` on it (for example a UI button).

### VR gesture settings

| Setting | Default | Description |
|---|---|---|
| **Gesture Reference** | MuzzlePoint | Transform whose forward axis is the barrel direction. Leave it on the MuzzlePoint. |
| **Gesture Angle** | 30 | How far from straight down (or up), in degrees, the barrel can be and still count. Raise it if players find the gesture hard to hit. |
| **Gesture Hold Time** | 0.2 | How long, in seconds, the gun must stay in the pose before it reloads. Raise it if players reload by accident while aiming low. |

Holding the pose reloads once. The player has to point the gun out of the pose and back in to reload again.

> **Which way?** Point down is the safer default: players rarely aim straight down while fighting. Point up suits guns that are held high or used on stairs and ramps, where aiming down is common.

### Reload timing and capacity

| Setting | Where | Description |
|---|---|---|
| **Reload Time** | Gun Settings | Seconds from the start of the reload until the gun is full and can fire. 1.5 on the prefabs. The mag-pull sound plays at the start, the mag-insert sound halfway. |
| **Magazine Size** | Gun Settings | Rounds per magazine. G17: 17, M4: 30. |
| **Bullet In Chamber Adds To Mag** | Gun Settings | Adds one round of capacity for the chambered round (17+1). |
| **Infinite Magazine** | Gun Settings | Never needs reloading. Reload input is ignored. |

### Fields to re-assign on a new gun

| Field | Point it at |
|---|---|
| **Gun Pickup** (Arcade Reload) | The **Primary Grip** `VRC_Pickup`. Used for ownership and to know who is holding the gun. |
| **Gesture Reference** (Arcade Reload) | The **MuzzlePoint**. |
| **Gun Animator** (Animation Settings) | The Animator on **Gun+animator**. |
| **Hit Effect Pool / Bullet Spark Pool** | The scene's pools, same as the complex gun. |

---

## Step 5: Animations

The arcade animator only needs two animations:

| Clip | Plays when | Typical content |
|---|---|---|
| **Fire** | Every shot except the last | Slide or bolt goes back and returns, hammer drops, short recoil. Should be shorter than the time between shots. |
| **Fire to empty** | The last round in the magazine | Slide or bolt goes back and **stays back**. Holds until the reload finishes. |

Plus a one-frame **idle** pose (slide forward) for the rest state.

### Parameters the script writes

| Parameter | Type | Meaning |
|---|---|---|
| `IsFiring` | Trigger | One shot fired. |
| `IsFiringLock` | Bool | The last round was fired. True until the reload completes, on every player. |
| `BulletVisible` | Bool | Optional. True while a round is chambered. Only set if the parameter exists. |

### Building the controller

The easiest route is to duplicate `Runtime/Guns/G17/G17 Arcade.controller` (or `M4 Arcade.controller`) and swap the clips. The **FireCycleLayer** is laid out like this:

```
FireIdle   --IsFiring-->       FireCycle   (Fire clip)
FireIdle   --IsFiringLock-->   FireEmpty   (fire-to-empty clip)
FireCycle  --IsFiringLock-->   FireEmpty
FireCycle  --IsFiring-->       FireCycle   (restart on fast fire)
FireCycle  --exit time 1, !IsFiringLock--> FireIdle
FireEmpty  --!IsFiringLock-->  FireIdle
```

All transitions have zero duration, and only the return from **FireCycle** uses exit time. The G17 controller also keeps a **BulletLayer** (shows and hides the chambered round), and the M4 keeps a **ChargeHandleLayer** (holds the charging handle in place). Both are optional.

If you already have complex-gun clips, reuse them: on the G17 the arcade controller uses `Fire.anim`, `FireLock.anim` and `SlideForward.anim`; on the M4 it uses `Fire.anim`, `SlideRear.anim` and `slideForward.anim`.

### Optional reload animation

**Reload Animation** (Animation Settings) is an optional clip played on every player when a reload starts. The Animator must have a state with the **same name as the clip**. Leave it empty if your gun only has fire and fire-to-empty animations.

---

## Step 6: Test

1. Enter play mode with ClientSim and pick the gun up.
2. Fire until empty. The slide should lock back on the last shot.
3. With **Auto Reload** on, the gun reloads by itself and the slide returns after **Reload Time**. With it off, press **Q**.
4. Fire a few rounds and press **Q** again: a partial magazine reloads too. On a full magazine nothing happens.
5. In VR, point the barrel at the floor for a moment to test the gesture. Test both one- and two-handed grips on the M4.
6. Run [Check Setup](Check-Setup) to catch missing references.

---

## Good to know

- **Ammo HUD.** The desktop ammo counter works with arcade guns. Its **Q Reload** prompt is fixed text, so if you change the key, edit the text in `HealthSystem.prefab` as described in [Gun Setup: Desktop reload compatibility](Gun-Setup#desktop-reload-compatibility).
- **Ammo reserve and dispensers.** Arcade reloads are unlimited. `UCS_AmmoInventory`, the mag belt and `UCS_AmmoDispenser` only work with complex guns.
- **Dropping mid-reload.** The reload still finishes for the player who started it.
- **Desktop and VR in one lobby.** Each player gets their own input: desktop players get the key, VR players get the gesture. Both can use Auto Reload.
- **Converting a complex gun.** Duplicate the prefab, remove the mag pool, `MagazineSocket`, `MagazinePickupAnchor` and the slide PhysBone objects, replace `UCS_ComplexGun` with `UCS_ArcadeGun`, point the Primary Grip's `UCS_PickupEventTransferer` at the new script, and give the Animator an arcade controller (Step 5). The arcade prefabs were made this way.

For script-level detail see [Script Reference: Guns](Script-Reference-Guns#ucs_arcadegun).
