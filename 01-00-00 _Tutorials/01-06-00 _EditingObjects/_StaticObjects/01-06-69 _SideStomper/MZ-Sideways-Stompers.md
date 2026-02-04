| <- $44: [GHZ Edge Walls](./GHZ-Edge-Walls) | [Object List](./Editing-Objects#object-pointers) | $46: [MZ Bricks](./MZ-Bricks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="45_SideStomp" src="https://github.com/user-attachments/assets/f0dc88e2-bc5b-451e-9b72-34958da92805" />

The Sideways Stomper is a leftover beta object in Sonic the Hedgehog, appearing in Marble Zone, but only in Debug Mode. It is similar to the chained stomper, only it moves horizontally instead of vertically.

# Code
**File:** _[_incObj/45 Sideways Stomper.asm](../blob/S1F-StockDriver/_incObj/45%20Sideways%20Stomper.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The object has been fixed to display properly <i>(Credit: Clownacy)</i></li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its length.

# Solidity
* **Type:** Full
* **Width:** 23px
* **Height (jumping):** 32px
* **Height (walking):** 32px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |