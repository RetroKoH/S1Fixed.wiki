| <- $65: [LZ Waterfalls](./LZ-Waterfalls) | [Object List](./Editing-Objects#object-pointers) | $67: [SBZ Convex Wheel](./SBZ-Convex-Wheel) -> |
| :--- | :---: | ---: |

The Rotating Junction is an object in Sonic the Hedgehog, found in Scrap Brain Zone Act 1. This is a solid object that sucks Sonic in when its round slot approaches. It then spits Sonic out in one of two designated openings. The direction of the rotation can be reversed.

# Code
**File:** _[_incObj/66 Rotating Junction.asm](../blob/S1F-StockDriver/_incObj/66%20Rotating%20Junction.asm)_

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