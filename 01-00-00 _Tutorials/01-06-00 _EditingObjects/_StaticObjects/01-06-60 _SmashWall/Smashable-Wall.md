| <- $3B: [Purple Rock](./Purple-Rock) | [Object List](./Editing-Objects#object-pointers) | $3D: [Vertical Door](./Vertical-Door) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="3C_SmashWall" src="https://github.com/user-attachments/assets/0726d42c-83f7-4a03-83cb-737630d79917" />

The Smashable Wall is an object in Sonic the Hedgehog, appearing in Green Hill and Star Light Zone. It normally serves as solid wall obstacle, but by rolling into it at high speed, Sonic can break it apart, clearing the way.

# Code
**File:** _[_incObj/3C Smashable Wall.asm](../blob/S1F-StockDriver/_incObj/3C%20Smashable%20Wall.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate the sprite frame, though these are only meant for the walls in Green Hill Zone.  

* **Subtypes 00 and 02** tell the wall to utilize the left or right side images, respectively.  
* **Subtype 01** tells the wall to use the center image, which blends into the rest of the wall. The subtype doesn't do anything else to change the object's appearance or functionality. The Smashable Walls in Star Light Zone only use this subtype.

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 32px
* **Height (walking):** 32px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |