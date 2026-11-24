| <- $4D: [SYZ Spikebar](./SYZ-Spikebar) | [Object List](./Editing-Objects#object-pointers) | $4F: [Splats Badnik](./Splats-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="4E_LavaWall" src="https://github.com/user-attachments/assets/ba66d144-7314-4ab8-9bab-a2fd02d1d9bb" />

The Wall of Lava is an object in Sonic the Hedgehog, appearing in the lowest section of Marble Zone Act 2. The object lies in wait, and once Sonic approaches, it begins moving forward, forcing Sonic to stay ahead of it. It is solid and harmful, so it will not only deal damage, but it will keep pushing Sonic forward afterwards.

# Code
**File:** _[_incObj/4E Wall of Lava.asm](../blob/S1F-StockDriver/_incObj/4E%20Wall%20of%20Lava.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 43px
* **Height (jumping):** 24px
* **Height (walking):** 25px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ShieldProp | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | MoveFlag | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$36` | `obLWall_MoveFlag` | 1 | flag to start wall moving |
| `$3E` | `obLWall_Parent` | 2 | RAM address of parent object |