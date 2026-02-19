| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Special Stage Results Card is an object in Sonic the Hedgehog, appearing at the end of the Special Stage. It flies in from offscreen, settling in the middle of the screen, displaying a message pertaining to the Special Stage, or the Chaos Emeralds. It also tallies earned score bonuses, before advancing the game to the next level.

# Code
**File:** _[_incObj/-- Special Stage Results.asm](../blob/S1F-StockDriver/_incObj/--%20Special%20Stage%20Results.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>This object's art loading has been greatly optimized, and uses less VRAM. (Credit: TheBlad768, RetroKoH).</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |