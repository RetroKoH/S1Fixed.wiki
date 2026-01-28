| <- $66: [SBZ Rotating Junction](./SBZ-Rotating-Junction) | [Object List](./Editing-Objects#object-pointers) | $68: [SBZ Conveyor Belt](./SBZ-Conveyor-Belt) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="67_ConvexWheel" src="https://github.com/user-attachments/assets/8748a775-e35b-4855-b1ff-12d6f92f2014" />

The Convex Wheel is an object in Sonic the Hedgehog, found in Scrap Brain Zone Act 2. The actual wheel is part of the level's foreground terrain. This object forces Sonic to stay attached to the terrain at all angles as he runs.

# Code
**File:** _[_incObj/67 Running Disc.asm](../blob/S1F-StockDriver/_incObj/67%20Running%20Disc.asm)_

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
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |