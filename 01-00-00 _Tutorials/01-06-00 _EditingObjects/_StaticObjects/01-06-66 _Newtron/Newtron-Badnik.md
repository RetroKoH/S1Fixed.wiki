| <- $41: [Springs](./Springs) | [Object List](./Editing-Objects#object-pointers) | $43: [Roller badnik](./Roller-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="42_Newtron" src="https://github.com/user-attachments/assets/223f8d02-6bbd-493b-905f-e1b2d60a864f" />

The Newtron Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Newtrons come in two colors, and their behavior depends on their color. Blue Newtrons will drop down to the floor and dash forward towards Sonic, while Green Newtrons will appear briefly, fire a single shot, then disappear. In a quirk (or bug?), the Green Newtrons never reappear after disappearing, whereas Blue Newtrons can reappear later if they haven't been destroyed.

# Code
**File:** _[_incObj/42 Newtron.asm](../blob/S1F-StockDriver/_incObj/42%20Newtron.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has two types: blue and green.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | 2ndRout | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | FireFlag | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$32` | `obNewt_FireFlag` | 1 | set to 1 after newtron fires a missile |