| <- $1F: [Crabmeat Badnik](./Crabmeat-Badnik) | [Object List](./Editing-Objects#object-pointers) | $26: [Monitor](./Monitor) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_016" src="https://github.com/user-attachments/assets/0d3863e7-8a19-483b-b0b4-9925db108a9e" />

The Buzz Bomber Badnik is an object in Sonic the Hedgehog, appearing in Green Hill, Marble, and Spring Yard Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. The Buzz Bomber flies in from offscreen, stopping to fire a single projectile from its stinger. It then flies off. Unlike the [Crabmeat Badnik](./Crabmeat-Badnik), this projectile is [its own object](./Buzz-Bomber-Missile), rather than a subtype of the Badnik that spawned it.

# Code
**File:** _[_incObj/22 Buzz Bomber.asm](../blob/S1F-StockDriver/_incObj/22%20Buzz%20Bomber.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li><b><a href="./Buzz-Bomber-Missile-Position-Fix">BUGFIX</a>:</b> The positioning of the spawned missile has been corrected.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
* **Height:** 12px
* **Width:** 24px
* **Collision Type:** Enemy  
Collision with this object's hitbox will destroy the object if Sonic is rolling, and will hurt Sonic otherwise.  


# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | Mode | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBuzz_WaitTime` | 1 | time delay for each action |
| `$31` | `obBuzz_Mode` | 1 | current action - 0 = flying; 1 = recently fired; 2 = near Sonic |