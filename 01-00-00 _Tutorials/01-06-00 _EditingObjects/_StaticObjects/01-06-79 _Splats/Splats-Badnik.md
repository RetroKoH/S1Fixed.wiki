| <- $4E: [MZ Wall of Lava](./MZ-Wall-of-Lava) | [Object List](./Editing-Objects#object-pointers) | $50: [Yadrin badnik](./Yadrin-badnik) -> |
| :--- | :---: | ---: |

The Splats Badnik is a restored beta object in Sonic the Hedgehog, appearing in Spring Yard Zone via Debug Mode.

# Overview
Splats bounces in place on its pogo stick until Sonic enters its horizontal activation range. It then hops toward him at 1px per frame. When its wall check detects contact, Splats reverses direction.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/4F Splats.asm](../blob/S1F-StockDriver/_incObj/4F%20Splats.asm)_

<details>
<summary><b>Changes from Sonic 1 Prototype</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the object's entry point.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
</ul>
</details>

**Note:** The port retains the prototype's floor block check. If a moving Splats detects floor contact and reads a block ID of `$2D2` or higher, it enters `Splats_Fall` and keeps falling.

# Subtypes
Splats' subtype controls the horizontal range of the first distance check. Spring Yard Zone's Debug Mode uses `$00`.

| Subtype | First distance check | Later checks while waiting |
| --- | --- | --- |
| `$00` | Less than 224px (`$E0`) | Less than 224px (`$E0`) |
| Any nonzero value | Less than 768px (`$300`) | Less than 224px (`$E0`) |

**Note:** Additional behavior based on the prototype and the 2013 remake is planned.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$14` (20px above and below, 40px total) |
| `obColWidth` | `$0C` (12px on either side, 24px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
Splats uses (or reserves) **37** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | ~ | ~ | ~ |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | `obRoutine` | ~ | ~ | ~ | `obSubtype` | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Splats.nem](../blob/S1F-StockDriver/artnem/Enemy%20Splats.nem)_ (29 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Splats` (VRAM index `$3A0`, palette line `0`)
* **Sprite Mappings:** `Map_Splats` _[_maps/Splats.asm](../blob/S1F-StockDriver/_maps/Splats.asm)_ (two frames, `$00` down and `$01` up)
* **Animations:** `Splats_Move` sets the mapping frame directly, using `$01` while rising and `$00` while falling.

`PLC_SYZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.