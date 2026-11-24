| <- $0C: [LZ Flapping Door](./LZ-Flapping-Door) | [Object List](./Editing-Objects#object-pointers) | $11: [GHZ Bridge](./GHZ-Bridge) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_000" src="https://github.com/user-attachments/assets/9ea67cc9-f5ab-4245-9784-a7e74a0f499e" />

The Signpost is an object in Sonic the Hedgehog, appearing at the end of every first and second Act, marking the end of the level. When first seen, it sports Dr. Eggman's ugly mug, but when Sonic passes it, it will spin for a few times before stopping at his face.

# Code
**File:** _[_incObj/0D Signpost.asm](../blob/S1F-StockDriver/_incObj/0D%20Signpost.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Delete-and-Display bug fixed.</li>
<li>Its art is dynamically loaded with DPLCs via <b>UltraDMAQueue</b>.</li>
<li>Optimized Title Card art loading.</li>
<li>Faster time/ring bonus calculations.</li>
<li><b>BUGFIX:</b> Giant Ring soft-lock fixed.</li>
<li><b>BUGFIX:</b> Speed Shoes are removed once signpost is triggered, preventing end-of-level music from being sped up.</li>
<li><b>ELECTIVE MOD:</b> Signpost now comes in one of 3 visual styles (Classic, CD, Hybrid).</li>
<li><b>ELECTIVE MOD:</b> The background music fades out after it finishes spinning.</li>
<li>E<b>ELECTIVE MOD:</b> It floats in the air when triggered.</li>
<li><b>ELECTIVE MOD:</b> Post-spin Control Lock is "fixed".</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY* | VelY* | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | 2ndRout | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | SpinTime | SpinTime | SparkleTime | SparkleTime | SparkleCount | ~ | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | PrevFrame |

**NOTES:**
* obVelY is only used if the Floating Signpost mod is active.

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSign_SpinTime` | 2 | time for signpost to spin |
| `$32` | `obSign_SparkleTime` | 2 | time between sparkles |
| `$34` | `obSign_SparkleCount` | 1 | counter to keep track of sparkles |
| `$36` | `obSign_StartY` | 2 | starting Y-axis position (For Floating Signpost mod) |
| `$3F` | `obSign_PrevFrame` | 1 | stored frame for DPLC handling |

# Sprite Data
* **Art:** [_artunc/Signpost.unc](../blob/S1F-StockDriver/artunc/Signpost.unc) (58 tiles; Uncompressed)
* **Sprite Mappings:** [__maps/Signpost.asm_](../blob/S1F-StockDriver/_maps/Signpost.asm)
* **DPLC Script:** [__maps/Signpost - DPLCs.asm_](../blob/S1F-StockDriver/_maps/Signpost%20-%20DPLCs.asm)
* **VRAM Location:** _ArtTile_Signpost_ ($680)
* **Animation Script:** [__anim/Signpost.asm_](../blob/S1F-StockDriver/_anim/Signpost.asm)  
**NOTE:** There are changes to sprite data if using alternate visual styles. They'll be noted later.

# Later Game Equivalents
* _Obj0D_ - Sonic 2
* _Obj_EndSign_ - Sonic 3 & Knuckles