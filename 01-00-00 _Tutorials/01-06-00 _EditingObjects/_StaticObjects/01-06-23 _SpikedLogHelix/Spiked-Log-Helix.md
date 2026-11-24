| <- $16: [LZ Harpoon](./LZ-Harpoon) | [Object List](./Editing-Objects#object-pointers) | $18: [Platforms](./Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_006" src="https://github.com/user-attachments/assets/b3cc878e-83fe-4784-bab1-7620b8a70558" />

The Spiked Log Helix is an object in Sonic the Hedgehog, appearing in Green Hill Zone Act 3. It consists of a series of tiny spikes that rotate in a cylindrical formation around a log. When a spike is pointed straight upward, it can hurt Sonic.

# Code
**File:** _[_incObj/17 Spiked Pole Helix.asm](../blob/S1F-StockDriver/_incObj/17%20Spiked%20Pole%20Helix.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object now uses sub-sprites for the spinning spikes.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | OffsetX | OffsetX | StartX | StartX | Frame | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ChildObj | ChildObj |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obHel_OffsetX` | 2 | x-offset amount to ensure proper rendering |
| `$32` | `obHel_StartX` | 2 | starting X-axis offset position (obX+OffsetX) |
| `$34` | `obHel_Frame` | 1 | animation frame; synced to v_ani0_frame |
| `$3E` | `obHel_ChildObj` | 2 | pointer to the helix subsprite object |

## Subsprite group

The parent object stores an address for a separate object with this layout. This table shows the eight available subsprite entries; the object chooses how many it uses.

|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | MainFrame | ChildCount | MainHeight | MainWidth | Sub2X | Sub2X | Sub2Y | Sub2Y | Sub3X | Sub3X | Sub3Y | Sub3Y |
| **2x** | Sub4X | Sub4X | Sub4Y | Sub4Y | Sub5X | Sub5X | Sub5Y | Sub5Y | Sub6X | Sub6X | Sub6Y | Sub6Y | Sub7X | Sub7X | Sub7Y | Sub7Y |
| **3x** | Sub8X | Sub8X | Sub8Y | Sub8Y | Sub9X | Sub9X | Sub9Y | Sub9Y | Sub2Frame | Sub3Frame | Sub4Frame | Sub5Frame | Sub6Frame | Sub7Frame | Sub8Frame | Sub9Frame |