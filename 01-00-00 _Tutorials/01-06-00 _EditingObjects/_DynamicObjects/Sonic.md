| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_004" src="https://github.com/user-attachments/assets/dfd7c70f-8a00-4736-9eda-2b905f326774" />

Sonic is a playable object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode _GM_Level_. Given that everything in a standard level operates around Sonic, much of the changes, fixes, and modifications are going to be centered around this object and its subroutines.

It is a dynamic object, loaded at the start of every standard level in **GM_Level**. In Sonic 1 and 2, as well as earlier iterations of S1Fixed, it had the object index $01.

# Code
**File:** _[_incObj/-- Sonic.asm](../blob/S1F-StockDriver/_incObj/--%20Sonic.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Removed from the Static Object Pointer List due to its dynamic nature.</li>
<li><b>BUGFIX:</b> The Sonic_Drowned routine was added for underwater handling fixes.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | ID | Render | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos | YPos | YPos |
| **1x** | VelX | VelX | VelY | VelY | ~ | ~ | Height | Width | Priority | Priority | Frame | AniFrame | Anim | PrevAnim | FrameTime | DelayTime |
| **2x** | Inertia | Inertia | Status | DispWid | Routine | ~ | Angle | ~ | WallJump* | WallJump* | AutoRollFlag+ | ~ | ~ | ~ | DblJumpFlag* | DblJumpProp* |
| **3x** | Invuln | Invinc | Shoes | ~ | ~ | CtrlLock** | FrontAngle | RearAngle | OnWheel | Status2nd* | RestartTimer | RestartTimer | Jumping | LRLock | PlatformAddr | PlatformAddr |
* (+) This is the default function of this RAM byte, but also serves as the SpinDashFlag, if the relevant elective mod is enabled.
* (*) These OST variables are only used if certain elective mods are active.
* (**) This OST variable was previously a global RAM variable.

# Sprite Data
* **Art:** [_artunc/Sonic.unc](../blob/S1F-StockDriver/artunc/Sonic.unc) (2,156 tiles; Uncompressed)
* **Sprite Mappings:** [__maps/Sonic.asm_](../blob/S1F-StockDriver/_maps/Sonic.asm)
* **DPLC Script:** [__maps/Sonic - DPLCs.asm_](../blob/S1F-StockDriver/_maps/Sonic%20-%20DPLCs.asm)
* **VRAM Location:** _ArtTile_Sonic_ ($780)
* **Animation Script:** [__anim/Sonic.asm_](../blob/S1F-StockDriver/_anim/Sonic.asm)

# Later Game Equivalents
## Sonic 2
* _Obj01_ - Sonic
* _Obj02_ - Tails
## Sonic 3 & Knuckles
* _Obj_Sonic_ - Sonic
* _Obj_Tails_ - Tails
* _Obj_Knuckles_ - Knuckles
* _Obj_Sonic2P_ - Sonic (or Knuckles) in Competition Mode
* _Obj_Tails2P_ - Tails in Competition Mode