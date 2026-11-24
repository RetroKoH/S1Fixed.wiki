| <- $53: [Collapsing Floors (MZ, SLZ, SBZ)](./Collapsing-Floors) | [Object List](./Editing-Objects#object-pointers) | $56: [SYZ Floating Blocks](./SYZ-Floating-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="55_Basaran" src="https://github.com/user-attachments/assets/e8afe022-259d-4160-b650-53bcd07dd926" />

The Basaran Badnik (aka Batbrain) is an object in Sonic the Hedgehog, appearing in Marble Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Basaran hides upside-down in the ceiling. When Sonic approaches, it falls until it meets Sonic and flies forward to attack.

# Code
**File:** _[_incObj/55 Basaran.asm](../blob/S1F-StockDriver/_incObj/55%20Basaran.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | SonicPosY | SonicPosY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBas_SonicPosY` | 2 | Sonic's Y-axis position |