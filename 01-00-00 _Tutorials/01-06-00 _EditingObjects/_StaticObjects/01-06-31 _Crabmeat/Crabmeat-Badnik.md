| <- $1E: [Ball Hog Badnik](./Ball-Hog-Badnik) | [Object List](./Editing-Objects#object-pointers) | $22: [Buzz Bomber Badnik](./Buzz-Bomber-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_014" src="https://github.com/user-attachments/assets/b85d89c1-c5e6-4cfd-93fc-72aa143f3fcf" />

The Crabmeat Badnik is an object in Sonic the Hedgehog, appearing in Green Hill and Spring Yard Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. The Crabmeat walks from side to side, stopping to fire twin projectiles from its claws. The projectiles, which are a subtype of the Crabmeat object itself, move upward in an arc, before falling down.

# Code
**File:** _[_incObj/1F Crabmeat.asm](../blob/S1F-StockDriver/_incObj/1F%20Crabmeat.asm)_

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
* **Height:** 16px
* **Width:** 16px
* **Collision Type:** Enemy  
Collision with this object's hitbox will destroy the object if Sonic is rolling, and will hurt Sonic otherwise.  


# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | Angle | ShieldProp | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | Mode | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obCrab_WaitTime` | 2 | time until crabmeat fires |
| `$32` | `obCrab_Mode` | 1 | current action - 0/1 = not firing; 2/3 = firing |