| <- $65: [LZ Waterfalls](./LZ-Waterfalls) | [Object List](./Editing-Objects#object-pointers) | $67: [SBZ Convex Wheel](./SBZ-Convex-Wheel) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="66_RotatingJunc" src="https://github.com/user-attachments/assets/a80e83b6-e304-458d-ae9c-5c25a5e23e9a" />

The Rotating Junction is an object in Sonic the Hedgehog, found in Scrap Brain Zone Act 1. This is a solid object that sucks Sonic in when its round slot approaches. It then spits Sonic out in one of two designated openings. The direction of the rotation can be reversed.

# Code
**File:** _[_incObj/66 Rotating Junction.asm](../blob/S1F-StockDriver/_incObj/66%20Rotating%20Junction.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
The subtype's lower nybble dictates the ID of the switch that toggles this object's direction. The upper nybble has no effect on the object.

# Solidity
* **Type:** Full
* **Width:** 48px
* **Height (jumping):** 48px
* **Height (walking):** 49px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | GrabFrame | Direction | ButtonFlag | ButtonNum | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obJun_GrabFrame` | 1 | which frame the junction grabbed Sonic on |
| `$31` | `obJun_Direction` | 1 | direction of rotation: 1 or -1 (added to the frame number) |
| `$32` | `obJun_ButtonFlag` | 1 | flag set when button is pressed |
| `$33` | `obJun_ButtonNum` | 1 | which button will reverse the disc |