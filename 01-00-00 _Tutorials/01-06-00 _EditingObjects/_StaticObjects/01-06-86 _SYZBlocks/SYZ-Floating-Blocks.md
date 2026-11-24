| <- $55: [Basaran badnik](./Basaran-Badnik) | [Object List](./Editing-Objects#object-pointers) | $57: [Spiked Ball and Chain](./Spiked-Ball-and-Chain) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="56_SYZBlocks" src="https://github.com/user-attachments/assets/ee1e8ff9-5988-41a8-8697-0e2e5a8a4c8a" />

The Floating Blocks are objects in Sonic the Hedgehog. The Floating Blocks are found in Spring Yard Zone. Labyrinth Zone's doors and Star Light Zone's Rotating Stairs were subtypes of this object, but have since been split off into their own objects.

# Code
**File:** _[_incObj/56 SYZ Floating Blocks.asm](../blob/S1F-StockDriver/_incObj/56%20SYZ%20Floating%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate its size and behavior.

# Solidity
Every subtype has the following **SolidObject** parameters.  
* **Type:** Full
* **Width:** _obDispWid_ + 11
* **Height (jumping):** _obHeight_
* **Height (walking):** _obHeight_ + 1

### Small blocks
* **obDispWid:** 16px
* **obHeight:** 16px

### Large Up/Down Moving Blocks
* **obDispWid:** 32px
* **obHeight:** 32px

### Vertical Doors
* **obDispWid:** 16px
* **obHeight:** 32px

### 2x2 Square Block from SYZ3
* **obDispWid:** 32px
* **obHeight:** 26px

### Unused Vertical Square Barrier
* **obDispWid:** 16px
* **obHeight:** 39px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | PrevX | PrevX | ~ | ~ | MoveFlag | ~ | MoveDist | MoveDist | ButtonNum | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obFBlock_StartX` | 2 | starting X-axis position |
| `$32` | `obFBlock_StartY` | 2 | starting Y-axis position |
| `$34` | `obFBlock_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |
| `$38` | `obFBlock_MoveFlag` | 1 | 1 = block/door is moving |
| `$3A` | `obFBlock_MoveDist` | 2 | distance to move |
| `$3C` | `obFBlock_ButtonNum` | 1 | which button the block is linked to (2nd digit of subtype) |