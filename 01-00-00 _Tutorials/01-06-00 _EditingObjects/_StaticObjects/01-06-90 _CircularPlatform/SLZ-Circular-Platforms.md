| <- $59: [SLZ Elevator](./SLZ-Elevator) | [Object List](./Editing-Objects#object-pointers) | $5B: [SLZ Staircase Blocks](./SLZ-Staircase-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5A_Circle_Platform" src="https://github.com/user-attachments/assets/044746f5-ad92-401a-8b3d-69c833583978" />

The Circling Platform is an object in Sonic the Hedgehog, found in Star Light Zone. It is a small platform that moves in a circular motion. They are found in groups of three.

# Code
**File:** _[_incObj/5A SLZ Circling Platform.asm](../blob/S1F-StockDriver/_incObj/5A%20SLZ%20Circling%20Platform.asm)_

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
* **Type:** Top-Solid
* **Width:** 24px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obCirc_StartX` | 2 | starting X-axis position |
| `$32` | `obCirc_StartY` | 2 | starting Y-axis position |