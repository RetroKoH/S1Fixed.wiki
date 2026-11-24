| <- $17: [Spiked Log Helix](./Spiked-Log-Helix) | [Object List](./Editing-Objects#object-pointers) | $19: [GHZ Giant Ball](./GHZ-Giant-Ball) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_007" src="https://github.com/user-attachments/assets/402976a0-dd03-43c4-88d7-ff55cf337c84" />

The Platform is an object in Sonic the Hedgehog, appearing in various zones. It is a rectangular, top-solid platform, often moving, sometimes falling, that can be stood upon. When Sonic lands on it, it will sink ever so slightly downward.

# Code
**File:** _[_incObj/18 Platforms.asm](../blob/S1F-StockDriver/_incObj/18%20Platforms.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its behavior.

# Solidity
* **Type:** Top-Solid
* **Width:** 32px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | Angle | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | PrevX | PrevX | BaseY | BaseY | WaitTime | WaitTime | SinkPixels | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obPlat_StartX` | 2 | starting X-axis position |
| `$32` | `obPlat_StartY` | 2 | starting Y-axis position |
| `$34` | `obPlat_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |
| `$36` | `obPlat_BaseY` | 2 | y position ignoring dip when Sonic is on the platform |
| `$38` | `obPlat_WaitTime` | 2 | time delay for platform moving when stood on |
| `$3A` | `obPlat_SinkPixels` | 1 | pixels the platform has sunk when stood on |