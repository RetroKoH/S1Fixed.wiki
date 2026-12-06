| <- $50: [Yadrin badnik](./Yadrin-Badnik) | [Object List](./Editing-Objects#object-pointers) | $52: [Moving Blocks](./Moving-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="51_SmashBlock" src="https://github.com/user-attachments/assets/4d008129-0fae-4e6b-9a29-ac43642e1c36" />

The Smashable Wall is an object in Sonic the Hedgehog, appearing in Marble Zone. It serves as solid block obstacle, but by rolling into it from above, Sonic can bust through it, smashing it to bits, and allowing him to proceed.

# Code
**File:** _[_incObj/51 Smashable Green Block.asm](../blob/S1F-StockDriver/_incObj/51%20Smashable%20Green%20Block.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | HitCount | HitCount | SonicAnim | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSmab_HitCount` | 2 | number of blocks hit + enemies previously hit in a single jump |
| `$32` | `obSmab_SonicAnim` | 1 | Sonic's current animation number |