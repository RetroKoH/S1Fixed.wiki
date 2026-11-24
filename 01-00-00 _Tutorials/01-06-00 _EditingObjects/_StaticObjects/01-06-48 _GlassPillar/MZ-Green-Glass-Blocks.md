| <- $2F: [MZ Large Grassy Platforms](./MZ-Large-Grassy-Platforms) | [Object List](./Editing-Objects#object-pointers) | $31: [Chained Stompers](./Chained-Stompers) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="30_GlassBlock" src="https://github.com/user-attachments/assets/adfeb8b9-1e48-40c0-9bd5-953ef82b3160" />

The Green Glass Block is an object in Sonic the Hedgehog, appearing in the lower areas of Marble Zone. Each glass block object consists of the glass pillar itself, along with a sheen that runs up and down the pillar. Some move up and down slowly, posing as a crushing hazard, while others stay completely still until you hit a connected [button switch](./Button).

This object is planned to utilize subsprites for the white shine.

# Code
**File:** _[_incObj/30 MZ Large Green Glass Blocks.asm](../blob/S1F-StockDriver/_incObj/30%20MZ%20Large%20Green%20Glass%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes.

# Solidity
* **Type:** Full
* **Width:** 43px
* **Height (jumping):** 72px
* **Height (walking):** 73px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | DistY | DistY | MoveMode | JumpInit | SinkDist | SinkDist | SinkDelay | ~ | ~ | ~ | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obGlass_StartY` | 2 | starting Y-axis position |
| `$32` | `obGlass_DistY` | 2 | distance block moves when switch is pressed |
| `$34` | `obGlass_MoveMode` | 1 | 1 when block moves after switch is pressed |
| `$35` | `obGlass_JumpInit` | 1 | 1 when block has been jumped on at least once |
| `$36` | `obGlass_SinkDist` | 2 | distance to make block sink when jumped on (unused type 3 block) |
| `$38` | `obGlass_SinkDelay` | 1 | time to delay block sinking |
| `$3E` | `obGlass_Parent` | 2 | RAM address of parent object |