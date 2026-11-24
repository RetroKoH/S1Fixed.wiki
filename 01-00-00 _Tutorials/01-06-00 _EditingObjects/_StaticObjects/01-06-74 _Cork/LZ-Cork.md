| <- $49: [Waterfall Sound](./Waterfall-Sound) | [Object List](./Editing-Objects#object-pointers) | $4B: [Giant Ring](./Giant-Ring) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="4A_Cork" src="https://github.com/user-attachments/assets/799bfe9c-70bb-45b3-95d1-23e3dbe86074" />

The Cork is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It can also be placed in Scrap Brain Zone Act 3 via Debug Mode, though the object isn't found here in the final game. It's a solid block that, when underwater, floats to the water's surface. It is usually meant as a means of vertical transportation, though it can pose as a crushing hazard in specific instances.

This object was once a subtype of Object 56.

# Code
**File:** _[_incObj/4A LZ Cork.asm](../blob/S1F-StockDriver/_incObj/4A%20LZ%20Cork.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |