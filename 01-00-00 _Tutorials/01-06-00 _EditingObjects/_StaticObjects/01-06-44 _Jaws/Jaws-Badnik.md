| <- $2B: [Chopper Badnik](./Chopper-Badnik) | [Object List](./Editing-Objects#object-pointers) | $2D: [Burrobot Badnik](./Burrobot-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2C_Jaws" src="https://github.com/user-attachments/assets/226fee50-d1d3-4eeb-855d-6672162d7191" />

The Jaws Badnik is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. as well as Scrap Brain Zone Act 3. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Jaws is fairly basic, simply swimming back and forth slowly in the water.

# Code
**File:** _[_incObj/2C Jaws.asm](../blob/S1F-StockDriver/_incObj/2C%20Jaws.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
* **Height:** 12px
* **Width:** 16px
* **Collision Type:** Enemy  
Collision with this object's hitbox will destroy the object if Sonic is rolling, and will hurt Sonic otherwise.  

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | TurnTime | TurnTime | TimeDelay | TimeDelay | BubbleTime* | BubbleTime* | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obJaws_TurnTime` | 2 | time until jaws turns |
| `$32` | `obJaws_TimeDelay` | 2 | time between turns, copied to ost_jaws_turn_time every turn |
| `$34` | `obJaws_BubbleTime` | 2 | time to wait before producing a bubble (Mod-exclusive) |