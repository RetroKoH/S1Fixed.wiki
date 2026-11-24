| <- $36: [Spikes](./Spikes) | [Object List](./Editing-Objects#object-pointers) | $3C: [Smashable Wall](./Smashable-Wall) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="3B_PurpleRock" src="https://github.com/user-attachments/assets/f1fdb7a1-3829-44b5-8711-e7ae890ddba6" />

The Purple Rock is an object in Sonic the Hedgehog, appearing in Green Hill Zone. It serves no function outside of being a solid block. There are plans to backport features to S1Fixed that make subtypes of this rock pushable and/or breakable.

# Code
**File:** _[_incObj/3B Purple Rock.asm](../blob/S1F-StockDriver/_incObj/3B%20Purple%20Rock.asm)_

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
* **Height (walking):** 16px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |