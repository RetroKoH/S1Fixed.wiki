| <- $45: [MZ Sideways Stompers](./MZ-Sideways-Stompers) | [Object List](./Editing-Objects#object-pointers) | $47: [SYZ Bumper](./SYZ-Bumper) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="46_MZBrick" src="https://github.com/user-attachments/assets/6edd4b55-11c5-4f9f-87d0-98d8c32c8c74" />

The Purple Brick is an object in Sonic the Hedgehog, appearing in Marble Zone. It's simply a solid block object, but certain variants bob up and down in the ceiling, and some of them fall, which pose a crushing hazard.

# Code
**File:** _[_incObj/46 MZ Bricks.asm](../blob/S1F-StockDriver/_incObj/46%20MZ%20Bricks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li><BUGFIX:</i> The visual popping that occurs with falling bricks has been fixed. <i>(Credit: RetroKoH)</i></li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its behavior.

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBrick_StartY` | 2 | starting Y-axis position |