| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_000" src="https://github.com/user-attachments/assets/633e9538-2f97-4974-adbe-e58aef69a346" />

The Buzz Bomber Missile is an object in Sonic the Hedgehog, spawned by the [Buzz Bomber Badnik](./Buzz-Bomber-Badnik). Once released, it moves downward in a diagonal trajectory. Early versions of the game intended for the missile to explode upon hitting terrain. Unlike most objects that explode, this one would have created a [unique explosion](./Unused-Missile-Explosion), the likes of which can be seen in the prototype.

**NOTE**: An elective mod is planned to restore this behavior.

# Code
**File:** _[_incObj/22 Buzz Bomber.asm](../blob/S1F-StockDriver/_incObj/22%20Buzz%20Bomber.asm)_

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |