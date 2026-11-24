| <- $5E: [SLZ Seesaw](./SLZ-Seesaw)  | [Object List](./Editing-Objects#object-pointers) | $60: [Orbinaut badnik](./Orbinaut-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5F_Bomb" src="https://github.com/user-attachments/assets/619dc65d-5699-4946-afb8-f5e3ad621e05" />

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
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ShieldProp | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | FuseTime | FuseTime | ~ | ~ | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obBomb_FuseTime` | 2 | time of fuse |
| `$34` | `obBomb_StartY` | 2 | original y-axis position |
| `$3E` | `obBomb_Parent` | 2 | address of parent object (unused?) |