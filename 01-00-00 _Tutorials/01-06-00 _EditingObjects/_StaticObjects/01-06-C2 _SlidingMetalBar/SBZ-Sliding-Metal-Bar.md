| <- $79: [Lamppost](./Lamppost) | [Object List](./Editing-Objects#object-pointers) | $7D: [Hidden Bonus Flags](./Hidden-Bonus-Flags) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_006" src="https://github.com/user-attachments/assets/6118ebba-198d-486d-9579-6d22b7acfa65" />

The Sliding Metal Bar is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Acts 1 and 2. It is linked to a switch ID, and if that switch is hit, the bar will move out and stay in place briefly, before retracting.

This was once a subtype of the SBZ Stomper object in Sonic 1, along with SBZ3's Large Sliding Platform.

# Code
**File:** _[_incObj/7A SBZ Metal Sliding Bar.asm](../blob/S1F-StockDriver/_incObj/7A%20SBZ%20Metal%20Sliding%20Bar.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object was once a subtype of Object 6B. It is now its own object.</li>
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
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | WaitTime | ButtonFlag | DistMoved | DistMoved | DistToMove | DistToMove | ButtonNum | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obMBar_StartX` | 2 | starting X-axis position |
| `$32` | `obMBar_StartY` | 2 | starting Y-axis position |
| `$34` | `obMBar_WaitTime` | 1 | time until next action |
| `$35` | `obMBar_ButtonFlag` | 1 | flag set when associated button is pressed |
| `$36` | `obMBar_DistMoved` | 2 | distance moved |
| `$38` | `obMBar_DistToMove` | 2 | distance to move |
| `$3A` | `obMBar_ButtonNum` | 1 | button number associated with door |