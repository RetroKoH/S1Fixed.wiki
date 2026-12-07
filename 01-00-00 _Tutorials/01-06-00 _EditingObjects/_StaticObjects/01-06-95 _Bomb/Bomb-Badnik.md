| <- $5E: [SLZ Seesaw](./SLZ-Seesaw)  | [Object List](./Editing-Objects#object-pointers) | $60: [Orbinaut badnik](./Orbinaut-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5F_Bomb" src="https://github.com/user-attachments/assets/619dc65d-5699-4946-afb8-f5e3ad621e05" />

The Bomb Badnik is an object in Sonic the Hedgehog, appearing in Star Light Zone, as well as Scrap Brain Zone Acts 1 and 2.

# Overview
Bomb walks back and forth at its placement height. On a full patrol leg, it covers 96px at a speed of 1/16px per frame, pauses for 180 frames, then reverses direction. It has no floor detection to make it stop at ledges or fall. If placed upside down, it will simply walk upside down in the same manner. When Sonic within 96px on both axes, Bomb stops and lights its fuse. The body starts a 144-frame countdown and then turns into a [large explosion](./Boss-Explosion). When its timer expires, four shrapnel objects are emitted.

Unlike all other Badniks in the game, it cannot be defeated by jumping or rolling into it in any manner. Instead, it must be avoided. When it detects Sonic, it stops moving and lights its fuse. Once it detonates, it creates a [large explosion](./Boss-Explosion), launching shrapnel all around itself. It doesn't award any points, generate a [points graphic](./Points), or spawn an [animal](./Animals).

# Code
**File:** _[_incObj/5F Bomb Enemy.asm](../blob/S1F-StockDriver/_incObj/5F%20Bomb%20Enemy.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li>Shrapnel fragments are allocated through an inline object-slot search.</li>
</ul>
</details>

# Subtypes
This object has no subtypes. The placement's Y-flip flag turns Bomb upside down and reverses the fuse's vertical movement, but nothing else about its behavior changes based on object layout data.

# Collision
| OST Property | Bomb body | Shrapnel |
| --- | --- | --- |
| `obColType` | `colHarmful` (`$03`) | `colHarmful` with `shPropReflect` set (`$83`) |
| `obColHeight` | `$0C` (12px above and below, 24px total) | `$04` (4px above and below, 8px total) |
| `obColWidth` | `$0C` (12px on either side, 24px total) | `$04` (4px on either side, 8px total) |

Bomb's body is a contact hazard at all times. Unlike other Badniks, it can always hurt Sonic, even in ball form. The fuse and the explosion graphic have no collision. Shrapnel can be deflected by elemental shields or the Insta-Shield when those abilities are enabled.

# Object RAM
Across the body, fuse, and shrapnel, the Bomb uses (or reserves) up to **41** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub`+ | `obYSub`+ | `obVelX` | `obVelX` | `obVelY`+ | `obVelY`+ | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | ~ | ~ | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | ~ | ~ | ~ | ~ | ~ |
| **3x** | `obBomb_FuseTime` | `obBomb_FuseTime` | ~ | ~ | `obBomb_StartY`+ | `obBomb_StartY`+ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | `obBomb_Parent`+ | `obBomb_Parent`+ |

* (+) Used only by the fuse, the shrapnel, or both.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBomb_FuseTime` | 2 | time of fuse |
| `$34` | `obBomb_StartY` | 2 | original y-axis position |
| `$3E` | `obBomb_Parent` | 2 | address of parent object (unused?) |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Bomb.nem](../blob/S1F-StockDriver/artnem/Enemy%20Bomb.nem)_ (41 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Bomb` (VRAM index `$455`, palette line `0`)
* **Sprite Mappings:** `Map_Bomb` _[_maps/Bomb Enemy.asm](../blob/S1F-StockDriver/_maps/Bomb%20Enemy.asm)_
* **Animations:** `Ani_Bomb` _[_anim/Bomb Enemy.asm](../blob/S1F-StockDriver/_anim/Bomb%20Enemy.asm)_

`PLC_SLZ` and `PLC_SBZ2` load the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.