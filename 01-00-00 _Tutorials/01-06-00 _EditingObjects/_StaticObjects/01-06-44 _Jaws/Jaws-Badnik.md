| <- $2B: [Chopper Badnik](./Chopper-Badnik) | [Object List](./Editing-Objects#object-pointers) | $2D: [Burrobot Badnik](./Burrobot-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2C_Jaws" src="https://github.com/user-attachments/assets/226fee50-d1d3-4eeb-855d-6672162d7191" />

The Jaws Badnik is an object in Sonic the Hedgehog, appearing in Labyrinth Zone, as well as Scrap Brain Zone Act 3.

# Overview
Jaws swims back and forth at a fixed depth. It starts by swimming left or right horizontally. When its turn timer expires, it reverses direction.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/2C Jaws.asm](../blob/S1F-StockDriver/_incObj/2C%20Jaws.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li><b>ELECTIVE MOD:</b> <code>JawsBubbleGenerate</code> makes Jaws release a small bubble from its back every 80 frames.</li>
<li><b>ELECTIVE MOD:</b> <code>JawsBehaviorMod</code> lets Jaws dash diagonally toward Sonic when he is in front of it, within 160px horizontally and 32px vertically (Based on the behavior of the Chop Chop Badnik from Sonic 2's Aquatic Ruin Zone).</li>
</ul>
</details>

# Subtypes
Jaws' subtype sets the time between turns. Both `obJaws_TimeDelay` and `obJaws_TurnTime` are set to `subtype * $40 - 1`. When `obJaws_TurnTime` drops below zero, Jaws turns and reloads it from `obJaws_TimeDelay`.

### Usage
| Level(s) | Subtype | Turn timer |
| --- | ---: | --- |
| Labyrinth 1 and 2, Scrap Brain 3 | `$06` | 384 |
| Labyrinth 1 and 3, Scrap Brain 3 | `$08` | 512 |
| Labyrinth 2 | `$09` | 576 |
| Labyrinth 1 and 2, Scrap Brain 3 | `$0A` | 640 |
| Labyrinth 1, 2, and 3 | `$0C` | 768 |

**NOTE:** A nonzero subtype gives `subtype * $40` frames between turns. A subtype of `$00` makes Jaws turn every frame.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$0C` (12px above and below, 24px total) |
| `obColWidth` | `$10` (16px on either side, 32px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
Jaws uses (or reserves) up to **43** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY`+ | `obVelY`+ | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | ~ | ~ | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | `obSubtype` | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obJaws_TurnTime` | `obJaws_TurnTime` | `obJaws_TimeDelay` | `obJaws_TimeDelay` | `obJaws_BubbleTime`+ | `obJaws_BubbleTime`+ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.
* (+) `obVelY` is used by `JawsBehaviorMod`. `obJaws_BubbleTime` is used by `JawsBubbleGenerate`.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obJaws_TurnTime` | 2 | time until jaws turns |
| `$32` | `obJaws_TimeDelay` | 2 | time between turns, copied to ost_jaws_turn_time every turn |
| `$34` | `obJaws_BubbleTime` | 2 | time to wait before producing a bubble (Mod-exclusive) |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Jaws.nem](../blob/S1F-StockDriver/artnem/Enemy%20Jaws.nem)_ (32 tiles, Nemesis compressed)
* **Alternate Art Tiles:** _[artnem/Enemy SBZ3 Jaws.nem](../blob/S1F-StockDriver/artnem/Enemy%20SBZ3%20Jaws.nem)_ (32 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Jaws` (VRAM index `$44D`, palette line `1`)
* **Sprite Mappings:** `Map_Jaws` _[_maps/Jaws.asm](../blob/S1F-StockDriver/_maps/Jaws.asm)_
* **Animations:** `Ani_Jaws` _[_anim/Jaws.asm](../blob/S1F-StockDriver/_anim/Jaws.asm)_

`PLC_LZ2` loads the standard art. In Scrap Brain Act 3, `PLC_SBZ3_2` loads alternate art when `NewSBZ3LevelArt` is enabled. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.