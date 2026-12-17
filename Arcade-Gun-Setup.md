# Arcade Gun Setup

> **No coding required.** This guide sets up `UCS_ArcadeGun`: a pick-up-and-shoot gun with a one-step reload and no physical magazine.

Use the arcade gun when you want guns that are quick to learn, for casual worlds, mixed desktop and VR lobbies, or players new to VR shooters. For Boneworks-style physical reloads, use the complex gun instead ([Gun Setup](Gun-Setup)).

| | Arcade gun | Complex gun |
|---|---|---|
| Reload | One step: key, VR gesture or automatic | Eject mag, grab a new one, insert, rack the slide |
| Magazines | None. The gun refills itself | Physical, pooled, synced |
| Animator | Clip slots in the gun's inspector (no state machine to build) | Slide, charging handle, fire cycle, bullet |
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
    │   ├── Gun+animator     Animator (G17 Arcade Animator), the mesh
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
    │   └── Gun+animator     Animator (M4 Arcade Animator), MuzzlePoint, TwoHandedManager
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

You never build or edit a state machine for an arcade gun. Every arcade gun uses the same template animator (`Runtime/Guns/Arcade/UCS_ArcadeTemplate.controller`) through its own small **override** asset, and you fill in four clip slots in the gun's inspector.

### The clips

| Slot | Plays when | Typical content |
|---|---|---|
| **Idle** | At rest | Slide or bolt forward. One frame is enough. |
| **Fire** | Every shot except the last | Slide or bolt goes back and returns, hammer drops, short recoil. Keep it shorter than the time between shots. |
| **Fire Empty** | The last round in the magazine | Slide or bolt goes back and **stays back** until the reload starts. |
| **Reload** | Once per reload, on every player | Optional. Mag out, new mag in, slide or charging handle released. Leave empty for no reload animation. |
| **Reload (Left Hand)** | Instead of **Reload** when a VR player holds the gun in their left hand | Optional. Usually a mirrored copy of **Reload** (see below). Empty = the left hand plays the normal **Reload** clip. |

The **Reload** clips are stretched or squeezed to fill **Reload Time**, so you can author it at any length and change the reload time later without re-timing the clip. The inspector shows the playback speed it will use.

### Setting it up

1. Select the gun root and scroll to **Arcade Animations** at the bottom of the inspector.
2. If the gun is not using an arcade animator yet, click **Create Arcade Animator** and pick where to save it. It is assigned to the gun's Animator for you. When the gun had a complex-gun controller, clips are borrowed from states with matching names (`FireCycle`, `FireCycleLock`, `SlideForward`), so a converted G17 or M4 starts with Idle, Fire and Fire Empty already filled.
3. Drag your clips into the **Idle**, **Fire**, **Fire Empty** and **Reload** slots.
4. Click **Create Mirrored** next to **Reload (Left Hand)** to save a left-hand copy of your reload and assign it.

### Left-handed players

A reload that tilts the gun toward the player's chest looks right in the right hand and wrong in the left. The gun knows which hand is holding it: when a VR player reloads with the gun in their left hand, every player sees the **Reload (Left Hand)** clip instead. Desktop players always hold in the right hand. On a two-handed gun the hand on the **Primary Grip** counts.

**Create Mirrored** flips the reload across the gun's centre line (position X and rotation Y/Z of every animated part). That is right for anything on the centre line: the gun's tilt, the magazine, the slide, a charging handle. A part that sits off to one side and moves sideways (a side-mounted lever pushed outward) ends up mirrored to the other side, so touch it up in the left clip, or don't move it sideways. Both clips must be the same length.

That's it. Guns that share the same animations can share one animator asset.

### Examples to copy

Both example prefabs ship with a full set of clips, including a reload. Use them as a reference when animating your own gun, or duplicate their animator asset as a starting point.

| Gun | Animator asset | Reload clip |
|---|---|---|
| G17 | `Runtime/Guns/G17/G17 Arcade Animator.overrideController` | `Runtime/Guns/G17/Reload.anim`: gun tilts, mag drops out and a new one is pushed in, slide release drops the slide. `Reload Left.anim` is its mirrored copy. |
| M4 | `Runtime/Guns/M4/M4 Arcade Animator.overrideController` | `Runtime/Guns/M4/Reload.anim`: gun tilts, mag drops out and a new one is pushed in, charging handle is pulled and released. `Reload Left.anim` is its mirrored copy. |

### Authoring tips

- Animate the parts under the Animator (mesh root, magazine, slide), never the Animator object itself or anything above it: the pickup and the two-handed grip move those.
- The template uses **Write Defaults**, so anything a clip doesn't animate goes back to its prefab pose. Every clip only needs the parts it moves.
- Start the **Reload** clip from the slide-locked pose and end it at rest. The animator blends into it over 0.15 s, so a reload from a half-full magazine still looks smooth.
- Keep **Fire** short. A new shot restarts it, so at high fire rates only the start of the clip is seen.

### What the template does (for reference)

```
Idle        --IsFiring-->      Fire
Idle        --IsFiringLock-->  Fire Empty
Fire        --IsFiring-->      Fire          (restart on fast fire)
Fire        --IsFiringLock-->  Fire Empty
Fire        --end of clip-->   Idle
Fire Empty  --!IsFiringLock--> Idle
any of the above --IsReloading, !LeftHanded--> Reload       (0.15 s blend, speed = ReloadSpeed)
any of the above --IsReloading, LeftHanded-->  Reload Left  (same)
Reload / Reload Left --!IsReloading--> Idle                  (0.1 s blend)
```

| Parameter | Type | Set by the script |
|---|---|---|
| `IsFiring` | Trigger | One shot fired. |
| `IsFiringLock` | Bool | The last round was fired. True until the reload completes. |
| `IsReloading` | Bool | True for the length of the reload, on every player (late joiners included). |
| `ReloadSpeed` | Float | Reload clip length divided by **Reload Time**. |
| `LeftHanded` | Bool | Set with `IsReloading`: true when the holder has the gun in their left hand. |

If you really need your own controller (extra layers, blend trees), give it these parameter names. Each one is optional: the script only writes the parameters your controller has.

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
- **Converting a complex gun.** Duplicate the prefab, remove the mag pool, `MagazineSocket`, `MagazinePickupAnchor` and the slide PhysBone objects, replace `UCS_ComplexGun` with `UCS_ArcadeGun`, point the Primary Grip's `UCS_PickupEventTransferer` at the new script, and click **Create Arcade Animator** (Step 5). The arcade prefabs were made this way.

For script-level detail see [Script Reference: Guns](Script-Reference-Guns#ucs_arcadegun).
