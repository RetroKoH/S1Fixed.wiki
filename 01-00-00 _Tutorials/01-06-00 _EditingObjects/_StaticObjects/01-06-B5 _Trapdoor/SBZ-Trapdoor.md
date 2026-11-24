| <- $72: [SBZ Teleporter](./SBZ-Teleporter) | [Object List](./Editing-Objects#object-pointers) | $78: [Caterkiller badnik](./Caterkiller-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="73_Trapdoor" src="https://github.com/user-attachments/assets/e19f3d73-7c46-4c8c-b340-05e9fef39864" />

The Trapdoor is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone. They originally shared an object ID with Object $69 (SBZ Spinning Platforms).

# Code
**File:** _[_incObj/73 SBZ Trapdoor.asm](../blob/S1F-StockDriver/_incObj/73%20SBZ%20Trapdoor.asm)_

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
* **Width:** 75px
* **Height (jumping):** 12px
* **Height (walking):** 13px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | WaitMaster | WaitMaster | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obTrap_WaitTime` | 2 | time until change |
| `$32` | `obTrap_WaitMaster` | 2 | time between changes |