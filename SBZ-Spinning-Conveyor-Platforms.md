| <- $6E: [SBZ Electric Orb](./SBZ-Electric-Orb) | [Object List](./Editing-Objects#object-pointers) | $70: [SBZ Girder](./SBZ-Girder) -> |
| :--- | :---: | ---: |

Spinning Conveyor Platforms are objects in Sonic the Hedgehog, appearing in Scrap Brain Zone Act 1. Their code shares many similarities to the Labyrinth Zone's [Conveyor Platforms](./LZ-Conveyor-Platforms).

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |