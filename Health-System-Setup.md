# Health System Setup

> **No coding required.** This guide walks you through giving your players health, hitboxes, teams, death handling, and a health bar UI using `HealthSystem.prefab`.

For developer-level detail on the scripts mentioned here, see [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health) and [Script Reference: Death Handlers](Script-Reference-Death-Handlers).

---

## Step 1 — Drag in the prefab

Find `Prefabs/HealthSystem.prefab` and drag one copy into your scene **per player slot** (or however your world spawns player-tracking objects — this depends on your world's player-object system). Its hierarchy looks like this:

```
HealthSystem                          ← prefab root
  ├── PlayerHealthObject              ← UCS_PlayerHealthObjectBase lives here
  │     ├── LOD 0 (pill)              ← far tier: one capsule
  │     │     └── Pill ScalePoint / Pill Hitbox
  │     ├── LOD 1 (SegmentedPill)     ← near tier: head, torso and legs boxes
  │     │     ├── Leg scale point / Cube
  │     │     ├── Torso scalePoint / Cube
  │     │     └── HeadScalePoint / Cube
  │     └── LocalHitAudio             ← 2D AudioSource for the "you got shot" sound
  ├── HealthBarSystem                 ← UCS_HealthBarsManager, ties the bars and ammo display together
  │     ├── DesktopHeadTracker        ← UCS_HeadTracker: desktop HUD anchor, fits the canvas to the screen
  │     │     └── Canvas
  │     │           ├── DesktopHealthbarBackground / Image   ← bottom-left
  │     │           └── AmmoPanel                            ← bottom-right, desktop ammo + Q Reload prompt
  │     └── WristTracker / WristPoint ← wrist-tracked VR health bar anchor
  │           └── Canvas (1) / VRHealthbarBackground / Image
  ├── SimpleDeathHandler              ← a death handler component (Teleport/Ragdoll/Station)
  └── DamageVignette                  ← fullscreen low-health vignette (huge Cube, no collider)
```

> **The prefab ships two hitbox tiers:** LOD 0 (one capsule) for far players and LOD 1 (separate head, torso and legs boxes) for nearby players, with Max LOD set to Segmented Pill. LOD 2 (articulated, per-bone) is supported by the scripts but ships empty; see [Understanding hitbox LOD levels](#understanding-hitbox-lod-levels).

> **You only need one `HealthSystem` object per player — not one per gun, per world region, etc.** Hitboxes are assigned through VRChat's built-in player object system: your world's player-object manager instantiates one `HealthSystem` (or whatever object it lives on) per player automatically, and that instance permanently belongs to (is network-owned by) the player it was created for. There's no need to hand-place multiple hitbox setups or duplicate this prefab per gun/room — one per player slot is the whole system.

---

## Step 2 — Hook up UCS_PlayerHealthObjectBase

Select the `PlayerHealthObject` child of `HealthSystem`. This is where `UCS_PlayerHealthObjectBase` lives: it tracks a player's health, holds the hitbox LOD sets, and reports to the local health bar, damage feedback and death handler.

| Field | What it does |
|---|---|
| Max Health | Health pool for this player (default 100) |
| Sync Interval Seconds | How often health changes are networked to other clients (throttled — see below) |
| Respawn Delay Seconds | Time after death before health is restored |
| Hitbox Updater | Drag in the shared `UCS_HitboxUpdater` for your scene (tracks bone positions and LOD switching for all players) |
| Local Health Bar | Drag in this object's `UCS_HealthBarsManager` (the `HealthBarSystem` child) |
| Death Handler | Drag in the death handler you want this player to use (see Step 4) |
| Local Hit Audio Source / Local Bullet Hit Sounds | The "you got shot" sound, see [Damage feedback](#step-3b-damage-feedback) |
| Damage Vignette / Vignette Hold Seconds / Vignette Fade Seconds | The low-health vignette, see [Damage feedback](#step-3b-damage-feedback) |
| lod0Root / lod0Hitboxes | LOD 0 (Pill) root GameObject and its `UCS_PlayerHitbox` array |
| lod1Root / lod1Hitboxes | LOD 1 (Segmented Pill) root and hitboxes |
| lod2Root / lod2Hitboxes | LOD 2 (Articulated) root and hitboxes (empty in the shipped prefab) |
| Max LOD | The highest detail level this player object is allowed to use (Segmented Pill in the prefab) |
| Articulated Max Distance | Players closer than this use LOD 2, if Max LOD allows it (default 15 m) |
| Segmented Pill Max Distance | Players closer than this use LOD 1; beyond it, LOD 0 (default 40 m) |

### Understanding hitbox LOD levels

Each remote player's hitboxes switch detail level by their distance from you:

| LOD | Name | Hitboxes | Used when |
|---|---|---|---|
| 0 | Pill | One capsule around the whole body. Cheapest, least precise. | Further than Segmented Pill Max Distance (40 m) |
| 1 | Segmented Pill | Separate **head**, **torso** and **legs** boxes | Within 40 m |
| 2 | Articulated | Per-bone hitboxes (head, chest, each limb). Most precise, most expensive. | Within Articulated Max Distance (15 m) |

`UCS_HitboxUpdater` re-checks one player's distance per frame (cycling through everyone), so switching costs almost nothing, and only the active tier's colliders are kept in position each frame. A far-away player costs the same as before the segmented tier existed.

Hitboxes size themselves to each avatar. The head box is measured from the avatar's head and eye bones, so stylised and big-headed avatars get a head box that fits them; the torso box follows the avatar's upper-arm span; the legs box and the capsule reach down to the soles of the feet. The sizing knobs (Torso Width/Depth Multiplier, Head To Eye Ratio, Eye Span Ratio, Max Head Scale Ratio, Head Size Multiplier) live on the scene's `UCS_HitboxUpdater`. Turn on **Log Head Sizing** there to see each avatar's measurements while tuning.

**LOD 2 ships empty.** To use it, add per-bone `UCS_PlayerHitbox` objects under an LOD 2 root (set each one's Tracking Bone, and Target Bone for limb segments that span two bones), assign `lod2Root` / `lod2Hitboxes`, and raise Max LOD to Articulated.

### Headshots and damage multipliers

Every `UCS_PlayerHitbox` has a **Damage Multiplier** (whole numbers). The shipped head, torso and legs boxes all use 1, so every hit does the gun's normal damage. For headshots, set the multiplier on the head box (`HeadScalePoint / Cube`), for example 2. The capsule on LOD 0 has no separate head, so players beyond 40 m always take body damage.

### Teams and friendly fire

Each `UCS_PlayerHitbox` has a team ID, propagated from its parent. By default, **friendly fire is off**: `UCS_PlayerHealthObjectBase.ApplyDamage` ignores damage where the attacker's team ID matches the defender's team ID (unless both are the "no team" value of `-1`, in which case damage always applies). There's no exposed toggle for friendly fire in the Inspector today — it's a private field defaulting to `false` in the current source, so treat friendly-fire-on as a code-level change if you need it.

Set team IDs by calling `SetTeamID(int)` on the relevant `UCS_PlayerHitbox` (or its parent object) from your own team-assignment logic — this isn't wired to a UI in the base package.

---

## Step 3 — Health bar and ammo UI

`UCS_HealthBarsManager` (on `HealthBarSystem`) automatically shows the right bar based on whether the local player is in VR:

- **Desktop** — a health bar in the bottom-left corner of the screen, on a canvas anchored to the camera via `UCS_HeadTracker`.
- **VR** — a wrist-mounted health bar anchored via `UCS_WristTracker`, which follows the lower-arm/hand bones and orients itself to sit naturally on the wrist, scaling with avatar size.

Both bars share the same fill color logic: green above 66% health, yellow above 33%, red below that (colors are configurable fields on `UCS_HealthBarsManager`). You generally don't need to touch this beyond making sure the Local Health Bar field on `UCS_PlayerHealthObjectBase` points at it.

### Desktop ammo display

While a desktop player holds a gun, an **ammo panel** appears in the bottom-right, styled after VRChat's desktop HUD: the rounds in the gun, the magazine size, and a **Q Reload** key prompt. The count turns red at 25% or less, the Q badge lights up green when the gun is empty, and guns with infinite ammo show **INF**. It hides when the player isn't holding a gun and never shows in VR.

It needs no setup per gun: `UCS_HealthBarsManager` checks the local player's hands about 10 times a second and reads the held gun's ammo. The count includes the chambered round, so a full rifle with one chambered reads 31 / 30. Spare magazines on the belt aren't counted.

### How the desktop HUD stays aligned

On desktop, `UCS_HeadTracker` resizes the HUD canvas to exactly fill the screen whenever the FOV or window shape changes, so corner-anchored elements stay in the corners on ultrawide monitors, resized windows and any FOV setting. The canvas is always 1000 units tall, with its width following the screen's aspect ratio.

If you add your own elements to this canvas:

- **Anchor to a corner or edge** for desktop-only elements (like the health bar and ammo panel).
- **Anchor to the center** for anything VR players also see, such as match announcements. VR players borrow this canvas for heads-up messages, but in VR it keeps its authored size and is not fitted to anything, so only center-anchored elements land in a sensible place for them.
- Give images the `Runtime/Materials/UI.mat` material and TextMeshPro text the `LiberationSans SDF - HUD Overlay` material. Both draw on top of everything; with the default UI materials a held gun hides the bottom-right of the HUD.

---

## Step 3b: Damage feedback

Two things tell a player they've been hurt. Both are already wired in the prefab, and both only ever play for the player who was hit.

**Damage vignette.** Each hit darkens the edges of the screen with veined edges (the legacy VRChat combat system's damage texture, from the SDK). The lower the player's health, the further in it reaches. It holds for **Vignette Hold Seconds** (0.4) and then fades out over **Vignette Fade Seconds** (2), so it never sits on screen. It's drawn per eye, so it works in VR (including very wide-FOV headsets) and on desktop, and it never shows up in mirrors or VRChat camera photos.

The look is set on `Runtime/Materials/DamageVignette.mat`:

| Property | What it does |
|---|---|
| Damage Texture | `damageGreyNoAlpha` by default; `damageGRNoAlpha` (same SDK folder) is the red-tinted version |
| Darkness | How dark the veins and edges get (default 2) |
| Zoom At Low Intensity | Smaller = light hits only touch the very edges (default 0.45) |
| Edge Mask Start | Raise to keep the effect further out toward the corners (default 0.3) |

**Hit sound.** A random clip from **Local Bullet Hit Sounds** plays on `LocalHitAudio` when the player takes bullet damage. It's a 2D sound with its VRChat spatialization turned off, so it's always heard at full volume no matter where the health object is in the world.

---

## Step 4 — Choose a death handler

Pick one death handler component (the prefab has one on `SimpleDeathHandler`) and assign it to the **Death Handler** field on `UCS_PlayerHealthObjectBase`. Three are included:

| Handler | What happens on death | Recommended? |
|---|---|---|
| **UCS_TeleportDeathHandler** | Teleports the player to a "death box" transform (e.g. below the map) for a few seconds, then teleports them to a respawn point. Simple, reliable, no VRChat combat API dependency. | **Yes — use this one.** |
| **UCS_LegacyRagdollDeathHandler** | Uses VRChat's built-in legacy Combat API (`CombatSetup`, `CombatSetRespawn`, `CombatSetCurrentHitpoints`) to trigger the platform's native ragdoll-and-respawn behaviour. | **No — avoid.** VRChat's legacy Combat System is old, poorly maintained, and unreliable in practice (inconsistent ragdoll behaviour, the stuck-vignette issue this handler has to work around, etc). It's included for completeness but isn't recommended for a world you actually want to ship. |
| **UCS_StationDeathHandler** | Intended to force the player into a proper death animation/pose by way of a VRChat Station (so their avatar visibly "dies" instead of just vanishing/teleporting), similar to how a sit/seat station takes over the player's pose. | **No — currently an empty, unimplemented stub.** The station-based death animation logic hasn't been written yet. Don't select it expecting any behaviour today. |

**Practical recommendation: use `UCS_TeleportDeathHandler`.** It's the only one of the three that reliably does what you'd expect out of the box.

> **This step is required — don't skip it.** Without a respawn point assigned, a dead player has nowhere to go (teleported into the void, or respawned at the origin).

Both real handlers read respawn points from a `validRespawnTransforms` array. In the Inspector:

1. Select the death handler component (on the `HealthSystem` object, or wherever you attached it).
2. Set the **Valid Respawn Transforms** array size to however many spawn points you want to use.
3. Drag one or more empty Transforms/GameObjects from your scene (positioned where you want players to respawn) into that array.
4. Leave **Pick Random Respawn** off to always use **Specific Respawn Index** (default `0`, the first entry), or turn it on to pick randomly among all entries each time.

You can also set this at runtime from your own scripts via `SetRespawnTransform(Transform)` (overrides the array entirely) or `SetRandomRespawn(bool)` — see [Script Reference: Death Handlers](Script-Reference-Death-Handlers) for details.

---

## Step 5 — Hit effects (HitSparkPoolExample)

`Prefabs/HitSparkPoolExample.prefab` is a working example of a `UCS_HitEffectsPool` (hierarchy: `HitSparkPoolExample` → `Hitspark` → `Spark`). It's a self-contained object pool: drag your hit-effect prefab (e.g. a spark particle system) onto its `Prefab` field, set an `Initial Pool Size`, and drop the whole pool GameObject into a gun's **Hit Effect Pool** or **Bullet Spark Pool** field (see [Gun Setup](Gun-Setup)). The pool grows automatically if every instance is in use when a new effect is requested — you don't need to size it for the worst case.

---

## Next steps

- [Gun Setup](Gun-Setup) — arm your players.
- [Script Reference: Hitboxes and Health](Script-Reference-Hitboxes-and-Health) — full technical detail on the LOD system, team IDs, and the health sync flow.
- [Script Reference: Death Handlers](Script-Reference-Death-Handlers)
