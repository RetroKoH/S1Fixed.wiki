| <- $82: [SBZ2 Eggman](./SBZ2-Eggman) | [Object List](./Editing-Objects#object-pointers) | $84: [Final Boss Cylinders](./Final-Boss-Cylinders) -> |
| :--- | :---: | ---: |

Eggman's Crumbling Floor is an object in Sonic the Hedgehog, appearing in the post-level cutscene in Scrap Brain Zone Act 2. It's lined up in multiple pieces just before a light barrier which prevents Sonic from moving forward. From behind this barrier, [Dr. Eggman](./SBZ2-Eggman) hits a switch which triggers the floor to fall apart beneath Sonic, sending him to Scrap Brain Zone Act 3.

# Code
**File:** _[_incObj/-- Shield.asm](../blob/S1F-StockDriver/_incObj/--%20Shield.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
</ul>
</details>

# Subtypes
This object has no subtypes, but obSubtype (along with the following OST byte) are used as a flag for triggering the floor to crumble (S1Fixed will change this to use scrap RAM). The ASCII value "GO" triggers the floor to crumble.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |