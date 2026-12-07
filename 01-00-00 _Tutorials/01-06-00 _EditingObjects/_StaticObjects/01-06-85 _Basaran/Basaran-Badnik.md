| <- $53: [Collapsing Floors (MZ, SLZ, SBZ)](./Collapsing-Floors) | [Object List](./Editing-Objects#object-pointers) | $56: [SYZ Floating Blocks](./SYZ-Floating-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="55_Basaran" src="https://github.com/user-attachments/assets/e8afe022-259d-4160-b650-53bcd07dd926" />

The Basaran Badnik (aka Batbrain) is an object in Sonic the Hedgehog, appearing in Marble Zone.

# Overview
Basaran hangs upside down from the ceiling. It drops when Sonic is at or below it, and within 128px on both axes. Once it is within 16px above Sonic's saved Y position, it stops falling and flies at 1px per frame, choosing its direction based on Sonic's current X position. When it reaches 128px away from Sonic, Basaran ascends. It keeps moving sideways until it hits the ceiling, then stops and hangs there. It has no wall checks, meaning it can hang within walls.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/55 Basaran.asm](../blob/S1F-StockDriver/_incObj/55%20Basaran.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$08` (8px above and below, 16px total) |
| `obColWidth` | `$08` (8px on either side, 16px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields, though its projectiles can be deflected.

# Object RAM
Basaran uses (or reserves) **39** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | ~ | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obBas_SonicPosY` | `obBas_SonicPosY` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBas_SonicPosY` | 2 | Sonic's Y-axis position |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Basaran.nem](../blob/S1F-StockDriver/artnem/Enemy%20Basaran.nem)_ (41 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Basaran` (VRAM index `$3D6`, runtime palette line `0`, VDP priority bit set)
* **Sprite Mappings:** `Map_Bas` _[_maps/Basaran.asm](../blob/S1F-StockDriver/_maps/Basaran.asm)_
* **Animations:** `Ani_Bas` _[_anim/Basaran.asm](../blob/S1F-StockDriver/_anim/Basaran.asm)_

`PLC_MZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.