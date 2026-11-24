| <- $5B: [SLZ Staircase Blocks](./SLZ-Staircase-Blocks) | [Object List](./Editing-Objects#object-pointers) | $5D: [SLZ Fan](./SLZ-Fan) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5B_SLZBlocks" src="https://github.com/user-attachments/assets/071c5d1f-d789-4124-8101-c73a04c661ab" />

The Rotating Staircase is an object in Sonic the Hedgehog, appearing in Star Light Zone. It's an amalgamation of multiple block objects that move in a square rotation pattern, making a staircase that morphs and changes regularly.

This object was once a subtype of Object 56.

# Code
**File:** _[5C SLZ Rotating Block Contraption.asm](../blob/S1F-StockDriver/_incObj/5C%20SLZ%20Rotating%20Block%20Contraption.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has 4 subtypes.

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | PrevX | PrevX | ~ | ~ | ~ | ~ | MoveDist | MoveDist | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obRBlock_StartX` | 2 | starting X-axis position |
| `$32` | `obRBlock_StartY` | 2 | starting Y-axis position |
| `$34` | `obRBlock_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |
| `$3A` | `obRBlock_MoveDist` | 2 | distance to move |