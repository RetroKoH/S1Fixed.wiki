| <- $68: [SBZ Conveyor Belt](./SBZ-Conveyor-Belt) | [Object List](./Editing-Objects#object-pointers) | $6A: [SBZ Buzzsaws](./SBZ-Buzzsaws) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="69_SpinPlatform" src="https://github.com/user-attachments/assets/4cef5091-8842-4cb2-93c9-9059f3cfab74" />

Spinning Platforms are objects in Sonic the Hedgehog, appearing in Scrap Brain Zone. Their appearance and spinning behavior share similarities with the [Spinning Conveyor Platforms](./SBZ-Spinning-Conveyor-Platforms) of the same zone.

# Code
**File:** _[_incObj/69 SBZ Spinning Platforms.asm](../blob/S1F-StockDriver/_incObj/69%20SBZ%20Spinning%20Platforms.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Solidity
* **Type:** Full
* **Width:** 27px
* **Height (jumping):** 7px
* **Height (walking):** 8px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | WaitMaster | WaitMaster | SpinFlag | ~ | TimeSync | TimeSync | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSpin_WaitTime` | 2 | time until change |
| `$32` | `obSpin_WaitMaster` | 2 | time between changes |
| `$34` | `obSpin_SpinFlag` | 1 | 1 = switch between animations, spinning platforms only |
| `$36` | `obSpin_TimeSync` | 2 | bitmask used to synchronise timing: subtype $8x = $3F; subtype $9x = $7F |