| <- $64: [Bubbler](./Bubbler) | [Object List](./Editing-Objects#object-pointers) | $66: [SBZ Rotating Junction](./SBZ-Rotating-Junction) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="65_Waterfall" src="https://github.com/user-attachments/assets/507858a8-6cfc-4f37-8954-6492c756ccbd" />

The Waterfall is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It's theoretically able to appear in Scrap Brain Zone Act 3, though it doesn't. It is purely a visual object, having no manner of interaction with Sonic whatsoever. Unlike the [Scenery object](./Scenery), this object moves, as it stays just above the water's surface.

# Code
**File:** _[_incObj/65 Waterfalls.asm](../blob/S1F-StockDriver/_incObj/65%20Waterfalls.asm)_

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
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |