| <- $4F: [Splats Badnik](./Splats-Badnik) | [Object List](./Editing-Objects#object-pointers) | $51: [Smashable Green Block](./Smashable-Green-Block) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="50_Yadrin" src="https://github.com/user-attachments/assets/590b77d4-4e68-447f-870f-fe648339166a" />

The Yadrin Badnik is an object in Sonic the Hedgehog, appearing in Spring Yard Zone.

# Overview
Yadrin drops to the floor when loaded, then patrols at 1px per frame. Like the [Moto Bug](./Moto-Bug-Badnik), it pauses for 60 frames before turning around when the floor rises more than 8px or drops at least 12px. A wall hit triggers the same pause and turn. Sonic can roll into Yadrin from the side to avoid the spikes on its back.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/50 Yadrin.asm](https://github.com/RetroKoH/S1Fixed/blob/S1F-StockDriver/_incObj/50%20Yadrin.asm)_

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
| `obColType` | `colYadrin` (`$07`) |
| `obColHeight` | `$10` (16px above and below, 32px total) |
| `obColWidth` | `$14` (20px on either side, 40px total) |

`React_Yadrin` checks whether contact is with the spikes or the body. A hit from above with less than 8px of vertical overlap triggers `React_Hurt` if Sonic also overlaps the 24px-wide band over Yadrin's back. This band mirrors when Yadrin turns. Contact below the band triggers `React_Enemy`, allowing Sonic to destroy Yadrin while in ball form, or invincible.

Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
Yadrin uses (or reserves) **40** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obYadrin_WaitTime` | `obYadrin_WaitTime` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obYadrin_WaitTime` | 2 | time to wait before changing direction |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Yadrin.nem](../blob/S1F-StockDriver/artnem/Enemy%20Yadrin.nem)_ (61 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Yadrin` (VRAM index `$455`, palette line `1`)
* **Sprite Mappings:** `Map_Yad` _[_maps/Yadrin.asm](../blob/S1F-StockDriver/_maps/Yadrin.asm)_
* **Animations:** `Ani_Yad` _[_anim/Yadrin.asm](../blob/S1F-StockDriver/_anim/Yadrin.asm)_

`PLC_MZ` and `PLC_SYZ` load the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.