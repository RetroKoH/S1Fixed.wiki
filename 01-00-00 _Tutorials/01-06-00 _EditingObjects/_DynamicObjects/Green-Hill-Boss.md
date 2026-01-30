| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Green Hill Zone Boss is an object in Sonic the Hedgehog, serving as one of 6 boss fight objects in the game. This object is the ship, with the face, the exhaust flame, and the swinging ball being their own objects. Like all other bosses, this object is programmed to take 8 hits from Sonic before entering an [exploding](./Boss-Explosion) routine. The level ends as the boss flees, unlocking the screen and clearing the way for the [Prison Capsule](./Prison-Capsule).

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |