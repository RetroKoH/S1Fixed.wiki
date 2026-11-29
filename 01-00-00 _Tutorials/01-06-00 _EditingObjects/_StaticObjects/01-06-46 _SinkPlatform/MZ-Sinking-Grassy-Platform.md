| <- $2D: [Burrobot Badnik](./Burrobot-Badnik) | [Object List](./Editing-Objects#object-pointers) | $2F: [MZ Large Grassy Platforms](./MZ-Large-Grassy-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2E_SinkPlatform" src="https://github.com/user-attachments/assets/97a57854-c5c7-4d11-80cb-017b01c63b42" />

The Sinking Grassy Platform is an object in Sonic the Hedgehog, appearing in the higher areas of Marble Zone. Similar to the large moving grassy platforms, this object is solid, composed mostly of purple brick, and covered in grass. It has a distinct arc-like shape, and sits still in the lava. Stepping on this platform will cause it to sink into the lava, which sets off a chain reaction that results in [fire spreading across the entire grassy top](./Burning-Grass).

# Code
**File:** _[_incObj/2E MZ Sinking Grassy Platforms.asm](../blob/S1F-StockDriver/_incObj/2E%20MZ%20Sinking%20Grassy%20Platforms.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object has been split from Object 2F into its own object.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 75px
* **Height:** 32px

**Note:** This object runs unique subroutines for solidity instead of the standard **SolidObject** subroutine.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | StartX | StartX | StartY | StartY |
| **3x** | ~ | ~ | ~ | ~ | SinkPixels | BurnFlag | Children | Children | Children | Children | Children | Children | Children | Children | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2A` | `obSGrass_StartX` | 2 | starting X-axis position |
| `$2C` | `obSGrass_StartY` | 2 | starting Y-axis position |
| `$34` | `obSGrass_SinkPixels` | 1 | pixels the platform has sunk when stood on |
| `$35` | `obSGrass_BurnFlag` | 1 | 0 = not burning; 1 = burning |
| `$36` | `obSGrass_Children` | 8 | OST indices of child objects |