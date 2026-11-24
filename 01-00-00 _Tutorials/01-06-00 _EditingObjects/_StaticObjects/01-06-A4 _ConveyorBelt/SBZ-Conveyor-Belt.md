| <- $67: [SBZ Convex Wheel](./SBZ-Convex-Wheel) | [Object List](./Editing-Objects#object-pointers) | $69: [SBZ Spinning Platforms](./SBZ-Spinning-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="68_Conveyor" src="https://github.com/user-attachments/assets/caea1baa-83b6-4762-870a-44cf1239f562" />

The Conveyor Belt is an object in Sonic the Hedgehog, found in Scrap Brain Zone Act 2. The actual belt is part of the level's foreground terrain, and the "movement" of the belt is simply a palette cycling routine. This object forces Sonic to move one way or the other, depending on its direction.

# Code
**File:** _[_incObj/68 Conveyor Belt.asm](../blob/S1F-StockDriver/_incObj/68%20Conveyor%20Belt.asm)_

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
| **0x** | Render | Addr | Addr | Addr | ~ | ~ | ~ | ~ | ~ | ~ | XPos | XPos | ~ | ~ | YPos | YPos |
| **1x** | ~ | ~ | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | ~ | Width | ~ | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Speed | Speed | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obConv_Speed` | 2 | speed - can also be negative |