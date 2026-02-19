| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

Post-Credits Eggman is an object in Sonic the Hedgehog, appearing just after the Credits roll. He appears in one of two manners, depending on whether you got all of the Chaos Emeralds or not.

If all emeralds were obtained, he will stomp down on a piece of text saying "END".  
If all emeralds were not obtained, he will juggle the remaining [emeralds](./Post-Credits-Emeralds) in his hands, with text saying "TRY AGAIN".

# Code
**File:** _[_incObj/-- End Screen Objects.asm](../blob/S1F-StockDriver/_incObj/--%20End%20Screen%20Objects.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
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