| <- $60: [Orbinaut badnik](./Orbinaut-Badnik) | [Object List](./Editing-Objects#object-pointers) | $62: [LZ Gargoyle](./LZ-Gargoyle) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="61_LZBlocks" src="https://github.com/user-attachments/assets/c5a53ca9-1f7e-44ea-b4ab-c9471af1b2e1" />

The LZ Blocks are objects in Sonic the Hedgehog, appearing in Labyrinth Zone. This object consists of two block types, an inactive solid block, and a block that sinks when stood upon. A variation of the sinking block exists in the game's code that sinks when pushed, but this one goes unused.

There were two additional subtypes: floating corks and rising platforms. They are now both their own objects.

# Code
**File:** _[_incObj/61 LZ Blocks.asm](../blob/S1F-StockDriver/_incObj/61%20LZ%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | StartY | StartY | ~ | ~ | WaitTime | WaitTime | Flag | ~ | ~ | ~ | ~ | ~ | SinkPixels | ColFlag |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$32` | `obLBlock_StartY` | 2 | starting Y-axis position |
| `$36` | `obLBlock_WaitTime` | 2 | time delay for block movement |
| `$38` | `obLBlock_Flag` | 1 | 1 = untouched; 0 = touched |
| `$3E` | `obLBlock_SinkPixels` | 1 | pixels the platform has sunk when stood on |
| `$3F` | `obLBlock_ColFlag` | 1 | 0 = none; 1 = side collision; -1 = top/bottom collision |