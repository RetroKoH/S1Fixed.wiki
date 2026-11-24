| <- $0D: [Signpost](./Signpost) | [Object List](./Editing-Objects#object-pointers) | $12: [SYZ Light](./SYZ-Light) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_000" src="https://github.com/user-attachments/assets/e7dbc4df-f6a8-44c4-a2d2-472c6899757d" />

The Bridge is an object in Sonic the Hedgehog, appearing in Green Hill Zone. It is used to connect two masses of terrain, allowing Sonic to walk across. When Sonic walks across, the bridge dips down slightly. It always has two Scenery objects on either side of it, and is usually placed above areas where Chopper Badniks appear.

# Code
**File:** _[_incObj/11 Bridge.asm](../blob/S1F-StockDriver/_incObj/11%20Bridge.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The object has been reworked to utilize sub-sprites for the logs.</li>
</ul>
</details>

# Subtypes
The length of the bridge is determined by the object's subtype.

# Solidity
* **Type:** Top-Solid
* **Width:** Varies by bridge length (to-be-documented)
* **Height:** Initial height is 8 (half of the bridge height)
    * Sonic's y-position is then snapped to the position of the log, based on the subsprite positioning set by **Bri_Bend**.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | BendPixels | CurrentLog | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ChildObj1 | ChildObj1 | ChildObj2 | ChildObj2 |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBridge_StartY` | 2 | starting Y-axis position |
| `$32` | `obBridge_BendPixels` | 1 | number of pixels a log has been depressed |
| `$33` | `obBridge_CurrentLog` | 1 | log Sonic is currently standing on (left to right, starts at 0) |
| `$3C` | `obBridge_ChildObj1` | 2 | address of the first child object with log subsprites |
| `$3E` | `obBridge_ChildObj2` | 2 | address of the second child object with log subsprites |

## Subsprite group

The parent object stores an address for up to two separate object with this OST layout. This table shows the eight available subsprite entries; the object chooses how many it uses.

|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | MainFrame | ChildCount | MainHeight | MainWidth | Sub2X | Sub2X | Sub2Y | Sub2Y | Sub3X | Sub3X | Sub3Y | Sub3Y |
| **2x** | Sub4X | Sub4X | Sub4Y | Sub4Y | Sub5X | Sub5X | Sub5Y | Sub5Y | Sub6X | Sub6X | Sub6Y | Sub6Y | Sub7X | Sub7X | Sub7Y | Sub7Y |
| **3x** | Sub8X | Sub8X | Sub8Y | Sub8Y | Sub9X | Sub9X | Sub9Y | Sub9Y | Sub2Frame | Sub3Frame | Sub4Frame | Sub5Frame | Sub6Frame | Sub7Frame | Sub8Frame | Sub9Frame |

The bridge can allocate two such groups, addressed by `ChildObj1` and `ChildObj2`.