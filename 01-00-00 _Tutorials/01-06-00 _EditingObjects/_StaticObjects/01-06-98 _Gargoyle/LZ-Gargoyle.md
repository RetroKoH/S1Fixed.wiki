| <- $61: [LZ Blocks](./LZ-Blocks) | [Object List](./Editing-Objects#object-pointers) | $63: [LZ Conveyor Platforms](./LZ-Conveyor-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="62_Gargoyle" src="https://github.com/user-attachments/assets/49504e00-9ba7-4df1-ab72-62c117f320be" />

The Gargoyle is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. This object consisted of two types: A Gargoyle head, and the fireballs that it spits out. The Gargoyle has no hitbox, or solidity properties. It simply exists to spawn the fireballs. The fireballs are now their own object.

# Code
**File:** _[_incObj/62 Gargoyle.asm](../blob/S1F-StockDriver/_incObj/62%20Gargoyle.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | ~ | ~ | FrameTime |
| **2x** | ColType | ~ | Status | DispWid | ~ | ~ | ~ | ShieldProp | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | SpawnTime | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obGar_SpawnTime` | 1 | stored time between fireballs (replacing obDelayAni) |