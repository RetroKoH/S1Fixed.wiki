| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

| <- $3E: [Prison Capsule](./Prison-Capsule) | [Object List](./Editing-Objects#object-pointers) | $40: [Moto Bug Badnik](./Moto-Bug-Badnik) -> |
| :--- | :---: | ---: |

The Boss Explosion is an object in Sonic the Hedgehog, theoretically able to appear in all playable stages in the standard game mode GM_Level, though it only actually appears in specific instances. The explosion is created whenever a boss is defeated, a [prison capsule](./Prison-Capsule) is destroyed, a [Bomb Badnik](./Bomb-Badnik) detonates, or a [Ball Hog Cannonball](./Cannonball) blows up.

# Code
**File:** _[_incObj/-- Explosions.asm](../blob/S1F-StockDriver/_incObj/--%20Explosions.asm)_

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

# Sprite Data
...