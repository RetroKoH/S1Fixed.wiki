| <- $47: [SYZ Bumper](./SYZ-Bumper) | [Object List](./Editing-Objects#object-pointers) | $49: [Waterfall Sound](./Waterfall-Sound) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="48_RisePlatform" src="https://github.com/user-attachments/assets/0c681a46-888a-4b83-95c4-3b4ff3512d87" />

The Rising Platform is an object in Sonic the Hedgehog, appearing in Labyrinth Zone, as well as Scrap Brain Zone Act 3. When stood upon, this platform sinks momentarily, before suddenly rising. It is often found in depressed areas where spikes loom far above, posing as a crushing hazard.

This object was once a subtype of Object 56. It also has a collision bug from the original game which allows Sonic to jump straight through it.

# Code
**File:** _[_incObj/48 LZ Rising Platform.asm](../blob/S1F-StockDriver/_incObj/48%20LZ%20Rising%20Platform.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 43px
* **Height (jumping):** 12px
* **Height (walking):** 13px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | WaitTime | WaitTime | StartY | StartY | ~ | ~ | ~ | ~ | Flag | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obLRise_WaitTime` | 2 | time delay for block movement |
| `$32` | `obLRise_StartY` | 2 | starting Y-axis position (used by LBlk_Sink) |
| `$38` | `obLRise_Flag` | 1 | 1 = untouched; 0 = touched (used by LBlk_Sink) |