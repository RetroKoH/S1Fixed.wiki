| <- $5F: [Bomb badnik](./Bomb-Badnik) | [Object List](./Editing-Objects#object-pointers) | $61: [LZ Blocks](./LZ-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="60_Orbinaut" src="https://github.com/user-attachments/assets/60c300c1-eca1-461f-a025-e80f9e8248ff" />

The Orbinaut Badnik is an object in Sonic the Hedgehog, appearing in Labyrinth and Star Light Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Orbinauts come in two colors, and their behavior depends on their color. Blue and Red Orbinauts will throw their spikeballs at Sonic, while Green and Yellow Orbinauts keep its spikeballs close, in a defensive manner.

# Code
**File:** _[_incObj/60 Orbinaut.asm](../blob/S1F-StockDriver/_incObj/60%20Orbinaut.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | Angle | ~ | Subtype | ~ | OrbDist | ~ | ~ | ~ | OrbTimer | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | Direction | ObjCount | ChildObjs | ChildObjs | ChildObjs | ChildObjs | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2A` | `obOrb_OrbDist` | 1 | distance of child orbs |
| `$2E` | `obOrb_OrbTimer` | 1 | frame timer for child orbs |
| `$36` | `obOrb_Direction` | 1 | direction orbs rotate: 1 = clockwise; -1 = anticlockwise |
| `$37` | `obOrb_ObjCount` | 1 | number of child objects |
| `$38` | `obOrb_ChildObjs` | 4 | object RAM indices of child objects (4 bytes - 1 byte per ball) |
| `$3E` | `obOrb_Parent` | 2 | address of parent object |