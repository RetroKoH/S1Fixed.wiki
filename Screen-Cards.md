| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Screen Card is an object in Sonic the Hedgehog, appearing at various points throughout the game. It takes one of three forms:
* **Title Card** _(Formerly Object $34)_: Appears at the start of every playable level in the game, displaying to the player which level they are about to begin.
* **Has Passed Card** _(Formerly Object $3A)_: Appears at the end of nearly every playable level in the game, except for Scrap Brain Zone Act 3, and Final Zone. It proclaims that Sonic has passed the act and tallies earned score bonuses before advancing the game to the next level.
* **Special Stage Results Card** _(Formerly Object $7E)_: Appears at the end of the Special Stage, displaying a message pertaining to the Special Stage or the Chaos Emeralds. It tallies earned score bonuses and displays earned Continues before advancing the game to the next level.

# Code
**File:** _[_incObj/-- Title Cards.asm](../blob/S1F-StockDriver/_incObj/--%20Title%20Cards.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>The three screen cards have been amalgamated into a single object.</li>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>This object's art loading has been greatly optimized, and uses less VRAM. (Credit: Kilo, TheBlad768, RetroKoH).</li>
</ul>
</details>

# Subtypes
This object has three subtypes:
* 00 - Title Card
* 01 - Has Passed Card
* 02 - Special Stage Results Card

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |