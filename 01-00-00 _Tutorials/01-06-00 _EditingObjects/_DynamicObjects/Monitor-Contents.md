| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Monitor Contents icon is an object in Sonic the Hedgehog, spawned by [Monitors](./Monitor) when they are broken open. Once they appear, they rise into the air for a few moments before pausing. At this stage, they grant their designated powerup before disappearing.

# Code
**File:** _[_incObj/26 Monitor (Contents sub-object).asm](../blob/S1F-StockDriver/_incObj/26%20Monitor%20(Contents%20sub-object).asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>The numerous branches checking the icon's subtype has been replaced with a look-up table.</li>
</ul>
</details>

# Subtypes
There are a variety of monitor types that will be outlined here.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |