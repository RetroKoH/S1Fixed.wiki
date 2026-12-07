| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_013" src="https://github.com/user-attachments/assets/d6666018-d503-4d53-a30b-c1875c72e0c7" />

The Cannonball is a dynamic object in Sonic the Hedgehog, spawned by the [Ball Hog Badnik](./Ball-Hog-Badnik) in Scrap Brain Zone Acts 1 and 2.

# Overview
The Cannonball spawns 4px ahead of Ball Hog and 12px below its center, moving horizontally at 1px per frame. As it moves, it bounces upward at 3px per frame. Landing on a slope while traveling uphill reverses its horizontal direction. When its fuse timer runs out, the cannonball becomes a [large explosion](./Boss-Explosion). A cannonball that falls below `v_limitbtm + $E0` while its fuse is still running is deleted.

# Code
**File:** _[_incObj/1E Ball Hog.asm](../blob/S1F-StockDriver/_incObj/1E%20Ball%20Hog.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>The Cannonball was formerly object <code>$20</code> in the static object pointer list.</li>
<li>Ball Hog now calculates the fuse time once during initialization, and copies it to each Cannonball.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
</ul>
</details>

# Subtypes
This object has no subtypes. In stock Sonic 1, it had a subtype which was passed down from the Ball Hog to determine the amount of time it had before it exploded. In S1Fixed, the Ball Hog instead uses its subtype to calculate this time once during initialization, and it passes that time down to each Cannonball spawned.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colHarmful` (`$03`) |
| `obColHeight` | `$06` (6px above and below, 12px total) |
| `obColWidth` | `$06` (6px on either side, 12px total) |

Because of its collision type, the Cannonball can always hurt Sonic, even in ball form. When the cannonball detonates, `obColType` is cleared, rendering the explosion as a visual object with no collision whatsoever.

# Object RAM
The Cannonball uses (or reserves) **33** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | ~ | ~ | `obPriority` | `obPriority` | `obHeight` | ~ | `obFrame` | ~ | ~ | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | ~ | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | ~ | ~ | ~ | ~ | ~ |
| **3x** | `obCBall_Time` | `obCBall_Time` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obCBall_Time` | 2 | Fuse timer value initialized by the Ball Hog that spawned it. |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Ball Hog.nem](../blob/S1F-StockDriver/artnem/Enemy%20Ball%20Hog.nem)_ (47 tiles, Nemesis compressed, shared with Ball Hog)
* **VRAM Location:** `ArtTile_Ball_Hog` (VRAM index `$303`, palette line `1`)
* **Sprite Mappings:** `Map_Hog` _[_maps/Ball Hog.asm](../blob/S1F-StockDriver/_maps/Ball%20Hog.asm)_

**Note:** This object has no animation script. `Cbal_Bounce` switches between the two frames every six updates using `obTimeFrame`.

`PLC_SBZ` loads the shared art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.