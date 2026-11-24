| <- $3E: [Prison Capsule](./Prison-Capsule) | [Object List](./Editing-Objects#object-pointers) | $40: [Moto Bug Badnik](./Moto-Bug-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="3F_LargeHorizDoor" src="https://github.com/user-attachments/assets/86a84143-65fc-4067-95c8-47403ca17609" />

The Large Horizontal Door is an object in Sonic the Hedgehog, found in Labyrinth Zone, as well as Scrap Brain Zone Act 3. This object was once a part of the overly complex amalgamation that was the Floating Blocks object: Object 56.

# Code
**File:** _[_incObj/3F LZ Large Horizontal Door.asm](../blob/S1F-StockDriver/_incObj/3F%20LZ%20Large%20Horizontal%20Door.asm)_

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
* **Width:** 75px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | PrevX | PrevX | ~ | ~ | MoveFlag | ~ | MoveDist | MoveDist | ButtonNum | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obDoorH_StartX` | 2 | starting X-axis position |
| `$32` | `obDoorH_StartY` | 2 | starting Y-axis position |
| `$34` | `obDoorH_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |
| `$38` | `obDoorH_MoveFlag` | 1 | 1 = block/door is moving |
| `$3A` | `obDoorH_MoveDist` | 2 | distance to move |
| `$3C` | `obDoorH_ButtonNum` | 1 | which button the block is linked to (2nd digit of subtype) |