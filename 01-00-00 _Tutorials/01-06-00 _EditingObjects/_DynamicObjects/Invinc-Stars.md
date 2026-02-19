| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_015" src="https://github.com/user-attachments/assets/1efb77cc-872e-44d1-8f13-ba14b1c2bf39" />

The Invincibility Stars object is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode **GM_Level**, along with Sonic. It is spawned when Sonic breaks open a [monitor](./Monitor) containing the invincibility [icon](./Monitor-Contents). The Invincibility Stars make use of the Subsprite system, along with a position tracking table, to create a trailing effect that follows Sonic for the duration of the powerup.

# Code
**File:** _[_incObj/-- Invincibility.asm](../blob/S1F-StockDriver/_incObj/--%20Invincibility.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>Its art is dynamically loaded with DPLCs via <b>UltraDMAQueue</b>.</li>
<li>The object has been reworked to utilize sub-sprites for the star trail.</li>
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
