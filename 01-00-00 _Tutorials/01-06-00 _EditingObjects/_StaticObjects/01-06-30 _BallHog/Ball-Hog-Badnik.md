| <- $1D: ["Magic Switch"](./Unused-Magic-Switch) | [Object List](./Editing-Objects#object-pointers) | $1F: [Crabmeat Badnik](./Crabmeat-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_012" src="https://github.com/user-attachments/assets/38e1f842-50f9-49f1-937a-856157c1d45e" />

The Ball Hog Badnik is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Acts 1 and 2.

# Overview
It drops to the floor when loaded, then stays stationary in one direction, and releases a [cannonball](./Cannonball) each time its hatch opens.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/1E Ball Hog.asm](../blob/S1F-StockDriver/_incObj/1E%20Ball%20Hog.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li>The Ball Hog now preemptively calculates cannonball fuse time once on initialization. This is copied to each spawned cannonball, instead of having every cannonball calculate fuse time on its own.</li>
</ul>
</details>

# Subtypes
Ball Hog's subtype sets the cannonball fuse timer. The subtype is multiplied by 60, with the result stored in `obHog_TimeMaster`. Each cannonball receives that value in `obCBall_Time`.

### Usage
| Level | Subtype | Fuse timer |
| --- | ---: | ---: |
| Scrap Brain 1 | `$06` | 360 |
| Scrap Brain 2 | `$08` | 480 |

**NOTE:** The subtype doesn't determine spawn speed. This is instead determined by `Ani_Hog`. Ball Hog attempts to spawn a cannonball on the first update of mapping frame `$01`, when `obTimeFrame` is `9`. The stock animation reaches that frame once every 210 updates.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$12` (18px on either side, 36px total) | 
| `obColWidth` | `$0C` (12px on either side, 24px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
The Ball Hog uses (or reserves) **39** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obXPos` | `obXPos` | `obXSub` | `obXSub` | `obYPos` | `obYPos` |
| **1x** | `obYSub` | `obYSub` | ~ | ~ | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obFrameTime` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | `obSubtype` | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obHog_TimeMaster` | `obHog_TimeMaster` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obHog_TimeMaster` | 2 | timer applied to the cannonball |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Ball Hog.nem](../blob/S1F-StockDriver/artnem/Enemy%20Ball%20Hog.nem)_ (47 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Ball_Hog` (VRAM index `$303`, palette line `1`)
* **Sprite Mappings:** `Map_Hog` _[_maps/Ball Hog.asm](../blob/S1F-StockDriver/_maps/Ball%20Hog.asm)_ (Only frames `$00–$03` are used by the Ball Hog)
* **Animations:** `Ani_Hog` _[_anim/Ball Hog.asm](../blob/S1F-StockDriver/_anim/Ball%20Hog.asm)_

`PLC_SBZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.