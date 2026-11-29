| <- $4C: [MZ Lavafall/Geyser Spawner](./MZ-Lava-Spawner) | [Object List](./Editing-Objects#object-pointers) | $4E: [MZ Wall of Lava](./MZ-Wall-of-Lava) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="4D_Spikebar" src="https://github.com/user-attachments/assets/ce6668f0-80e8-4eac-b83c-93c73d61e216" />

The Spikebar is an object in Sonic the Hedgehog, appearing in Spring Yard Zone. It is a chain of tiny spikeballs that swings around in a circular motion, hurting Sonic if he comes in contact with them.

This object was once a subtype of Object 57, and they still share the same circular movement code.

# Code
**File:** _[_incObj/4D SYZ Spikeballs.asm](../blob/S1F-StockDriver/_incObj/4D%20SYZ%20Spikeballs.asm)_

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
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | Angle | ~ | Subtype | ~ | ~ | ~ | ObjCount | ChildObjs | ChildObjs | ChildObjs |
| **3x** | ChildObjs | ChildObjs | ChildObjs | ChildObjs | ChildObjs | ~ | BarAngle | BarAngle | CenterX | CenterX | CenterY | CenterY | Radius | ~ | Speed | Speed |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2C` | `obSBar_ObjCount` | 1 | number of child objects |
| `$2D` | `obSBar_ChildObjs` | 8 | object RAM indices of child objects and parent |
| `$36` | `obSBar_Angle` | 2 | precise rotation angle |
| `$38` | `obSBar_CenterX` | 2 | center X-axis position |
| `$3A` | `obSBar_CenterY` | 2 | center Y-axis position |
| `$3C` | `obSBar_Radius` | 1 | radius |
| `$3E` | `obSBar_Speed` | 2 | rate of spin |