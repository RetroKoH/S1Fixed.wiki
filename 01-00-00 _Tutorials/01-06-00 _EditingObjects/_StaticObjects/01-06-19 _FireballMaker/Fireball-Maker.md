| <- $12: [SYZ Light](./SYZ-Light) | [Object List](./Editing-Objects#object-pointers) | $14: [Wrecking Ball](./Wrecking-Ball) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_002" src="https://github.com/user-attachments/assets/028c48c3-e204-4d17-8109-bf2112120554" />

The Fireball Maker is an object in Sonic the Hedgehog, present in Marble and Star Light Zone. It is not visible, nor can it be interacted with directly. Its purpose is to spawn [Fireball](./Fireball) objects into the air, which pose as harmful obstacles for Sonic.

# Code
**File:** _[_incObj/13 Fire Ball Maker.asm](../blob/S1F-StockDriver/_incObj/13%20Fire%20Ball%20Maker.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The Fireball spawned by this object has been split into its own object.</li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its firing rate, as well as the movement properties of the Fireballs it spawns.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | ~ | ~ | ~ | ~ | ~ | ~ | XPos | XPos | ~ | ~ | YPos | YPos |
| **1x** | ~ | ~ | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | ~ | ~ | ~ | ~ | ~ | FrameTime* |
| **2x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | SpawnTimer | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obFireM_SpawnTimer` | 1 | spawn timer (replacing obDelayAni) |

**Notes:**
* `FrameTime` is the current spawn countdown; `SpawnTimer` stores its reload value.
