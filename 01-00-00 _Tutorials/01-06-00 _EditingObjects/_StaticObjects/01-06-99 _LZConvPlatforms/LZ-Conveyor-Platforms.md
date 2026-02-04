| <- $62: [LZ Gargoyle](./LZ-Gargoyle) | [Object List](./Editing-Objects#object-pointers) | $64: [Bubbler](./Bubbler) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="63_ConvPlatform" src="https://github.com/user-attachments/assets/eda3a745-8648-4c55-8253-2d57cbd6442f" />

Conveyor Platforms are objects in Sonic the Hedgehog, appearing in Labyrinth Zone. Their code shares many similarities to the Scrap Brain Zone's [Spinning Conveyor Platforms](./SBZ-Spinning-Conveyor-Platforms).

# Code
**File:** _[_incObj/63 LZ Conveyor.asm](../blob/S1F-StockDriver/_incObj/63%20LZ%20Conveyor.asm)_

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
* **Width:** 16px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |