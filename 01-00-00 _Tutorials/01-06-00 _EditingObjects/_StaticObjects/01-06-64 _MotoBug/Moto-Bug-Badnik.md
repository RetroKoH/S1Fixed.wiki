| <- $3F: [Large Horizontal Door](./Large-Horizontal-Door) | [Object List](./Editing-Objects#object-pointers) | $41: [Springs](./Springs) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="40_MotoBug" src="https://github.com/user-attachments/assets/76d3a095-ce12-4f7d-af17-670f1af06752" />

The Moto Bug Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Moto Bug rolls along the ground at a brisk pace, clawing at the air as it patrols the area.

# Code
**File:** _[_incObj/40 Moto Bug.asm](../blob/S1F-StockDriver/_incObj/40%20Moto%20Bug.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | TurnTime | TurnTime | SmokeDelay | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obMoto_TurnTime` | 2 | time delay before changing direction |
| `$32` | `obMoto_SmokeDelay` | 1 | time delay between smoke puffs |