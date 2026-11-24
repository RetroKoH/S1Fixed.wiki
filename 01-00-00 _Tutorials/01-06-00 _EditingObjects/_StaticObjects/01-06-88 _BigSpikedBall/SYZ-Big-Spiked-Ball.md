| <- $57: [Spiked Ball and Chain](./Spiked-Ball-and-Chain) | [Object List](./Editing-Objects#object-pointers) | $59: [SLZ Elevator](./SLZ-Elevator) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="58_SpikeBall" src="https://github.com/user-attachments/assets/fe15dd17-2bdc-4229-a50d-d21b2a3957c4" />

The Big Spiked Ball is an object in Sonic the Hedgehog, found in Spring Yard Zone. Every iteration of this object moves in mid-air, but the subtype of the object dictates its manner of movement.

# Code
**File:** _[_incObj/58 Big Spiked Ball.asm](../blob/S1F-StockDriver/_incObj/58%20Big%20Spiked%20Ball.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate its movement.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | Angle | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | Angle | Angle | StartX | StartX | StartY | StartY | Radius | ~ | Speed | Speed |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$36` | `obBBall_Angle` | 2 | precise rotation angle |
| `$38` | `obBBall_StartX` | 2 | starting X-axis position |
| `$3A` | `obBBall_StartY` | 2 | starting Y-axis position |
| `$3C` | `obBBall_Radius` | 1 | radius of circular movement |
| `$3E` | `obBBall_Speed` | 2 | speed |