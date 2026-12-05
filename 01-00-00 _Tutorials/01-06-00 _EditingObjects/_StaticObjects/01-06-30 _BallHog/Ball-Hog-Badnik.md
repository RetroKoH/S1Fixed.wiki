| <- $1D: ["Magic Switch"](./Unused-Magic-Switch) | [Object List](./Editing-Objects#object-pointers) | $1F: [Crabmeat Badnik](./Crabmeat-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_012" src="https://github.com/user-attachments/assets/38e1f842-50f9-49f1-937a-856157c1d45e" />

The Ball Hog Badnik is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. The Ball Hog stays stationary, facing one direction, releasing a [cannonball](./Cannonball) at timed intervals.

# Code
**File:** _[_incObj/1E Ball Hog.asm](../blob/S1F-StockDriver/_incObj/1E%20Ball%20Hog.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The Ball Hog object now preemptively calculates Cannonball detonation upon init, instead of having every spawned Cannonball calculate said time.</li>
</ul>
</details>

# Subtypes
This object's subtype determines the delay time that gets applied to the Cannonballs that it spawns.

# Collision
* **Height:** 18px
* **Width:** 12px
* **Collision Type:** Enemy  
Collision with this object's hitbox will destroy the object if Sonic is rolling, and will hurt Sonic otherwise.  

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | TimeMaster | TimeMaster | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obHog_TimeMaster` | 2 | timer applied to the cannonball |