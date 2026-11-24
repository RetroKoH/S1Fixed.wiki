| <- $69: [SBZ Spinning Platforms](./SBZ-Spinning-Platforms) | [Object List](./Editing-Objects#object-pointers) | $6B: [SBZ Stomper](./SBZ-Stomper) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="6A_Buzzsaws" src="https://github.com/user-attachments/assets/bd5f9e57-baf0-41a5-9a8f-fced7436f4a9" />

Buzzsaws are objects in Sonic the Hedgehog, appearing in Scrap Brain Zone. They take various forms, either as pizza cutter-like contraptions that move back and forth, or up and down, or as runaway buzzsaws that dash after Sonic.

# Code
**File:** _[_incObj/6A Saws and Pizza Cutters.asm](../blob/S1F-StockDriver/_incObj/6A%20Saws%20and%20Pizza%20Cutters.asm)_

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
| **1x** | YPos | YPos | VelX | VelX | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | GroundFlag | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSaw_StartX` | 2 | starting X-axis position |
| `$32` | `obSaw_StartY` | 2 | starting Y-axis position |
| `$34` | `obSaw_GroundFlag` | 1 | flag set when the ground saw appears |