| <- $5A: [SLZ Circular Platforms](./SLZ-Circular-Platforms) | [Object List](./Editing-Objects#object-pointers) | $5C: [SLZ Rotating Staircase](./SLZ-Rotating-Staircase) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5B_Staircase" src="https://github.com/user-attachments/assets/0b73243a-0084-46e9-a2e5-a29610b06008" />

The Staircase is an object in Sonic the Hedgehog, found in Star Light Zone. It is a collection of 4 solid blocks that, on first encounter, appear together in a row. When stood upon, they slowly fall, allowing Sonic to progress. A subtype of this object sees the staircase rumble and fall when hit from below.

# Code
**File:** _[_incObj/5B Staircase.asm](../blob/S1F-StockDriver/_incObj/5B%20Staircase.asm)_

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
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | WaitTime | WaitTime | Flag | ChildID | YDistList | YDistList | YDistList | YDistList | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obStair_StartX` | 2 | starting X-axis position |
| `$32` | `obStair_StartY` | 2 | starting Y-axis position |
| `$34` | `obStair_WaitTime` | 2 | time delay for stairs to move |
| `$36` | `obStair_Flag` | 1 | 1 = stood on; $80+ = hit from below |
| `$37` | `obStair_ChildID` | 1 | which child the current object is; $38-$3B |
| `$38` | `obStair_YDistList` | 4 | distance moved by each child object |
| `$3E` | `obStair_Parent` | 2 | address of parent object |