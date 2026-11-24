| <- $3D: [Vertical Door](./Vertical-Door) | [Object List](./Editing-Objects#object-pointers) | $3F: [Large Horizontal Door](./Large-Horizontal-Door) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="3E_Prison" src="https://github.com/user-attachments/assets/ebf34405-d3cc-44b6-9086-686af567e570" />

The Prison Capsule is an object in Sonic the Hedgehog, appearing at the end of almost every third Act, with the exception of Scrap Brain Zone Act 3. When Sonic hits the button at the top of the capsule, it [explodes](./Boss-Explosion) and breaks open. Many [animals](./Animals) then spawn and flee the area before the [Got Through Card](./Got-Through-Card) appears to close the level.

# Code
**File:** _[_incObj/3E Prison Capsule.asm](../blob/S1F-StockDriver/_incObj/3E%20Prison%20Capsule.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes that are utilized in the object placement layout. It does, however, have multiple subtypes that are utilized during object runtime.
* **Subtype 00** is the Prison Capsule's body.
* **Subtype 01** is the Prison Capsule's button.

# Solidity
* **Type:** Full
The solidity for this object is dependent on its subtype.

### Capsule Body (Subtype 00)
* **Width:** 43px
* **Height (jumping):** 24px
* **Height (walking):** 24px

### Capsule Button (Subtype 01)
* **Width:** 23px
* **Height (jumping):** 8px
* **Height (walking):** 8px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ColType | ColProp | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | AnimalCount |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obPrison_StartY` | 2 | starting Y-axis position |
| `$3F` | `obPrison_AnimalCount` | 1 | number of animals spawned from the prison |