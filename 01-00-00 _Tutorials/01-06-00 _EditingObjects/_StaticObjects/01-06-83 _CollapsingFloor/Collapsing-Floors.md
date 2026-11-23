| <- $52: [Moving Blocks](./Moving-Blocks) | [Object List](./Editing-Objects#object-pointers) | $55: [Basaran badnik](./Basaran-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="53_CollapseFloor" src="https://github.com/user-attachments/assets/394820ff-0bcd-4324-9afb-3074f3570166" />

Collapsing Floors are objects in Sonic the Hedgehog, appearing in Marble, Star Light, and Scrap Brain Zone.

# Code
**File:** _[_incObj/53 Collapsing Floors.asm](../blob/S1F-StockDriver/_incObj/53%20Collapsing%20Floors.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Solidity
* **Type:** Top-Solid
* **Width:** 32px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |