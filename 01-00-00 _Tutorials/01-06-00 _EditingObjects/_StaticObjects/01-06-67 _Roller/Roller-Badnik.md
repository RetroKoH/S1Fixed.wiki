| <- $42: [Newtron badnik](./Newtron-Badnik) | [Object List](./Editing-Objects#object-pointers) | $44: [GHZ Edge Walls](./GHZ-Edge-Walls) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="43_Roller" src="https://github.com/user-attachments/assets/bdf51e39-7bb9-4782-b7fb-e764b0ddb3dd" />

The Roller Badnik is an object in Sonic the Hedgehog, appearing in Spring Yard Zone.

# Overview
Roller drops to the floor and waits out of sight until Sonic is at least 256px to its right. It then curls up and rolls right at 7px per frame. The first time it encounters a ledge or a step it cannot follow, gravity takes over. It stops and unfolds when Sonic is less than 48px ahead of it, at which point it becomes vulnerable and starts a timer at 120 frames. When the timer expires, it curls back up and rolls away. It only stops to unfold once per load.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead). While in its ball form, Sonic cannot hurt it, so it must be attacked while uncurled.

# Code
**File:** _[_incObj/43 Roller.asm](../blob/S1F-StockDriver/_incObj/43%20Roller.asm)_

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
| `obColType` | `colNone` (`$00`) before the ambush, `colHarmful` (`$03`) while rolling or curling back up, and `colEnemy` (`$01`) while stopped and unfolding |
| `obColHeight` | `$0E` (14px above and below, 28px total) |
| `obColWidth` | `$10` (16px on either side, 32px total) |

While curled up, Roller hurts Sonic on contact like any other non-Badnik hazard. While uncurled, it operates like any other destroyable Badnik: It can hurt Sonic on contact, but if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields in either state.

# Object RAM
Roller uses (or reserves) **42** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | `ob2ndRout` | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obRoller_OpenTime` | `obRoller_OpenTime` | `obRoller_Mode` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obRoller_OpenTime` | 2 | time roller stays open for |
| `$32` | `obRoller_Mode` | 1 | +1 = roller has jumped; +$80 = roller has stopped |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Roller.nem](../blob/S1F-StockDriver/artnem/Enemy%20Roller.nem)_ (80 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Roller` (VRAM index `$496`, palette line `0`)
* **Sprite Mappings:** `Map_Roll` _[_maps/Roller.asm](../blob/S1F-StockDriver/_maps/Roller.asm)_
* **Animations:** `Ani_Roll` _[_anim/Roller.asm](../blob/S1F-StockDriver/_anim/Roller.asm)_

`PLC_SYZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.