| <- $3C: [Smashable Wall](./Smashable-Wall) | [Object List](./Editing-Objects#object-pointers) | $3E: [Prison Capsule](./Prison-Capsule) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="3D_VertDoor" src="https://github.com/user-attachments/assets/d3a3ddd1-106c-4c40-b97e-347d1e55d64c" />

The Vertical Door is an object in Sonic the Hedgehog, found in Labyrinth Zone, as well as Scrap Brain Zone Act 3. This object was once a part of the overly complex amalgamation that was the Floating Blocks object: Object 56. The Vertical Door from Spring Yard will be combined with this one.

# Code
**File:** _[_incObj/3D LZ Vertical Door.asm](../blob/S1F-StockDriver/_incObj/3D%20LZ%20Vertical%20Door.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
The subtype's lower nybble dictates the ID of the switch that triggers the door. The upper nybble has no effect on the object.

# Solidity
* **Type:** Full
* **Width:** 19px
* **Height (jumping):** 32px
* **Height (walking):** 33px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | StartY | StartY | ~ | ~ | ~ | ~ | MoveFlag | ~ | MoveDist | MoveDist | ButtonNum | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$32` | `obDoorV_StartY` | 2 | starting Y-axis position |
| `$38` | `obDoorV_MoveFlag` | 1 | 1 = block/door is moving |
| `$3A` | `obDoorV_MoveDist` | 2 | distance to move |
| `$3C` | `obDoorV_ButtonNum` | 1 | which button the block is linked to (2nd digit of subtype) |