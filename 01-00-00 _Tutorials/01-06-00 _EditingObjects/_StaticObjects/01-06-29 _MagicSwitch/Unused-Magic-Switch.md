| <- $1C: [Scenery](./Scenery) | [Object List](./Editing-Objects#object-pointers) | $1E: [Ball Hog Badnik](./Ball-Hog-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="s1built_000" src="https://github.com/user-attachments/assets/3d5e9108-e0ec-40e6-8865-3772778df108" />

An unused switch that was designed to be disguised as a piece of ordinary grass in the Green Hill Zone tileset, activating when Sonic walked over the top of it. A grey door object was intended to be opened by pressing this switch. It remains unused in the final game.

**NOTE**: There are plans to properly restore this object (and the accompanying door) in S1Fixed. More info can be found [here at TCRF](https://tcrf.net/Proto:Sonic_the_Hedgehog_(Genesis)/Unused_Content#Object_1D_.26_2A_.28GHZ_Hidden_Button_and_Door.29). It will be paired with Object 29, since Object 2A is now the Auto Door in Scrap Brain Zone.

# Code
**File:** _[_incObj/1D Unused Switch.asm](../blob/S1F-StockDriver/_incObj/1D%20Unused%20Switch.asm)_

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSwi_StartY` | 2 | starting Y-axis position |