| <- $78: [Caterkiller badnik](./Caterkiller-Badnik) | [Object List](./Editing-Objects#object-pointers) | $7A: [SBZ Sliding Metal Bar](./SBZ-Sliding-Metal-Bar) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_008" src="https://github.com/user-attachments/assets/1593a000-d33a-450a-90d5-9067e328ef9d" />

The Lamppost is an object in Sonic the Hedgehog, appearing in almost all playable stages in the standard game mode **GM_Level**. Its default state is blue, but when Sonic touches it, it turns red. Sonic's progress is saved when this happens, and if he loses a life, he will start at the last lamppost he hit, instead of at the start of the level.

# Code
**File:** _[_incObj/79 Lamppost.asm](../blob/S1F-StockDriver/_incObj/79%20Lamppost.asm)_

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
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | Routine | ~ | Angle | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | SpinTime | SpinTime | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obLamp_StartX` | 2 | starting X-axis position |
| `$32` | `obLamp_StartY` | 2 | starting Y-axis position |
| `$34` | `obLamp_SpinTime` | 2 | length of time to twirl the lamp |