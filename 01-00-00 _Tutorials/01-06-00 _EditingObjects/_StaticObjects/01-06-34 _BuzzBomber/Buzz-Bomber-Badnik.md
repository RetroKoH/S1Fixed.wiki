| <- $1F: [Crabmeat Badnik](./Crabmeat-Badnik) | [Object List](./Editing-Objects#object-pointers) | $26: [Monitor](./Monitor) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_016" src="https://github.com/user-attachments/assets/0d3863e7-8a19-483b-b0b4-9925db108a9e" />

The Buzz Bomber Badnik is an object in Sonic the Hedgehog, appearing in Green Hill, Marble, and Spring Yard Zone.

# Overview
Buzz Bomber flies horizontally and pauses when it turns around. If it is on-screen and within 96px of Sonic horizontally, it stops and hovers for 30 frames before firing a [missile](./Buzz-Bomber-Missile). It then hovers for another 60 frames before continuing its patrol. After it turns around, it can fire again.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, Buzz Bomber can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and releasing an [animal](./Animals). With `EnemiesDropRings` enabled, the explosion releases a ring in place of the animal.

# Code
**File:** _[_incObj/22 Buzz Bomber.asm](../blob/S1F-StockDriver/_incObj/22%20Buzz%20Bomber.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li><b><a href="./Buzz-Bomber-Missile-Position-Fix">BUGFIX</a>:</b> The positioning of the spawned missile has been corrected.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$0C` (12px above and below, 24px total) |
| `obColWidth` | `$18` (24px on either side, 48px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields, though its projectiles can be deflected.

# Object RAM
Buzz Bomber uses (or reserves) **36** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | ~ | ~ | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | ~ | ~ | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obBuzz_WaitTime` | `obBuzz_Mode` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved for the shared enemy collision handler. Crabmeat leaves it at `$00`, so one hit destroys it.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBuzz_WaitTime` | 1 | time delay for each action |
| `$31` | `obBuzz_Mode` | 1 | current action - 0 = flying; 1 = recently fired; 2 = near Sonic |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Buzz Bomber.nem](../blob/S1F-StockDriver/artnem/Enemy%20Buzz%20Bomber.nem)_ (55 tiles, Nemesis compressed, shared with the missile)
* **VRAM Location:** `ArtTile_Buzz_Bomber` (VRAM index `$406`, palette line `0`)
* **Sprite Mappings:** `Map_Buzz` _[_maps/Buzz Bomber.asm](../blob/S1F-StockDriver/_maps/Buzz%20Bomber.asm)_
* **Animations:** `Ani_Buzz` _[_anim/Buzz Bomber.asm](../blob/S1F-StockDriver/_anim/Buzz%20Bomber.asm)_

`PLC_GHZ`, `PLC_MZ`, and `PLC_SYZ` load the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.