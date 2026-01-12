| <- $6C: [SBZ Vanishing Platforms](./SBZ-Vanishing-Platforms) | [Object List](./Editing-Objects#object-pointers) | $6E: [SBZ Electric Orb](./SBZ-Electric-Orb) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_002" src="https://github.com/user-attachments/assets/97e5bf3b-8989-4fc6-b7d9-1b9af5558125" />

The Flamethrower is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone. It starts out inactive, appearing only as a pipe opening. After a set period of time, it spits out a pillar of flames. The hitbox activates once the flame pillar is fully erect.

This object has two aesthetic forms: broken pipe and valve. Flamethrowers facing up take the broken pipe appearance, while y-flipped flamethrowers facing down take the valve appearance.

# Code
**File:** _[_incObj/6D Flamethrower.asm](../blob/S1F-StockDriver/_incObj/6D%20Flamethrower.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Optimal Animation loading (changed addressing mode).</li>
<li>The object has been slightly rewritten to more efficiently handle animations and collision properties. <i>(Credit: Hivebrain)</i>.</li>
<li><b>BUGFIX:</b> Flamethrower now plays SFX the first time it emits fire after being spawned <i>(Credit: Hivebrain)</i>.</li>
<li><b>ELECTIVE MOD:</b> Negated by the Flame Shield if S3KShields are enabled.</li>
</ul>
</details>

# Subtypes
This object's subtype follows the following bit format: `%FFFFWWWW`.
* FFFF - time flame is on (*32 frames)
* WWWW - wait time between flames (*32 frames)

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | ID | Render | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos | YPos | YPos |
| **1x** | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | AniFrame | Anim | PrevAnim | FrameTime | DelayTime |
| **2x** | ColType | ~ | ~ | DispWid | Routine | ~ | ~ | obShieldProp | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | FlameTime | FlameTime | FlameOn | FlameOn | FlameOff | FlameOff | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

# Sprite Data
* **Art Tiles:** [_artnem/SBZ Flamethrower.nem_](../blob/S1F-StockDriver/artnem/SBZ%20Flamethrower.nem) (28 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/Flamethrower.asm_](../blob/S1F-StockDriver/_maps/Flamethrower.asm)
* **VRAM Location:** _ArtTile_SBZ_Flamethrower_ ($47E)
* **Animation Script:** [__anim/Flamethrower.asm_](../blob/S1F-StockDriver/_anim/Flamethrower.asm)

# Later Game Equivalents
* ???