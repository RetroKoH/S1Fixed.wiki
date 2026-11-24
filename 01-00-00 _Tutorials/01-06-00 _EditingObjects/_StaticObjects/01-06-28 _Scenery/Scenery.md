| <- $1A: [Collapsing Ledge](./Collapsing-Ledge) | [Object List](./Editing-Objects#object-pointers) | $1D: ["Magic Switch"](./Unused-Magic-Switch) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_011" src="https://github.com/user-attachments/assets/84685e65-9a57-4ddf-b368-3eb1e4fc1078" />

The Scenery object is an object in Sonic the Hedgehog, appearing in Green Hill Zone and Star Light Zone. It is purely a visual object, having no manner of interaction with Sonic whatsoever.

Its appearance depends on the zone it is in:
* **GHZ** - Bridge Stump
* **LZ** - Conveyor Wheel
* **SLZ** - Cannon (for Fireballs)

**NOTE**: There may be plans to amalgamate other visual objects into this object in the future.

# Code
**File:** _[_incObj/1C Scenery.asm](../blob/S1F-StockDriver/_incObj/1C%20Scenery.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |