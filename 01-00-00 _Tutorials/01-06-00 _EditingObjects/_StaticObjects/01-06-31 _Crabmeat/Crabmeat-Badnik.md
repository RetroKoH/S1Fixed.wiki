| <- $1E: [Ball Hog Badnik](./Ball-Hog-Badnik) | [Object List](./Editing-Objects#object-pointers) | $22: [Buzz Bomber Badnik](./Buzz-Bomber-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_014" src="https://github.com/user-attachments/assets/b85d89c1-c5e6-4cfd-93fc-72aa143f3fcf" />

The Crabmeat Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone and Spring Yard Zone.

# Overview
Crabmeat drops to the floor when loaded, then walks back and forth along the terrain. It stops when its walking timer expires or when it detects a steep step or drop ahead. While on screen, it pauses to fire one projectile from each claw.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, Crabmeat can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and releasing an [animal](./Animals). With `EnemiesDropRings` enabled, the explosion releases a ring in place of the animal.

# Code
**File:** _[_incObj/1F Crabmeat.asm](../blob/S1F-StockDriver/_incObj/1F%20Crabmeat.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li>Projectile allocation is slightly optimized.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$10` (16px on either side, 32px total) |
| `obColWidth` | `$10` (16px on either side, 32px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields, though its projectiles can be deflected.

# Object RAM
Crabmeat uses (or reserves) **42** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | `obAngle` | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obCrab_WaitTime` | `obCrab_WaitTime` | `obCrab_Mode` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* `obColProp` is reserved for the shared enemy collision handler. Crabmeat leaves it at `$00`, so one hit destroys it.

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obCrab_WaitTime` | 2 | time until crabmeat fires |
| `$32` | `obCrab_Mode` | 1 | current action - 0/1 = not firing; 2/3 = firing |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Crabmeat.nem](../blob/S1F-StockDriver/artnem/Enemy%20Crabmeat.nem)_ (68 tiles, Nemesis compressed, shared with the projectiles)
* **VRAM Location:** `ArtTile_Crabmeat` (VRAM index `$3C2`, palette line `0`)
* **Sprite Mappings:** `Map_Crab` _[_maps/Crabmeat.asm](../blob/S1F-StockDriver/_maps/Crabmeat.asm)_ (5 body frames).
* **Animations:** `Ani_Crab` _[_anim/Crabmeat.asm](../blob/S1F-StockDriver/_anim/Crabmeat.asm)_.

`PLC_GHZ` and `PLC_SYZ` load the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.