| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_001" src="https://github.com/user-attachments/assets/7169bd46-bae4-4d85-a0be-10d84ad1d356" />

The Drowning Countdown is an object in Sonic the Hedgehog, theoretically able to appear anywhere in the game where water is present, though only appearing in Labyrinth Zone, as well as Scrap Brain Zone Act 3. It appears to the player as air bubbles emanating from Sonic's mouth, and as countdown numbers when Sonic's air time is low.

# Code
**File:** _[_incObj/-- Drowning Countdown.asm](../blob/S1F-StockDriver/_incObj/--%20Drowning%20Countdown.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Uses Revision 01 wobble data.</li>
<li>Object no longer takes effect if Debug Mode is active, and air time is reset.</li>
<li><b>BUGFIX:</b> Slight adjustments made to drown handling to fix notable drowning bugs.</li>
<li><b>ELECTIVE MOD:</b> This object no longer takes effect if a Bubble Shield is active, and air time is reset.</li>
</ul>
</details>

# Subtypes
This object has a variety of subtypes, dictating whether this instance is a small bubble, medium-sized bubble, or drowning number. These will be documented in full detail later.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | RestartTime | RestartTime | ~ | ~ |
| **3x** | StartX | StartX | DisplayTime | BubbleType | ExtraBubbles | ~ | ExtraFlag | ExtraFlag | NumberTime | NumberTime | DelayTime | DelayTime | ~ | ~ | ~ | ~ |

# Sprite Data
* **Art Tiles:** [_artnem/LZ Bubbles & Countdown.nem_](../blob/S1F-StockDriver/artnem/LZ%20Bubbles%20%26%20Countdown.nem) (116 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/Bubbles.asm_](../blob/S1F-StockDriver/_maps/Bubbles.asm)
* **VRAM Location:**
  * _ArtTile_LZ_Bubbles_ ($304; Air Bubbles)
  * _ArtTile_LZ_Sonic_Drowning_ ($440; Drown Numbers)

# Later Game Equivalents
* _Obj0A_ - Sonic 2
* _Obj_AirCountdown_ - Sonic 3 & Knuckles