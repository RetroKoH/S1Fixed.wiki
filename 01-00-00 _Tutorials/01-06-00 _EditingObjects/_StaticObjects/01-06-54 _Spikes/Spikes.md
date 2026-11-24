| <- $33: [Pushable Blocks](./Pushable-Blocks) | [Object List](./Editing-Objects#object-pointers) | $3B: [Purple Rock](./Purple-Rock) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="36_Spikes" src="https://github.com/user-attachments/assets/dd964d82-9ba3-4902-aa90-39a6093ac1f3" />

The Spikes are objects in Sonic the Hedgehog, appearing in every zone of the game, except for Final Zone (though they can be spawned in via Debug Mode). They are a solid object, with one side being painful to the touch. Due to a collision bug, Sonic can actually take damage from two side of the object: The pointed end, and the flat end on the opposite side of the pointed end.

# Code
**File:** _[_incObj/36 Spikes.asm](../blob/S1F-StockDriver/_incObj/36%20Spikes.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object's subtype follows the following bit format: `%0SSSMMMM`.
* MMMM - The lower nybble dictates spike movement behavior.
    * If the value == 0: The spikes don't move.
    * If the value == 1: The spikes move up and down.
    * If the value > 1: The spikes move left and right.

* 0SSS - The upper nybble dictates the size and orientation of the spikes.
    * **0x** - 3 vertical spikes (pointed up by default)
    * **1x** - 3 horizontal spikes (pointed left by default)
    * **2x** - 1 vertical spike
    * **3x** - 3 wide vertical spikes
    * **4x** - 6 wide vertical spikes
    * **5x** - 1 horizontal spike

# Solidity
* **Type:** Full  

The solidity for this object is dependent on its subtype.

### Subtype $0X (3 Vertical Spikes)
* **Width:** 31px
* **Height (jumping):** 16px
* **Height (walking):** 17px

### Subtype $1X (3 Horizontal Spikes)
* **Width:** 27px
* **Height (jumping):** 32px
* **Height (walking):** 33px

### Subtype $2X (1 Vertical Spike)
* **Width:** 15px
* **Height (jumping):** 16px
* **Height (walking):** 17px

### Subtype $3X (3 Wide Vertical Spikes)
* **Width:** 39px
* **Height (jumping):** 16px
* **Height (walking):** 17px

### Subtype $4X (6 Wide Vertical Spikes)
* **Width:** 75px
* **Height (jumping):** 16px
* **Height (walking):** 17px

### Subtype $5X (1 Horizontal Spike)
* **Width:** 27px
* **Height (jumping):** 4px
* **Height (walking):** 5px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | MoveDist | MoveFlag | MoveTime | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSpike_StartX` | 2 | starting X-axis position |
| `$32` | `obSpike_StartY` | 2 | starting Y-axis position |
| `$34` | `obSpike_MoveDist` | 1 | pixel distance to move object * $100, either direction |
| `$35` | `obSpike_MoveFlag` | 1 | 0 = original position; 1 = moved position |
| `$36` | `obSpike_MoveTime` | 1 | time until object moves again |