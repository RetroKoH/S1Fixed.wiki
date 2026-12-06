| <- $2B: [Jaws Badnik](./Jaws-Badnik) | [Object List](./Editing-Objects#object-pointers) | $2E: [MZ Sinking Grassy Platform](./MZ-Sinking-Grassy-Platform) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2C_Burrobot" src="https://github.com/user-attachments/assets/9d718e23-68d1-4923-a3f5-c003964d4e0a" />

The Burrobot Badnik is an object in Sonic the Hedgehog, appearing in Labyrinth Zone, as well as Scrap Brain Zone Act 3.

# Overview
Burrobot hides in the ground with its drill exposed. It leaps toward Sonic when he is less than 96px away horizontally and between 1 and 128px above it. After landing, it walks along the floor. When its walking timer expires or it detects a drop ahead, it either hops forward or pauses before turning around.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Burrobot hides within the ground, its drill nose barely visible as it lies in wait. When Sonic approaches, it pops up into the air to attack. It then moves along the ground, sometimes hopping into the air.

# Code
**File:** _[_incObj/2D Burrobot.asm](../blob/S1F-StockDriver/_incObj/2D%20Burrobot.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li><b>BUGFIX:</b> The ambush check uses wrapped Y distance in vertically wrapping levels, allowing Burrobot to detect Sonic across the wrap boundary in Labyrinth Act 3.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$12` (18px above and below, 36px total) |
| `obColWidth` | `$0C` (12px on either side, 24px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
Jaws uses (or reserves) **42** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | `obRoutine` | ~ | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obBurro_TurnTime` | `obBurro_TurnTime` | `obBurro_FloorDetect` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as $00 and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBurro_TurnTime` | 2 | time between direction changes |
| `$32` | `obBurro_FloorDetect` | 1 | flag set every other frame to detect edge of floor |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Burrobot.nem](../blob/S1F-StockDriver/artnem/Enemy%20Burrobot.nem)_ (75 tiles, Nemesis compressed)
* **Alternate Art Tiles:** _[artnem/Enemy SBZ3 Burrobot.nem](../blob/S1F-StockDriver/artnem/Enemy%20SBZ3%20Burrobot.nem)_ (75 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Burrobot` (VRAM index `$46D`, palette line `0`)
* **Sprite Mappings:** `Map_Burro` _[_maps/Burrobot.asm](../blob/S1F-StockDriver/_maps/Burrobot.asm)_
* **Animations:** `Ani_Burro` _[_anim/Burrobot.asm](../blob/S1F-StockDriver/_anim/Burrobot.asm)_

`PLC_LZ` loads the standard art. In Scrap Brain Act 3, `PLC_SBZ3` loads the alternate art when `NewSBZ3LevelArt` is enabled. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.