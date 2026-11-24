| <- $19: [GHZ Giant Ball](./GHZ-Giant-Ball) | [Object List](./Editing-Objects#object-pointers) | $1C: [Scenery](./Scenery) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_009" src="https://github.com/user-attachments/assets/a8459097-1f8f-4370-9c7a-63ee442bd238" />

The Collapsing Ledge is an object in Sonic the Hedgehog, appearing in Green Hill Zone. It functions as an extension to the surrounding terrain, enabling Sonic to walk on it for a short time. As soon as Sonic lands on it, however, it will begin to crumble and fall apart. If Sonic doesn't move off of it quickly, he will fall.

# Code
**File:** _[_incObj/1A Collapsing Ledge (part 1).asm](../blob/S1F-StockDriver/_incObj/1A%20Collapsing%20Ledge%20(part%201).asm)_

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
* **Type:** Top-Solid
* **Width:** 100px

**Note:** This object doesn't have a single defined height like fully solid objects do, but it does utilize a heightmap in order to correctly position Sonic along its sloped surface.

# Object Status Table
    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | TouchFlag | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obLedge_WaitTime` | 1 | time between touching the ledge and it collapsing |
| `$31` | `obLedge_TouchFlag` | 1 | flag set when ledge is stood on |

After fragmentation, `obMap` points directly at one sprite piece and the wait byte supplies that fragment's fall delay.
