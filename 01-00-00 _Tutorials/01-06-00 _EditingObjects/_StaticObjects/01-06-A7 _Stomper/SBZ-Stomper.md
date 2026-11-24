| <- $6A: [SBZ Buzzsaws](./SBZ-Buzzsaws) | [Object List](./Editing-Objects#object-pointers) | $6C: [SBZ Vanishing Platforms](./SBZ-Vanishing-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_005" src="https://github.com/user-attachments/assets/b3ef386c-28e6-45a2-8e20-f4abd76e8dd6" />

The Stomper is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone. It takes on one of two movement patterns. It either moves up and down swiftly, or it moves down swiftly before moving back up slowly.

The Sliding Metal Bar was part of this object in Sonic 1, and has been split off into its own object in S1Fixed.

# Code
**File:** _[_incObj/6B Stomper.asm](../blob/S1F-StockDriver/_incObj/6B%20SBZ%20Stomper.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The Sliding Metal Bar object that once shared the same object ID with the Stomper has been split off into its own object.</li>
</ul>
</details>

# Subtypes
...

# Solidity
* **Type:** Full
* **Width:** 39px
* **Height (jumping):** 32px
* **Height (walking):** 33px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | WaitTime | MoveFlag | DistMoved | DistMoved | DistToMove | DistToMove | Behavior | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obStomp_StartY` | 2 | starting Y-axis position |
| `$32` | `obStomp_WaitTime` | 1 | time until next action |
| `$33` | `obStomp_MoveFlag` | 1 | flag associated with movement |
| `$34` | `obStomp_DistMoved` | 2 | distance moved |
| `$36` | `obStomp_DistToMove` | 2 | distance to move |
| `$38` | `obStomp_Behavior` | 1 | notes fast or slow behavior |

# Sprite Data
* **Art Tiles:** [_artnem/SBZ Stomper.nem_](../blob/S1F-StockDriver/artnem/SBZ%20Stomper.nem) (40 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/SBZ Stomper.asm_](../blob/S1F-StockDriver/_maps/SBZ%20Stomper.asm)
* **VRAM Location:** _ArtTile_SBZ_Moving_Block_Short_ ($2C1)