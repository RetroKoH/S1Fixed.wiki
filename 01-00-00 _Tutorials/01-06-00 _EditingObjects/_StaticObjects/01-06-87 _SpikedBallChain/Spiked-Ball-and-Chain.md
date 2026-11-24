| <- $56: [SYZ Floating Blocks](./SYZ-Floating-Blocks) | [Object List](./Editing-Objects#object-pointers) | $58: [SYZ Big Spiked Ball](./SYZ-Big-Spiked-Ball) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="57_SpikeChain" src="https://github.com/user-attachments/assets/75124365-5a60-4e8d-9d85-f9cab07e42c6" />

The Spiked Ball Chain is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It is a chain with a large spikeball at the end that swings around in a circular motion, hurting Sonic if he comes in contact with it. The chain itself is not harmful.

Object 4D was once a subtype of this object, and they still share the same circular movement code.

# Code
**File:** _[_incObj/57 LZ Chained Spikeball.asm](../blob/S1F-StockDriver/_incObj/57%20LZ%20Chained%20Spikeball.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its length.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | Angle | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Chain | Chain | ~ | ~ | ~ | ~ | Angle | Angle | CenterX | CenterX | CenterY | CenterY | ~ | ~ | Speed | Speed |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSBall_Chain` | 2 | object RAM address of the chain |
| `$36` | `obSBall_Angle` | 2 | precise rotation angle |
| `$38` | `obSBall_CenterX` | 2 | center X-axis position |
| `$3A` | `obSBall_CenterY` | 2 | center Y-axis position |
| `$3E` | `obSBall_Speed` | 2 | rate of spin |

## Subsprite group

The parent object stores an address for a separate object with this layout. This table shows the eight available subsprite entries; the object chooses how many it uses.

|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | MainFrame | ChildCount | MainHeight | MainWidth | Sub2X | Sub2X | Sub2Y | Sub2Y | Sub3X | Sub3X | Sub3Y | Sub3Y |
| **2x** | Sub4X | Sub4X | Sub4Y | Sub4Y | Sub5X | Sub5X | Sub5Y | Sub5Y | Sub6X | Sub6X | Sub6Y | Sub6Y | Sub7X | Sub7X | Sub7Y | Sub7Y |
| **3x** | Sub8X | Sub8X | Sub8Y | Sub8Y | Sub9X | Sub9X | Sub9Y | Sub9Y | Sub2Frame | Sub3Frame | Sub4Frame | Sub5Frame | Sub6Frame | Sub7Frame | Sub8Frame | Sub9Frame |