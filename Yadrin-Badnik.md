| <- $4F: [Splats Badnik](./Splats-Badnik) | [Object List](./Editing-Objects#object-pointers) | $51: [Smashable Green Block](./Smashable-Green-Block) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="50_Yadrin" src="https://github.com/user-attachments/assets/590b77d4-4e68-447f-870f-fe648339166a" />

The Yadrin Badnik is an object in Sonic the Hedgehog, appearing in Spring Yard Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Yadrin behaves similarly to the [Moto Bug](./Moto-Bug-Badnik), patrolling the area, and turning when it reaches a ledge. Unlike the Moto Bug, it has harmful spikes on its back, so Sonic should roll into it to defeat it.

# Code
**File:** _[_incObj/50 Yadrin.asm](https://github.com/RetroKoH/S1Fixed/blob/S1F-StockDriver/_incObj/50%20Yadrin.asm)_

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
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obYadrin_WaitTime` | 2 | time to wait before changing direction |