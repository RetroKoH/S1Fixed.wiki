| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Special Stage Entry Effect object is a leftover beta object in Sonic the Hedgehog. It doesn't appear anywhere in the game, but was likely meant to be a means of entry into the Special Stage, from a standard gameplay level.

# Code
**File:** _[_incObj/-- Special Stage Entry (Unused).asm](../blob/S1F-StockDriver/_incObj/--%20Special%20Stage%20Entry%20(Unused).asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>Its art is dynamically loaded with DPLCs via <b>UltraDMAQueue</b>.</li>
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