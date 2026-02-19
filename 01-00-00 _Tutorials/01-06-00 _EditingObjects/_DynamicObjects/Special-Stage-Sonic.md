| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_003" src="https://github.com/user-attachments/assets/64bfc84b-8ea9-4815-bd3e-3b72e1213711" />

Special Stage Sonic is a playable object in Sonic the Hedgehog, appearing only in the Special Stage. Unlike the Sonic object seen in the normal stages, this version stays in ball form at all times. In this form, Sonic can be made to move side to side, and jump off of blocks/walls. Beyond that, his movement is dictated by the stage itself.

# Code
**File:** _[_incObj/-- Sonic in Special Stage.asm](../blob/S1F-StockDriver/_incObj/--%20Sonic%20in%20Special%20Stage.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li>Added variable jump height to Sonic's jumps, akin to standard Sonic's jumps.</li>
<li><b>BUGFIX:</b> Overflows can no longer occur when collecting rings/gaining lives.</li>
<li><b>ELECTIVE MOD:</b> Angle modification no longer applies to movement with Smooth Special Stage Rotation.</li>
<li><b>ELECTIVE MOD:</b> Left/Right input will turn the stage, instead of move Sonic, in Sonic 4 mode.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | ID | Render | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos | YPos | YPos |
| **1x** | VelX | VelX | VelY | VelY | ~ | ~ | Height | Width | Priority | Priority | Frame | AniFrame | Anim | PrevAnim | FrameTime | DelayTime |
| **2x** | Inertia | Inertia | Status | DispWid | Routine | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | SSItemID | ~ | SSItemAddr | SSItemAddr | SSItemAddr | SSItemAddr | UpDownTime | RTime | RestartTime | RestartTime | GhostStatus | ~ | ~ | ~ | ~ | ~ |

# Sprite Data
* **Art:** [_artunc/Sonic.unc](../blob/S1F-StockDriver/artunc/Sonic.unc) (2,156 tiles; Uncompressed)
* **Sprite Mappings:** [__maps/Sonic.asm_](../blob/S1F-StockDriver/_maps/Sonic.asm)
* **DPLC Script:** [__maps/Sonic - DPLCs.asm_](../blob/S1F-StockDriver/_maps/Sonic%20-%20DPLCs.asm)
* **VRAM Location:** _ArtTile_Sonic_ ($780)
* **Animation Script:** [__anim/Sonic.asm_](../blob/S1F-StockDriver/_anim/Sonic.asm)
**NOTE:** If users add new characters, this object should handle all cases, with different art, as opposed to new objects for each character.

# Later Game Equivalents
* _Obj_Sonic_RotatingSlotBonus_ - Sonic 3 & Knuckles (Slot Machine Bonus Stage)