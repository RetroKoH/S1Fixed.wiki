| <- $63: [LZ Conveyor Platforms](./LZ-Conveyor-Platforms) | [Object List](./Editing-Objects#object-pointers) | $65: [LZ Waterfalls](./LZ-Waterfalls) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="64_Bubbler" src="https://github.com/user-attachments/assets/b4b31a02-0b90-46ed-a60e-ca4f0a03266a" />

The Bubbler is an object in Sonic the Hedgehog, appearing in Labyrinth Zone, as well as Scrap Brain Zone Act 3. The bubbler sits on the ground, spawning bubbles of various sizes at random intervals.

# Code
**File:** _[_incObj/64 Bubbles.asm](../blob/S1F-StockDriver/_incObj/64%20Bubbles.asm)_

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
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | Angle | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | Inhalable | ~ |
| **3x** | StartX | StartX | WaitTime | WaitMaster | MiniCount | Flag | RandomTime | RandomTime | TypeList | TypeList | TypeList | TypeList | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2E` | `obBubble_Inhalable` | 1 | flag set when bubble is collectable (sub only) |
| `$30` | `obBubble_StartX` | 2 | starting X-axis position (sub only) |
| `$32` | `obBubble_WaitTime` | 1 | time until next bubble spawn (master only) |
| `$33` | `obBubble_WaitMaster` | 1 | time between bubble spawns (master only) |
| `$34` | `obBubble_MiniCount` | 1 | number of smaller bubbles to spawn |
| `$35` | `obBubble_Flag` | 1 | 1 = bubbles currently spawning; +$40 = large bubble spawned; +$80 = allow large bubble |
| `$36` | `obBubble_RandomTime` | 2 | randomised time between mini bubble spawns |
| `$38` | `obBubble_TypeList` | 4 | address of bubble type list |