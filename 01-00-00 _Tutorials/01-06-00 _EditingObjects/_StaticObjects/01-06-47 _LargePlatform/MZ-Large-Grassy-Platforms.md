| <- $2E: [MZ Sinking Grassy Platform](./MZ-Sinking-Grassy-Platform) | [Object List](./Editing-Objects#object-pointers) | $30: [MZ Green Glass Blocks](./MZ-Green-Glass-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2F_LargePlatform" src="https://github.com/user-attachments/assets/d5c5fec0-1cf1-4d35-a22a-8bbf8e6b19d3" />

The Large Grassy Platforms are objects in Sonic the Hedgehog, appearing in the higher areas of Marble Zone. There are two variations of this object, both sharing a few qualities: They are solid, composed mostly of purple brick, and covered in grass. They both move up and down as they sit in lava, with no other form of interaction.

The Sinking Grassy Platform was originally a subtype of this object, but that has since been split off into its own object.

# Code
**File:** _[_incObj/2F MZ Large Grassy Platforms.asm](../blob/S1F-StockDriver/_incObj/2F%20MZ%20Large%20Grassy%20Platforms.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes that dictate its shape and movement.

# Solidity
* **Type:** Full  

The solidity for this object is dependent on its subtype.

### Flat Platforms
* **Width:** 43px
* **Height (jumping):** 48px
* **Height (walking):** 48px

### Curved Platforms
This variant runs unique subroutines for solidity instead of the standard **SolidObject** subroutine.
* **Width:** 75px
* **Height:** 32px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | StartX | StartX | StartY | StartY |
| **3x** | ColPtr | ColPtr | ColPtr | ColPtr | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2A` | `obLGrass_StartX` | 2 | starting X-axis position |
| `$2C` | `obLGrass_StartY` | 2 | starting Y-axis position |
| `$30` | `obLGrass_ColPtr` | 4 | pointer to collision data |