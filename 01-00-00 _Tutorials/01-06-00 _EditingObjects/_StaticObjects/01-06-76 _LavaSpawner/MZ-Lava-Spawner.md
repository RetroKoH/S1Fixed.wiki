| <- $4B: [Giant Ring](./Giant-Ring) | [Object List](./Editing-Objects#object-pointers) | $4D: [SYZ Spikebar](./SYZ-Spikebar) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="4C_LavaSpawn" src="https://github.com/user-attachments/assets/98626a7f-0f96-4317-be2f-3dfe6b4e3d28" />

The Lavafall/Lava Geyser Spawner is an object in Sonic the Hedgehog, appearing in the lower areas of Marble Zone. It functions in one of two ways:

### Lava Geyser Spawner
It usually lays dormant, with no signs of its presence, but when Sonic pushes a [pushable green block](./Pushable-Blocks) into the lava, and it floats toward this object, it will spawn a lava geyser which erupts, shooting the block, and Sonic, into the air.

### Lavafall Spawner
The actual spawner object lies below, in the lava. When loaded, it spawns the lavafall object up above, which falls as a stream of lava into the pooled lava below.

# Code
**File:** _[_incObj/4C Lava Geyser Maker.asm](../blob/S1F-StockDriver/_incObj/4C%20Lava%20Geyser%20Maker.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes dictating what it should spawn.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Time | Time | TimeMaster | TimeMaster | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obGMake_Time` | 2 | current time remaining |
| `$32` | `obGMake_TimeMaster` | 2 | time delay |
| `$3E` | `obGeyser_Parent` | 2 | RAM address of parent object |