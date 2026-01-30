| <- $3E: [Prison Capsule](./Prison-Capsule) | [Object List](./Editing-Objects#object-pointers) | $40: [Moto Bug Badnik](./Moto-Bug-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="3F_HorizDoor" src="https://github.com/user-attachments/assets/e1ab2098-d873-4ad9-a81e-f4bb52d32ed0" />

The Large Horizontal Door is an object in Sonic the Hedgehog, found in Labyrinth Zone, as well as Scrap Brain Zone Act 3. This object was once a part of the overly complex amalgamation that was the Floating Blocks object: Object 56.

# Code
**File:** _[_incObj/3F LZ Large Horizontal Door.asm](../blob/S1F-StockDriver/_incObj/3F%20LZ%20Large%20Horizontal%20Door.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate which switch opens the door.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |