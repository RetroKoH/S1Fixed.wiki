| <- $37: [Lost Rings](./Lost-Rings) | [Object List](./Editing-Objects#object-pointers) | $39: [GAME OVER](./GAME-OVER) -> |
| :--- | :---: | ---: |

The Shield object is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode **GM_Level**, along with Sonic. It is spawned when Sonic breaks open a [monitor](./Monitor) containing the shield [icon](./Monitor-Contents). The Shield makes use of dynamic art loading via UltraDMAQueue, to load Shield art without taking up too much memory in VRAM. This is particularly useful if you have the S3K Shields elective mod enabled. It should be noted that, with said mod, this object holds code for all included variations of the shield, along with their sub-objects:
* Blue Shield
* Insta-Shield
* Flame Shield
* Bubble Shield
* Lightning Shield
* Flame Shield Dissipation
* Lightning Shield Spark
* Lightning Shield Destroy (Causes the water flash)

# Code
**File:** _[_incObj/-- Shield.asm](../blob/S1F-StockDriver/_incObj/--%20Shield.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>Its art is dynamically loaded with DPLCs via <b>UltraDMAQueue</b>.</li>
<li><b>BUGFIX:</b> The object's sprites now appear correctly when Sonic is balancing.</li>
<li><b>BUGFIX:</b> The object's sprites now appear correctly when Sonic is moved by certain objects.</li>
<li><b>ELECTIVE MOD:</b> The object has added routines for the S3K Shields.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |