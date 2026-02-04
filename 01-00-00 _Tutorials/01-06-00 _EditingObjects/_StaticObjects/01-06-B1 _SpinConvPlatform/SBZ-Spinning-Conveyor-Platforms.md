| <- $6E: [SBZ Electric Orb](./SBZ-Electric-Orb) | [Object List](./Editing-Objects#object-pointers) | $70: [SBZ Girder](./SBZ-Girder) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="6F_SpinConv" src="https://github.com/user-attachments/assets/86b3b3b6-0e04-4ef7-8e0e-5c7551c007f0" />

Spinning Conveyor Platforms are objects in Sonic the Hedgehog, appearing in Scrap Brain Zone Act 1. Their code shares many similarities to the Labyrinth Zone's [Conveyor Platforms](./LZ-Conveyor-Platforms).

# Code
**File:** _[_incObj/6F SBZ Spin Platform Conveyor.asm](../blob/S1F-StockDriver/_incObj/6F%20SBZ%20Spin%20Platform%20Conveyor.asm)_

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
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 7px
* **Height (walking):** 8px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |