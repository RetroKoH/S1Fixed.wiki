| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_013" src="https://github.com/user-attachments/assets/d6666018-d503-4d53-a30b-c1875c72e0c7" />

The Cannonball is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone. It is a dynamic object, spawned by the [Ball Hog Badnik](./Ball-Hog-Badnik) at timed intervals. Once released, it bounces along the ground, changing direction based on the floor's angle. After a set period of time, it explodes. Unlike most objects that explode, this one creates a [larger explosion](./Boss-Explosion), usually seen only with bosses.

# Code
**File:** _[_incObj/1E Ball Hog.asm](../blob/S1F-StockDriver/_incObj/1E%20Ball%20Hog.asm)_

# Routines
* **Cannonball** - The init routine
* **Cbal_Bounce** - The action routine

# Subtypes
This object has no subtypes. In Sonic 1, it had a subtype which was passed down from the Ball Hog to determine the amount of time it had before it exploded. In S1Fixed, the Ball Hog instead calculates this time once, upon initialization, and passes that time down to the Cannonball when spawned.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

# Sprite Data
...