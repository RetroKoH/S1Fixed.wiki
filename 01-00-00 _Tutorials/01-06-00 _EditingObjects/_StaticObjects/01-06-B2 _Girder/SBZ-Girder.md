| <- $6F: [SBZ Spinning Conveyor Platforms](./SBZ-Spinning-Conveyor-Platforms) | [Object List](./Editing-Objects#object-pointers) | $71: [Invisible Solid Barrier](./Invisible-Solid-Barrier) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="70_Girder" src="https://github.com/user-attachments/assets/9c87ba6a-913a-4f7f-b303-c4104e165f15" />

The Girder is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Act 1. It moves in a specific triangular pattern, posing as a crushing hazard unless navigated very carefully.

# Code
**File:** _[_incObj/70 Girder Block.asm](../blob/S1F-StockDriver/_incObj/70%20Girder%20Block.asm)_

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
* **Width:** 107px
* **Height (jumping):** 24px
* **Height (walking):** 25px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | PrevX | PrevX | MoveTime | MoveTime | MoveDelay | MoveSetting | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obGird_StartX` | 2 | starting X-axis position |
| `$32` | `obGird_StartY` | 2 | starting Y-axis position |
| `$34` | `obGird_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |
| `$36` | `obGird_MoveTime` | 2 | duration for movement in a direction |
| `$38` | `obGird_MoveDelay` | 1 | delay for movement |
| `$39` | `obGird_MoveSetting` | 1 | which movement settings to use (0/8/16/24) |