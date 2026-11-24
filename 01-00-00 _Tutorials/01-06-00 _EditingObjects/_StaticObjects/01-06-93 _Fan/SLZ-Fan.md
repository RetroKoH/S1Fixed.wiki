| <- $5C: [SLZ Rotating Staircase](./SLZ-Rotating-Staircase) | [Object List](./Editing-Objects#object-pointers) | $5E: [SLZ Seesaw](./SLZ-Seesaw) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5D_Fan" src="https://github.com/user-attachments/assets/f41e9fee-2301-4ae2-84ec-430bd54f953a" />

The Fan is an object in Sonic the Hedgehog, found in Star Light Zone. It blows strong wind that pushes Sonic back, preventing him from accessing the area beyond it. One subtype of the object will blow air constantly, while the other stops periodically, allowing Sonic a brief opportunity to pass by.

# Code
**File:** _[_incObj/5D Fan.asm](../blob/S1F-StockDriver/_incObj/5D%20Fan.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Time | Time | Switch | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30–$31` | `obFan_Time` | 2 | time between switching on/off |
| `$32` | `obFan_Switch` | 1 | on/off switch |