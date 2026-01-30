| <- $15: [Swinging Platforms](./Swinging-Platforms) | [Object List](./Editing-Objects#object-pointers) | $17: [Spiked Log Helix](./Spiked-Log-Helix) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_005" src="https://github.com/user-attachments/assets/c446900d-8c9c-42b9-8b37-eb6c4ec8e302" />

The Harpoon is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It pops in and out from its base, and is harmful to the touch. It's quite similar to spikes, but unlike spikes, it has no solidity.

# Code
**File:** _[_incObj/16 Harpoon.asm](../blob/S1F-StockDriver/_incObj/16%20Harpoon.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object has seen rewrites that both optimize the object and give it added functionality.</li>
</ul>
</details>

# Subtypes
This object has subtypes that determine its behavior.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |