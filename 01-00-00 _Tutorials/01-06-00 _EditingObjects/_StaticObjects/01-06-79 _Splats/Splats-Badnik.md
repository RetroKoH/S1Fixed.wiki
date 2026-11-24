| <- $4E: [MZ Wall of Lava](./MZ-Wall-of-Lava) | [Object List](./Editing-Objects#object-pointers) | $50: [Yadrin badnik](./Yadrin-badnik) -> |
| :--- | :---: | ---: |

The Splats Badnik is a restored beta object in Sonic the Hedgehog, appearing in Spring Yard Zone via Debug Mode. Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process. Splats hops forward on its pogo stick, damaging Sonic if he stays in its movement path. There are plans to implement multiple types based on both the prototype, and Sonic 1 (2013).

# Code
**File:** _[_incObj/4F Splats.asm](../blob/S1F-StockDriver/_incObj/4F%20Splats.asm)_

<details>
<summary><b>Changes from Sonic 1 Prototype</b></summary>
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
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |