| <- $26: [Monitor](./Monitor) | [Object List](./Editing-Objects#object-pointers) | $29: [Unused Tunnel Door](./Unused-Tunnel-Door) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="28_Animal" src="https://github.com/user-attachments/assets/848dc625-9e82-4294-b98d-eced38f99880" />

The Animal is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode GM_Level, with the exception of Final Zone, due to no badniks being present in said stage (though they can still be spawned in via Debug Mode). They also appear during the ending sequence.

Animals appear under one of three conditions:
* A badnik is destroyed **(Dynamic Object)**.
  * These animals fall from the [explosion](./Item-Explosion), and upon landing on terrain, they flee to the left.
  * Only one of two animals will appear, based on the current zone.
* A [Prison Capsule](./Prison-Capsule) is opened up **(Dynamic Object)**.
  * These animals appear from within the capsule, fleeing to either the left or the right.
  * Only two types of animals will appear, based on the current zone.
* The Ending sequence **(Static Object $28)**.
  * Some of these animals move to follow Sonic, while others hop in place.
  * All animals appear in the Ending sequence.

**NOTE**: Animals do not spawn from badniks if the Enemy Rings elective mod is active. They still appear in the other two instances.

# Code
**File:** _[_incObj/28 Animals.asm](../blob/S1F-StockDriver/_incObj/28%20Animals.asm)_

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | FrameTime |
| **2x** | ~ | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | Subtype | Direction | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | Type | ~ | VelX | VelX | VelY | VelY | PrisonNum | PrisonNum | ~ | ~ | ~ | ~ | CapsuleAddr | CapsuleAddr | Combo | Combo |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$29` | `obAnimal_Direction` | 1 | animal goes left/right |
| `$30` | `obAnimal_Type` | 1 | type of animal (0-$B) |
| `$32–$33` | `obAnimal_VelX` | 2 | horizontal speed |
| `$34–$35` | `obAnimal_VelY` | 2 | vertical speed |
| `$36–$37` | `obAnimal_PrisonNum` | 2 | id num for animals in prison capsule, lets them jump out 1 at a time |
| `$3C–$3D` | `obAnimal_CapsuleAddr` | 2 | address of prison capsule that spawned this animal (if applicable) |
| `$3E–$3F` | `obEnemy_Combo` | 2 | number of enemies broken in a row (0-$A) |