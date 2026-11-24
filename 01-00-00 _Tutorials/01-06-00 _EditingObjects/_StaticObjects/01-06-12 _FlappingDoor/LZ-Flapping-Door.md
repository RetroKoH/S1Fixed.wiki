| <- $0B: [LZ Breakable Pole](./LZ-Breakable-Pole) | [Object List](./Editing-Objects#object-pointers) | $0D: [Signpost](./Signpost) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_000" src="https://github.com/user-attachments/assets/6d568aa7-100c-43a8-9f96-e4b35ff61e8e" />

The Flapping Door is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It appears just before water tunnels, opening and closing at timed intervals. When closed, the water tunnel is disabled. When it opens, the tunnel is enabled, resulting in Sonic being dragged into the tunnel if he is within range. The object is solid, and can be pushed, as well as stood upon (though the latter is not possible in normal gameplay).

# Code
**File:** _[_incObj/0C Flapping Door.asm](../blob/S1F-StockDriver/_incObj/0C%20Flapping%20Door.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Faster timer calculation during object initialization.</li>
<li>Optimal Animation loading (changed addressing mode).</li>
<li>The object has been completely reworked so that it is solid on both sides, and works correctly if mirrored horizontally. The animation script was also altered slightly as a part of this rework. (Credit: Hivebrain).</li>
</ul>
</details>

# Subtypes
This object's subtype dictates how long it waits before opening/closing.  

The formula is `subtype*60`.

# Solidity
* **Type:** Full
* **Width:** 19px
* **Height (jumping):** 32px
* **Height (walking):** 33px

**Note:** This object is only solid when closed. It loses all solidity when opened.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Wait | Wait | Time | Time | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obFlap_Wait` | 2 | time until change |
| `$32` | `obFlap_Time` | 2 | time between opening/closing |

# Sprite Data
* **Art Tiles:** [_artnem/LZ Breakable Pole.nem_](../blob/S1F-StockDriver/artnem/LZ%20Flapping%20Door.nem) (32 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/Flapping Door.asm_](../blob/S1F-StockDriver/_maps/Flapping%20Door.asm)
* **VRAM Location:** _ArtTile_LZ_Pole_ ($445)
* **Animation Script:** [__anim/Flapping Door.asm_](../blob/S1F-StockDriver/_anim/Flapping%20Door.asm)

# Later Game Equivalents
* ???