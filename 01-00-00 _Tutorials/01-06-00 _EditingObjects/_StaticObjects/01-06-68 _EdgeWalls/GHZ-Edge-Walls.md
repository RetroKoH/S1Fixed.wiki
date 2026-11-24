| <- $43: [Roller badnik](./Roller-Badnik) | [Object List](./Editing-Objects#object-pointers) | $45: [MZ Sideways Stompers](./MZ-Sideways-Stompers) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="44_EdgeWalls" src="https://github.com/user-attachments/assets/e97d5530-b706-4113-aa12-0b4c85236e84" />

The Edge Wall is an object in Sonic the Hedgehog, appearing in Green Hill Zone. It serves no function outside of being a solid wall. Unlike some solids, this one is only solid on its sides, not the top or bottom. This means that if you place one via Debug Mode, you can't stand on it, or be crushed by it.

# Code
**File:** _[_incObj/44 GHZ Edge Walls.asm](../blob/S1F-StockDriver/_incObj/44%20GHZ%20Edge%20Walls.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its appearance and solidity.

# Solidity
* **Type:** Sides (**Edge_SolidWall**)
* **Width:** 19px
* **Height:** 40px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |