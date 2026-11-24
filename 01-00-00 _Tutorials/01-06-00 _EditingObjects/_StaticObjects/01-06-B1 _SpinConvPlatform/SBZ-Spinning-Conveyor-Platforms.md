| <- $6E: [SBZ Electric Orb](./SBZ-Electric-Orb) | [Object List](./Editing-Objects#object-pointers) | $70: [SBZ Girder](./SBZ-Girder) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="6F_SpinConv" src="https://github.com/user-attachments/assets/86b3b3b6-0e04-4ef7-8e0e-5c7551c007f0" />

Spinning Conveyor Platforms are objects in Sonic the Hedgehog, appearing in Scrap Brain Zone Act 1. Their code shares many similarities to the Labyrinth Zone's [Conveyor Platforms](./LZ-Conveyor-Platforms).

# Code
**File:** _[_incObj/6F SBZ Spin Platform Conveyor.asm](../blob/S1F-StockDriver/_incObj/6F%20SBZ%20Spin%20Platform%20Conveyor.asm)_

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
* **Height (jumping):** 7px
* **Height (walking):** 8px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | SpawnerType |
| **3x** | CenterX | CenterX | PrevX | PrevX | TargetX | TargetX | TargetY | TargetY | CornerNext | CornerCount | CornerInc | Reverse | DataAddr | DataAddr | DataAddr | DataAddr |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2F` | `SpinCon_SpawnerType` | 1 | saved subtype |
| `$30` | `SpinCon_CenterX` | 2 | approximate X-axis position of center of conveyor |
| `$32` | `SpinCon_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |
| `$34` | `SpinCon_TargetX` | 2 | target X-axis position to move platform towards |
| `$36` | `SpinCon_TargetY` | 2 | target Y-axis position to move platform towards |
| `$38` | `SpinCon_CornerNext` | 1 | index of next corner position |
| `$39` | `SpinCon_CornerCount` | 1 | total number of corners +1, times 4 |
| `$3A` | `SpinCon_CornerInc` | 1 | amount to add to corner index (4 or -4) |
| `$3B` | `SpinCon_Reverse` | 1 | 1 = conveyors run in reverse |
| `$3C` | `SpinCon_DataAddr` | 4 | address where platform's position data is located |