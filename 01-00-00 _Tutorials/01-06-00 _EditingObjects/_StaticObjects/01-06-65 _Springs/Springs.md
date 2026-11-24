| <- $40: [Moto Bug Badnik](./Moto-Bug-Badnik) | [Object List](./Editing-Objects#object-pointers) | $42: [Newtron badnik](./Newtron-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="41_Springs" src="https://github.com/user-attachments/assets/902fdc09-58bf-4fb9-b39b-5f154031f49c" />

The Springs are objects in Sonic the Hedgehog, appearing in all playable stages in the standard game mode GM_Level, with the exception of Final Zone (though they can still be spawned in via Debug Mode). They are a solid object, with one side being able to send Sonic in the opposite direction at high speed. Springs can be red or yellow, with the former being far stronger. They can point in all four cardinal directions (up, down, left, right). Due to a quirk (bug?), horizontal springs don't launch you unless you are grounded.

# Code
**File:** _[_incObj/41 Springs.asm](../blob/S1F-StockDriver/_incObj/41%20Springs.asm)_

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

### Left/Right Facing Springs
* **Width:** 19px
* **Height (jumping):** 14px
* **Height (walking):** 15px

### Up/Down Facing Springs
* **Width:** 27px
* **Height (jumping):** 8px
* **Height (walking):** 16px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | ~ | 2ndRout | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Power | Power | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSpring_Power` | 2 | power of current spring |