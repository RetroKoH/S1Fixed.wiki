| <- $42: [Newtron badnik](./Newtron-Badnik) | [Object List](./Editing-Objects#object-pointers) | $44: [GHZ Edge Walls](./GHZ-Edge-Walls) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="43_Roller" src="https://github.com/user-attachments/assets/bdf51e39-7bb9-4782-b7fb-e764b0ddb3dd" />

The Roller Badnik is an object in Sonic the Hedgehog, appearing in Spring Yard Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Rollers ride in from behind to ambush Sonic, unrolling upon arrival. They stay uncurled briefly, before curling back up and rolling away. While in its ball form, Sonic cannot hurt it, so it must be attacked while uncurled.

# Code
**File:** _[_incObj/43 Roller.asm](../blob/S1F-StockDriver/_incObj/43%20Roller.asm)_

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
| **2x** | ColType | ~ | Status | DispWid | ~ | 2ndRout | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | OpenTime | OpenTime | Mode | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obRoller_OpenTime` | 2 | time roller stays open for |
| `$32` | `obRoller_Mode` | 1 | +1 = roller has jumped; +$80 = roller has stopped |