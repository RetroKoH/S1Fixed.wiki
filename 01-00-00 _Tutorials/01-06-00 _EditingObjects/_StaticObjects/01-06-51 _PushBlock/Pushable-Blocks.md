| <- $32: [Button](./Button) | [Object List](./Editing-Objects#object-pointers) | $36: [Spikes](./Spikes) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="33_PushBlock" src="https://github.com/user-attachments/assets/c6396b39-e505-4a48-9131-20efc28ce5fa" />

The Pushable Block is an object in Sonic the Hedgehog, appearing in Marble Zone. The code file lists it as also appearing in Labyrinth Zone, and it's possible that the object was meant to appear in said zone, but this is not the case in the final game. The object, as the name implies, is meant to be pushed. When pushed into lava, Sonic can stand on it as it moves across the lava flow, granting him safe passage. One specific pushable block in Marble Act 1 has special properties, which allow it to rest atop a chained stomper. This block is meant to be pushed onto a [button switch](./Button), which triggers it and makes the [chained stomper](./Chained-Stompers) rise into the air. This is one of the rare instances of environmental objects interacting with one another, as most objects usually only interact with Sonic.

# Code
**File:** _[_incObj/33 Pushable Blocks.asm](../blob/S1F-StockDriver/_incObj/33%20Pushable%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes.

# Solidity
* **Type:** Full  

The solidity for this object is dependent on its subtype.

### Square Block
* **Width:** 27px
* **Height (jumping):** 16px
* **Height (walking):** 17px

### Long Rectangular Block
* **Width:** 75px
* **Height (jumping):** 16px
* **Height (walking):** 17px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | Width | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | Routine | 2ndRout | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | LavaSpeed | LavaSpeed | LavaFlag | ~ | StartX | StartX | StartY | StartY | PrevX | PrevX | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obPushB_LavaSpeed` | 2 | x axis speed when block is on lava |
| `$32` | `obPushB_LavaFlag` | 1 | 1 = block is on lava |
| `$34` | `obPushB_StartX` | 2 | starting X-axis position |
| `$36` | `obPushB_StartY` | 2 | starting Y-axis position |
| `$38` | `obPushB_PrevX` | 2 | previous X-axis position (used instead of pushing to the stack) |