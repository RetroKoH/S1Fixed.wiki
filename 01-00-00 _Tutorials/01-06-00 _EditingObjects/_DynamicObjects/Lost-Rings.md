| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Lost Rings are objects in Sonic the Hedgehog, spawned in when Sonic takes damage. Upon being spawned, they duplicate themselves to match the number of rings lost when you get hit. After spawning is finished, they more apart in various directions. When 32 or more rings are lost, 32 lost rings will scatter apart in two rings, an inner and an outer ring. They bounce off floors, but not walls or ceilings. After a few seconds, they disappear forever.

# Code
**File:** _[_incObj/25 Rings.asm](../blob/S1F-StockDriver/_incObj/25%20Rings.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li><b>BUGFIX:</b> Rings' timers no longer reset when a new batch is spawned.</li>
<li><b>ELECTIVE MOD:</b> The Lightning Shield magnetizes rings, attracting them to Sonic.</li>
<li><b>ELECTIVE MOD:</b> Badniks can drop rings instead of animals.</li>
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