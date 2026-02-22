| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Special Stage Results Chaos Emeralds are objects in Sonic the Hedgehog, appearing at the end of the Special Stage. They appear in the middle of the screen, underneath the [Results Card](./Special-Stage-Results) caption. They are there to show how many emeralds the player has, as well as which ones they currently have.

# Code
**File:** _[_incObj/-- Special Stage Results.asm](../blob/S1F-StockDriver/_incObj/--%20Special%20Stage%20Results.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>The objects no longer use a blank frame to flicker, instead using a re-enabled frame counter to determine when to display.</li>
<li><b>ELECTIVE MOD:</b> A 7th Emerald is added when SuperMod is enabled.</li>
<li><b>ELECTIVE MOD:</b> Slot frames can appear in place of missing emeralds.</li>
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