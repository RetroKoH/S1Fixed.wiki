| <- $18: [Platforms](./Platforms) | [Object List](./Editing-Objects#object-pointers) | $1A: [Collapsing Ledge](./Collapsing-Ledge) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_008" src="https://github.com/user-attachments/assets/4956e353-6dbd-4b89-acdd-9a573deb8ef6" />

The Giant Ball is a restored object in Sonic the Hedgehog, appearing in Green Hill Zone, but only in Debug Mode. It is visually identical to the chained swinging ball carried by the Green Hill Boss, but this one doesn't harm Sonic when touched. It is solid, and can be pushed forward or stood upon. When pushed, it will roll forward, destroying things in its path.

# Code
**File:** _[_incObj/19 Giant Ball.asm](../blob/S1F-StockDriver/_incObj/19%20Giant%20Ball.asm)_

<details>
<summary><b>Changes from Sonic 1 Prototype</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object has been given its own <b>TouchResponse</b> function to interact with other objects.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 35px
* **Height (jumping):** 24px
* **Height (walking):** 24px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | ~ | ~ | FrameTime |
| **2x** | Inertia | Inertia | Status | DispWid | Routine | ~ | Angle | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | TimeMaster | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$20` | `obInertia` | 2 | ground velocity |
| `$30` | `obGBall_TimeMaster` | 1 | timer (replacing obDelayAni) |