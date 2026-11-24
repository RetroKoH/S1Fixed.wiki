| <- $7A: [SBZ Sliding Metal Bar](./SBZ-Sliding-Metal-Bar) | [Object List](./Editing-Objects#object-pointers) | $7F: [SBZ3 Large Sliding Platform](./SBZ3-Large-Sliding-Platform) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="7D_BonusFlag" src="https://github.com/user-attachments/assets/9e2c8d0a-c266-46ad-9698-149c054bb526" />

The Hidden Bonus Flag is an object in Sonic the Hedgehog, appearing at the end of every first and second Act, just above the [Signpost](./Signpost). It is invisible at first, but if Sonic finds it, it appears, granting Sonic points equal to the amount displayed on the flag.

# Code
**File:** _[_incObj/7D Hidden Bonuses.asm](../blob/S1F-StockDriver/_incObj/7D%20Hidden%20Bonuses.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBonus_WaitTime` | 2 | length of time to display bonus sprites |