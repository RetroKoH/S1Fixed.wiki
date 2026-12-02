| <- $73: [SBZ Trapdoor](./SBZ-Trapdoor) | [Object List](./Editing-Objects#object-pointers) | $79: [Lamppost](./Lamppost) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="78_Caterkiller" src="https://github.com/user-attachments/assets/85fcc06c-f23c-4bd4-bca7-ede33c04e2a8" />

The Caterkiller Badnik is an object in Sonic the Hedgehog, appearing in Marble and Scrap Brain Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Caterkiller consists of multiple moving parts, and can only be attacked at the head. If its body is attacked, the spikes will deal damage to Sonic, and it will break apart into pieces. It crawls along the ground, turning at ledges.

# Code
**File:** _[_incObj/78 Caterkiller.asm](../blob/S1F-StockDriver/_incObj/78%20Caterkiller.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li><b><a href="./Caterkiller-Collision-Fix">BUGFIX</a>:</b> Its hitbox collision has been fixed, allowing Sonic to roll into its head safely.</li>
</ul>
</details>

# Collision
* **Height:** 8px
* **Width:** 8px
* **Collision Type (Head):** Enemy  
Collision with this object's hitbox will destroy it if Sonic is spinning or invincible, and hurt Sonic otherwise.  
* **Collision Type (Body):** Special  
This object has unique collision properties. Collision with it will hurt Sonic (if Sonic can be hurt), and will then send all parts of the Caterkiller bouncing in various directions.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY/Inertia | VelY/Inertia | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | ~ | ~ | ~ |
| **2x** | ColHeight | ColWidth | Status | DispWid | Routine | 2ndRout | Angle | ~ | ~ | WaitTime | ColType | ~ | FloorMap | FloorMap | FloorMap | FloorMap |
| **3x** | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | FloorMap | SegmentPos | Mode | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$14` | `obCat_Inertia` | 2 | formerly obInertia. Needed to change after shifting SSTs for the Priority Manager. |
| `$29` | `obCat_WaitTime` | 1 | time to wait between actions |
| `$2C` | `obCat_FloorMap` | 16 | height map of floor beneath caterkiller (16 bytes) |
| `$3C` | `obCat_SegmentPos` | 1 | segment position - starts as 0/4/8/$A, increments as it moves |
| `$3D` | `obCat_Mode` | 1 | bit 4 (+$10) = mouth is open/segment moving up; bit 7 (+$80) = update animation |
| `$3E` | `obCat_Parent` | 2 | address of OST of parent object (4 bytes - high byte is obCat_segment_pos) |

`VelY` and `Inertia` share `$14–$15` in different movement phases. `FloorMap` is the 16-byte height history used by following body segments.