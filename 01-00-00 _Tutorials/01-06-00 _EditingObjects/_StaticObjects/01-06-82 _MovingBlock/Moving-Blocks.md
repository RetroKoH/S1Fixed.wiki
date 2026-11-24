| <- $51: [Smashable Green Block](./Smashable-Green-Block) | [Object List](./Editing-Objects#object-pointers) | $53: [Collapsing Floors](./Collapsing-Floors) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="52_MovingPtBlocks" src="https://github.com/user-attachments/assets/5ee34eee-3700-4c43-b86b-380ba332aaf0" />

Moving Blocks are objects in Sonic the Hedgehog, appearing in Marble, Labyrinth, and Scrap Brain Zone.

# Code
**File:** _[_incObj/52 Moving Blocks.asm](../blob/S1F-StockDriver/_incObj/52%20Moving%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate its behavior.

# Solidity
* **Type:** Top-Solid  

The width for this object is dependent on its subtype.

* **Single Block (Subtype 0x):** 16px
* **Double Block (Subtype 1x):** 32px
* **SBZ Black/Yellow Platform (Subtype 2x):** 32px
* **SBZ Red Horizontal Door (Subtype 3x):** 64px
* **Triple Block (Subtype 4x):** 48px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | WaitTime | WaitTime | MoveFlag | MoveFlag | PrevX | PrevX | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obMBlock_StartX` | 2 | starting X-axis position |
| `$32` | `obMBlock_StartY` | 2 | starting Y-axis position |
| `$34` | `obMBlock_WaitTime` | 2 | time delay before moving platform back - subtype x9/xA only |
| `$36` | `obMBlock_MoveFlag` | 2 | 1 = move platform back to its original position - subtype x9/xA only |
| `$38` | `obMBlock_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |