| <- $7D: [Hidden Bonus Flags](./Hidden-Bonus-Flags) | [Object List](./Editing-Objects#object-pointers) |
| :--- | ---: |

<img width="320" height="240" alt="S1Fixed_007" src="https://github.com/user-attachments/assets/03bb832c-f3ef-453c-a473-85c12f1ed531" />

The Large Sliding Platform is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Act 3, though it can also be placed in Labyrinth Zone via Debug Mode. It is linked to a switch ID, and if that switch is hit, the platform will move downward in a diagonal motion before settling.

This was once a subtype of the SBZ Stomper object in Sonic 1, along with SBZ's Sliding Metal Bar.

# Code
**File:** _[_incObj/7F SBZ3 Large Sliding Platform.asm](../blob/S1F-StockDriver/_incObj/7F%20SBZ3%20Large%20Sliding%20Platform.asm)_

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
* **Width:** 139px
* **Height (jumping):** 64px
* **Height (walking):** 65px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | ButtonFlag | ButtonNum | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSlid_StartX` | 2 | starting X-axis position |
| `$32` | `obSlid_StartY` | 2 | starting Y-axis position |
| `$34` | `obSlid_ButtonFlag` | 1 | flag set when associated button is pressed |
| `$35` | `obSlid_ButtonNum` | 1 | button number associated with door |