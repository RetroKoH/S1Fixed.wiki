| <- $87: [Ending Sonic](./Ending-Sonic) | [Object List](./Editing-Objects#object-pointers) | $89: [Ending Logo](./Ending-Logo) -> |
| :--- | :---: | ---: |

The Ending Emeralds are objects in Sonic the Hedgehog, appearing in the Ending Sequence, but only if all emeralds were obtained. [Sonic](./Ending-Sonic) releases them at the end of the sequence to restore the island, in a bonus scene.

# Code
**File:** _[_incObj/-- Ending Sequence Objects.asm](../blob/S1F-StockDriver/_incObj/--%20Ending%20Sequence%20Objects.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li><b>ELECTIVE MOD:</b> A 7th Emerald is added when SuperMod is enabled.</li>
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