| <- $51: [Smashable Green Block](./Smashable-Green-Block) | [Object List](./Editing-Objects#object-pointers) | $53: [Collapsing Floors](./Collapsing-Floors) -> |
| :--- | :---: | ---: |

Moving Blocks are objects in Sonic the Hedgehog, appearing in Marble, Labyrinth, and Scrap Brain Zone.

# Code
**File:** _[_incObj/52 Moving Blocks.asm](../blob/S1F-StockDriver/_incObj/52%20Moving%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1 Prototype</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate its behavior.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |