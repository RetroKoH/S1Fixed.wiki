| <- $71: [Invisible Solid Barrier](./Invisible-Solid-Barrier) | [Object List](./Editing-Objects#object-pointers) | $73: [SBZ Trapdoor](./SBZ-Trapdoor) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="72_Teleporter" src="https://github.com/user-attachments/assets/c24bff08-6112-4f53-bae7-e5cafaf17f0e" />

The Telwporter is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Act 2. The teleporter cabinet is part of the foreground terrain, while the actual object that handles moving Sonic along the path is invisible.

# Code
**File:** _[_incObj/72 Teleporter.asm](../blob/S1F-StockDriver/_incObj/72%20Teleporter.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |