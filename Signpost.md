| <- $0C: [LZ Flapping Door](./LZ-Flapping-Door) | [Object List](./Editing-Objects#object-pointers) | $0E: [Title Screen Sonic](./Title-Screen-Sonic) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_000" src="https://github.com/user-attachments/assets/9ea67cc9-f5ab-4245-9784-a7e74a0f499e" />

The Signpost is an object in Sonic the Hedgehog, appearing at the end of every first and second Act, marking the end of the level. When first seen, it sports Dr. Eggman's ugly mug, but when Sonic passes it, it will spin for a few times before stopping at his face.

# Subtypes
This object has no subtypes.

# Object Status Table (Incomplete)
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | ID | Render | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos | YPos | YPos |
| **1x** | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | AniFrame | Anim | PrevAnim | FrameTime | DelayTime |
| **2x** | ~ | ~ | ~ | DispWid | Routine | 2ndRout | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | SpinTime | SpinTime | SparkleTime | SparkleTime | SparkleCount | ~ | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | PrevFrame |

# Code File
_[_incObj/0D Signpost.asm](../blob/S1F-StockDriver/_incObj/0D%20Signpost.asm)_

# Changes from Sonic 1
* Word-length obPriority pointer due to the new Priority Manager.
* Word-Length obRespawnAddr added due to the S3K Object Manager.
* Delete-and-Display bug fixed.
* Its art is loaded dynamically via the UltraDMAQueue.
* Optimized Title Card art loading.
* Faster time/ring bonus calculations.
* BUGFIX: Giant Ring soft-lock fixed.
* BUGFIX: Speed Shoes are removed once signpost is triggered, preventing end-of-level music from being sped up.
* ELECTIVE MOD: Signpost now comes in one of 3 visual styles (Classic, CD, Hybrid).
* ELECTIVE MOD: The background music fades out after it finishes spinning.
* ELECTIVE MOD: It floats in the air when triggered.
* ELECTIVE MOD: Post-spin Control Lock is "fixed".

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