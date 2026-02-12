| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_010" src="https://github.com/user-attachments/assets/e71c26f2-0a18-47b9-93dd-ec62c73bed44" />

The Water Surface is a dynamic object in Sonic the Hedgehog, appearing in Labyrinth Zone, as well as Scrap Brain Zone Act 3. It is purely a visual object, having no manner of interaction with Sonic whatsoever. It's likely that the main purpose of this object is to mask CRAM artifacts that may appear as a result of the water overlay effect performed by the game's engine.

# Code
**File:** _[_incObj/-- Water Surface.asm](../blob/S1F-StockDriver/_incObj/--%20Water%20Surface.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>The object now utilizes subsprites, requiring only one instance instead of two.</li>
<li><b>ELECTIVE MOD:</b> The object can utilize sprites and animation from Sonic 2's Chemical Plant Zone instead of the default sprites and animation.</li>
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