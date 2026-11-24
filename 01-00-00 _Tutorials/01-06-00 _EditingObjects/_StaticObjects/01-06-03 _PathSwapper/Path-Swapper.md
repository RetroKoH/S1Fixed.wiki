| [Object List](./Editing-Objects#object-pointers) | $04: [Auto Roll Tag](./Auto-Roll-Tag) -> |
| :---: | ---: |

The Path Swapper is an object in Sonic the Hedgehog, theoretically able to appear anywhere in the game where its necessary to change Sonic's collision path, though it only appears in Green Hill and Star Light Zones, positioned in and around the levels' loops. The functionality of this object is how Sonic is able to run through complex terrain, such as loop-de-loops.

This object was backported from Sonic 2, removing the need for the dedicated subroutine found in **Sonic_Loops**.

# Code
**File:** _[_incObj/03 Collision Switcher.asm](../blob/S1F-StockDriver/_incObj/03%20Collision%20Switcher.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Sonic 1 used a 256x256 chunk system that has been converted to 128x128.</li>
<li>This object replaces the original system, wherein loop handling was performed via a flag check. If Sonic ran through specific chunks, the chunk would swap with another, visually identical chunk, whose solidity would allow him to run through.</li>
</ul>
</details>

<details>
<summary><b>Changes from Sonic 2</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The object has been slightly rewritten to process more efficiently.</li>
</details>

# Subtypes
* Bits 0 and 1 dictate the size (in pixels) of the Path Swapper. Values 0-3 yield the sizes $20, $40, $80, and $100.
* Bit 2 determines Orientation. If clear, the Path Swapper is vertical. If set, it's horizontal.
* If bit 7 is set ($80+), then the Path Swapper only works if Sonic is grounded.

There are other factors to consider, that determine the path Sonic is set to depending on his direction of movement.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Radius | Radius | Flag | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obPSwap_Radius` | 2 | width/height of the tag |
| `$32` | `obPSwap_Flag` | 1 | flag utilized during handling |


# Sprite Data
* **Sprite Mappings:** [__maps/Collision Switcher.asm_](../blob/S1F-StockDriver/_maps/Collision%20Switcher.asm)
* **VRAM Location:** _ArtTile_Ring_ ($5F4)

# Later Game Equivalents
* _Obj03_ - Sonic 2
* _Obj_PathSwap_ - Sonic 3K