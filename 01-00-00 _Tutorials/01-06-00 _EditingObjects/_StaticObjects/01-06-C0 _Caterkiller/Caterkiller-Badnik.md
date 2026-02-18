| <- $73: [SBZ Trapdoor](./SBZ-Trapdoor) | [Object List](./Editing-Objects#object-pointers) | $79: [Lamppost](./Lamppost) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="78_Caterkiller" src="https://github.com/user-attachments/assets/85fcc06c-f23c-4bd4-bca7-ede33c04e2a8" />

The Caterkiller Badnik is an object in Sonic the Hedgehog, appearing in Marble and Scrap Brain Zone. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Caterkiller consists of multiple moving parts, and can only be attacked at the head. If its body is attacked, the spikes will deal damage to Sonic, and it will break apart into pieces. It crawls along the ground, turning at ledges.

# Code
**File:** _[_incObj/78 Caterkiller.asm](../blob/S1F-StockDriver/_incObj/78%20Caterkiller.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li><b><a href="./Caterkiller-Collision-Fix">BUGFIX</a>:</b> Its hitbox collision has been fixed, allowing Sonic to roll into its head safely.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |