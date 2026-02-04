| <- $58: [SYZ Big Spiked Ball](./SYZ-Big-Spiked-Ball) | [Object List](./Editing-Objects#object-pointers) | $5A: [SLZ Circular Platforms](./SLZ-Circular-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="59_Elevator" src="https://github.com/user-attachments/assets/de3498e4-229a-4396-97c9-f6d83bb2a9ff" />

The Elevator is an object in Sonic the Hedgehog, found in Star Light Zone. Most elevators move Sonic up or down when stood upon, while one variation that goes unused can move Sonic diagonally. Act 3 has a subtype that spawns elevators at timed intervals.

# Code
**File:** _[_incObj/59 SLZ Elevators.asm](../blob/S1F-StockDriver/_incObj/59%20SLZ%20Elevators.asm)_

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
* **Width:** 40px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |