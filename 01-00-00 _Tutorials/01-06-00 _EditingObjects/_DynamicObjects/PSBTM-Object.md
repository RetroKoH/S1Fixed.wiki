| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="OBJ_PSBTM" src="https://github.com/user-attachments/assets/e3c3de05-1eac-4d25-b776-068d8570a466" />

"PSBTM" is the codename for an object in Sonic the Hedgehog, appearing only on the Title Screen. It takes one of three different forms, two of which are visible and readily apparent to the player. The most obvious of the three is the PRESS START BUTTON text visible at the bottom of the screen. The second is the TM letters at the right-hand side of the emblem. A third, hidden form resides offscreen to the left, taking advantage of the hardware's sprite rendering limitations to block certain sprite pixels from appearing, giving the illusion that Sonic is behind the ribbon of the emblem.

# Code
**File:** _[_incObj/-- Title Screen Objects.asm](../blob/S1F-StockDriver/_incObj/--%20Title%20Screen%20Objects.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>The sprite blocker sub-object has been improved to properly mask Sonic behind the title emblem.</li>
<li><b>ELECTIVE MOD:</b> A menu routine has been added for SaveProgressMod.</li>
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