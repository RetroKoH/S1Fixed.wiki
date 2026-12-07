| <- $3F: [Large Horizontal Door](./Large-Horizontal-Door) | [Object List](./Editing-Objects#object-pointers) | $41: [Springs](./Springs) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="40_MotoBug" src="https://github.com/user-attachments/assets/76d3a095-ce12-4f7d-af17-670f1af06752" />

The Moto Bug Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone.

# Overview
Moto Bug drops to the floor when loaded, then rolls along it at 1px per frame, clawing at the air as it patrols. When its floor check finds a rise greater than 8px or a drop of at least 12px, it pauses for 60 frames before turning around. While moving, Moto Bug spawns a puff of exhaust every 16 moving frames. Each puff is a separate object that deletes itself when its animation ends.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/40 Moto Bug.asm](../blob/S1F-StockDriver/_incObj/40%20Moto%20Bug.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li><b>ELECTIVE MOD:</b> <code>MotobugBehaviorMod</code> lets Moto Bug dash horizontally toward Sonic when he is in front of it, within 100px horizontally and 32px vertically. Moto Bug returns to normal speed when it turns around (Based on the behavior of the Snail Badnik from the Sonic 2 prototypes).</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$10` (16px above and below, 32px total) |
| `obColWidth` | `$14` (20px on either side, 40px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
Moto Bug uses (or reserves) up to **42** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obMoto_TurnTime` | `obMoto_TurnTime` | `obMoto_SmokeDelay` | `obMoto_SpeedUpFlag`+ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.
* (+) `obMoto_SpeedUpFlag` is used only when `MotobugBehaviorMod` is enabled.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obMoto_TurnTime` | 2 | time delay before changing direction |
| `$32` | `obMoto_SmokeDelay` | 1 | time delay between smoke puffs |
| `$33` | `obMoto_SpeedUpFlag` | 1 | set while charging and cleared when turning around |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Motobug.nem](../blob/S1F-StockDriver/artnem/Enemy%20Motobug.nem)_ (29 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Moto_Bug` (VRAM index `$4DD`, palette line `0`)
* **Sprite Mappings:** `Map_Moto` _[_maps/Moto Bug.asm](../blob/S1F-StockDriver/_maps/Moto%20Bug.asm)_
* **Animations:** `Ani_Moto` _[_anim/Moto Bug.asm](../blob/S1F-StockDriver/_anim/Moto%20Bug.asm)_

`PLC_GHZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.