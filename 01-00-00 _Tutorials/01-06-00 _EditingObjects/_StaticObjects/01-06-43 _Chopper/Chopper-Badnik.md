| <- $2A: [SBZ Small Door](./SBZ-Small-Door) | [Object List](./Editing-Objects#object-pointers) | $2C: [Jaws Badnik](./Jaws-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2B_Chopper" src="https://github.com/user-attachments/assets/7e35ea31-9015-49fe-8b08-4de308baed44" />

The Chopper Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. The Chopper appears from underneath [bridges](./GHZ-Bridge), leaping up and gnashing at the air, before falling back down below. An elective mod will be added for more refined jumping, and a mod variable will be added to easily change jump speed.

# Code
**File:** _[_incObj/2B Chopper.asm](../blob/S1F-StockDriver/_incObj/2B%20Chopper.asm)_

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
* **Width:** 12px
* **Collision Type:** Enemy  
Collision with this object's hitbox will destroy the object if Sonic is rolling, and will hurt Sonic otherwise.  


# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | FrameTime |
| **2x** | ColType | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obChop_StartY` | 2 | starting Y-axis position |