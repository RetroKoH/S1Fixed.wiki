| <- $2B: [Jaws Badnik](./Jaws-Badnik) | [Object List](./Editing-Objects#object-pointers) | $2E: [MZ Sinking Grassy Platform](./MZ-Sinking-Grassy-Platform) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2C_Burrobot" src="https://github.com/user-attachments/assets/9d718e23-68d1-4923-a3f5-c003964d4e0a" />

The Burrobot Badnik is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. as well as Scrap Brain Zone Act 3. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Burrobot hides within the ground, its drill nose barely visible as it lies in wait. When Sonic approaches, it pops up into the air to attack. It then moves along the ground, sometimes hopping into the air.

# Code
**File:** _[_incObj/2D Burrobot.asm](../blob/S1F-StockDriver/_incObj/2D%20Burrobot.asm)_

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
* **Height:** 18px
* **Width:** 12px
* **Collision Type:** Enemy  
Collision with this object's hitbox will destroy the object if Sonic is rolling, and will hurt Sonic otherwise.  

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | TurnTime | TurnTime | FloorDetect | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBurro_TurnTime` | 2 | time between direction changes |
| `$32` | `obBurro_FloorDetect` | 1 | flag set every other frame to detect edge of floor |