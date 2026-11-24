| <- $62: [LZ Gargoyle](./LZ-Gargoyle) | [Object List](./Editing-Objects#object-pointers) | $64: [Bubbler](./Bubbler) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="63_ConvPlatform" src="https://github.com/user-attachments/assets/eda3a745-8648-4c55-8253-2d57cbd6442f" />

Conveyor Platforms are objects in Sonic the Hedgehog, appearing in Labyrinth Zone. Their code shares many similarities to the Scrap Brain Zone's [Spinning Conveyor Platforms](./SBZ-Spinning-Conveyor-Platforms).

# Code
**File:** _[_incObj/63 LZ Conveyor.asm](../blob/S1F-StockDriver/_incObj/63%20LZ%20Conveyor.asm)_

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
* **Width:** 16px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | SpawnerType |
| **3x** | CenterX | CenterX | ~ | ~ | TargetX | TargetX | TargetY | TargetY | CornerNext | CornerCount | CornerInc | Reverse | DataAddr | DataAddr | DataAddr | DataAddr |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2F` | `LCon_SpawnerType` | 1 | saved subtype |
| `$30` | `LCon_CenterX` | 2 | approximate x position of center of conveyor |
| `$34` | `LCon_TargetX` | 2 | target X-axis position to move platform towards |
| `$36` | `LCon_TargetY` | 2 | target Y-axis position to move platform towards |
| `$38` | `LCon_CornerNext` | 1 | index of next corner position |
| `$39` | `LCon_CornerCount` | 1 | total number of corners +1, times 4 |
| `$3A` | `LCon_CornerInc` | 1 | amount to add to corner index (4 or -4) |
| `$3B` | `LCon_Reverse` | 1 | 1 = conveyors run in reverse |
| `$3C` | `LCon_DataAddr` | 4 | address where platform's position data is located |