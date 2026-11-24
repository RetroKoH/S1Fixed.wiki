| <- $6D: [SBZ Flamethrower](./SBZ-Flamethrower) | [Object List](./Editing-Objects#object-pointers) | $6F: [SBZ Spinning Conveyor Platforms](./SBZ-Spinning-Conveyor-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_001" src="https://github.com/user-attachments/assets/a67fc0a7-752e-406a-86d9-fe3e02b1e58f" />

The Electric Orb is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Acts 1 and 2. It starts out inactive, appearing only as an orb. After a set period of time, it emits sparks which can damage Sonic.

# Code
**File:** _[_incObj/6E Electrocuter.asm](../blob/S1F-StockDriver/_incObj/6E%20Electrocuter.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Subtype clamped to $00 - 0F.</li>
<li>Optimal Animation loading (changed addressing mode).</li>
<li>The object has been slightly rewritten to more efficiently handle animations and collision properties. <i>(Credit: Hivebrain)</i>.</li>
<li><b>ELECTIVE MOD:</b> Negated by the Lightning Shield if S3KShields are enabled.</li>
</ul>
</details>

# Subtypes
This object's subtype, capped at $F, determines the bitmask applied to the frame timer to determine when the object should emit sparks.  
The formula is `(subtype*16) - 1`.

The only subtypes actually used in the game are 02, 04, and 08, resulting in bitmasks of $1F, $3F, and $7F, respectively.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ShieldProp | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ZapRate | ZapRate | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$34` | `obElecOrb_ZapRate` | 2 | zap rate - applies bitmask to frame counter |

# Sprite Data
* **Art Tiles:** [_artnem/SBZ Electrocuter.nem_](../blob/S1F-StockDriver/artnem/SBZ%20Electrocuter.nem) (20 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/Electrocuter.asm_](../blob/S1F-StockDriver/_maps/Electrocuter.asm)
* **VRAM Location:** _ArtTile_SBZ_Electric_Orb_ ($3ED)
* **Animation Script:** [__anim/Electrocuter.asm_](../blob/S1F-StockDriver/_anim/Electrocuter.asm)

# Later Game Equivalents
* ???