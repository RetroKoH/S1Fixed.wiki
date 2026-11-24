| <- $6B: [SBZ Stomper](./SBZ-Stomper) | [Object List](./Editing-Objects#object-pointers) | $6D: [SBZ Flamethrower](./SBZ-Flamethrower) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_003" src="https://github.com/user-attachments/assets/535b21cd-c20c-4036-aca0-8dc68c298209" />

The Vanishing Platform is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Acts 1 and 2. It starts out invisible, with no solidity. After a set period of time, it appears and becomes top-solid temporarily. After some time, it disappears again.

# Code
**File:** _[_incObj/6C SBZ Vanishing Platforms.asm](../blob/S1F-StockDriver/_incObj/6C%20SBZ%20Vanishing%20Platforms.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Optimal Animation loading (changed addressing mode).</li>
<li>Minor Optimization w/ Subtype handling <i>(Credit: TheBlad768)</i>.</li>
</ul>
</details>

# Subtypes
This object's subtype follows the following bit format: `%SSSSTTTT`.
* SSSS - synchronization value
* TTTT - time between vanishing/appearing (0 = approx 2 secs; 6 = approx 15 secs)

The only subtypes actually used in the game are $00, $40, $80, $C0, $C6, $D6, and $E6.

# Solidity
* **Type:** Top-Solid
* **Width:** 16px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | WaitMaster | WaitMaster | ~ | ~ | SyncDec | SyncDec | SyncBitMask | SyncBitMask | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obVanPtfm_WaitTime` | 2 | time until change |
| `$32` | `obVanPtfm_WaitMaster` | 2 | time between changes |
| `$36` | `obVanPtfm_SyncDec` | 2 | value to subtract from framecount for synchronising |
| `$38` | `obVanPtfm_SyncBitMask` | 2 | bitmask for synchronising |

# Sprite Data
* **Art Tiles:** [_artnem/SBZ Vanishing Block.nem_](../blob/S1F-StockDriver/artnem/SBZ%20Vanishing%20Block.nem) (28 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/SBZ Vanishing Platforms.asm_](../blob/S1F-StockDriver/_maps/SBZ%20Vanishing%20Platforms.asm)
* **VRAM Location:** _ArtTile_SBZ_Vanishing_Block_ ($356)
* **Animation Script:** [__anim/SBZ Vanishing Platforms.asm_](../blob/S1F-StockDriver/_anim/SBZ%20Vanishing%20Platforms.asm)

# Later Game Equivalents
* _ObjBE_ - Sonic 2 (Wing Fortress Zone)