| <- $46: [MZ Bricks](./MZ-Bricks) | [Object List](./Editing-Objects#object-pointers) | $48: [Eggman's Swinging Ball](./Eggman's-Swinging-Ball) -> |
| :--- | :---: | ---: |

The Bumper is an object in Sonic the Hedgehog, appearing in Spring Yard Zone. When collided with, Bumpers repel Sonic away, and grant 10 points. They only give points for the first 10 times they are hit. For every hit after that, they grant no points.

# Code
**File:** _[_incObj/47 Bumper.asm](../blob/S1F-StockDriver/_incObj/47%20Bumper.asm)_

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
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |