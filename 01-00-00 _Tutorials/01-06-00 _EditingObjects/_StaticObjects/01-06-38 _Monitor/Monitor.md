| <- $22: [Buzz Bomber Badnik](./Buzz-Bomber-Badnik) | [Object List](./Editing-Objects#object-pointers) | $28: [Animals](./Animals) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="26_Monitor" src="https://github.com/user-attachments/assets/4e77c267-b3bc-4444-9f7d-7d791acf3eb4" />

The Monitor is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode GM_Level, with the exception of Final Zone (though they can still be spawned in via Debug Mode). The Monitor is a solid box that can be stood upon, or pushed against, like any normal solid object, but when Sonic rolls into it, it breaks open, creating an [explosion](./Item-Explosion), and a [contents icon](./Monitor-Contents), the latter granting Sonic a powerup.

# Code
**File:** _[_incObj/26 Monitor.asm](../blob/S1F-StockDriver/_incObj/26%20Monitor.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
There are a variety of monitor types that will be outlined here.

# Solidity
* **Type:** Top and Sides (**Mon_SolidSides**)
* **Width:** 26px
* **Height:** 15px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | Routine | Falling | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$25` | `obMon_Falling` | 1 | nonzero while the monitor is falling |