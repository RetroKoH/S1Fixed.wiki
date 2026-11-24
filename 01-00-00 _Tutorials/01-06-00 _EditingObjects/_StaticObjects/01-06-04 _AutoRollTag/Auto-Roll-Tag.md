| <- $03: [Path Swapper](./Path-Swapper) | [Object List](./Editing-Objects#object-pointers) | $0C: [LZ Breakable Pole](./LZ-Breakable-Pole) |
| :--- | :---: | ---: |

The Auto Roll Tag is an object in Sonic the Hedgehog, theoretically able to appear anywhere in the game where its necessary to force Sonic into a roll state, though it only appears in Green Hill Zone. The functionality of this object is what forces Sonic to roll through the S-shaped tunnels in Green Hill Zone.

This object was backported from Sonic 2, removing the need for the dedicated subroutine found in **Sonic_Loops**.

# Code
**File:** _[_incObj/04 Auto Roll Tag.asm](../blob/S1F-StockDriver/_incObj/04%20Auto%20Roll%20Tag.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>This object replaces the original system, wherein forced roll handling was performed via a dedicated subroutine. If Sonic ran through specific chunks, he would be forced into a roll state. This object, in conjunction with Object 03, completely eliminates any need for that subroutine.</li>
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
* Bits 0 and 1 dictate the size (in pixels) of the tag. Values 0-3 yield the sizes $20, $40, $80, and $100.
* Bit 2 determines Orientation. If clear, the tag is vertical. If set, it's horizontal.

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
| `$30` | `obARoll_Radius` | 2 | width/height of the tag |
| `$32` | `obARoll_Flag` | 1 | flag utilized during handling |

# Sprite Data
* **Sprite Mappings:** [__maps/Collision Switcher.asm_](../blob/S1F-StockDriver/_maps/Collision%20Switcher.asm)
* **VRAM Location:** _ArtTile_Ring_ ($5F4)

# Later Game Equivalents
* _Obj84_ - Sonic 2
* _Obj_AutoSpin_ - Sonic 3K