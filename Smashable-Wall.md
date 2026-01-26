| <- $3B: [Purple Rock](./Purple-Rock) | [Object List](./Editing-Objects#object-pointers) | $3D: [Vertical Door](./Vertical-Door) -> |
| :--- | :---: | ---: |

The Smashable Wall is an object in Sonic the Hedgehog, appearing in Green Hill and Star Light Zone. It normally serves as solid wall obstacle, but by rolling into it at high speed, Sonic can break it apart, clearing the way.

# Code
**File:** _[_incObj/3C Smashable Wall.asm](../blob/S1F-StockDriver/_incObj/3C%20Smashable%20Wall.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |