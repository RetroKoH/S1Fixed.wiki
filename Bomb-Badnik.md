| <- $5E: [SLZ Seesaw](./SLZ-Seesaw)  | [Object List](./Editing-Objects#object-pointers) | $60: [Orbinaut badnik](./Orbinaut-Badnik) -> |
| :--- | :---: | ---: |

The Bomb Badnik is an object in Sonic the Hedgehog, appearing in Star Light Zone, as well as the first two acts of Scrap Brain Zone. Unlike all other badniks in the game, it cannot be defeated by jumping or rolling into it in any manner. Instead, it must be avoided. When it detects Sonic, it stops moving and lights its fuse. Once it detonates, it creates a [large explosion](./Boss-Explosion), launching shrapnel all around itself. It doesn't award any points, generate a [points graphic](./Points), or spawn an [animal](./Animals).

# Code
**File:** _[_incObj/5F Bomb Enemy.asm](../blob/S1F-StockDriver/_incObj/5F%20Bomb%20Enemy.asm)_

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