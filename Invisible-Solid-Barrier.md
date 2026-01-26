| <- $70: [SBZ Girder](./SBZ-Girder) | [Object List](./Editing-Objects#object-pointers) | $72: [SBZ Teleporter](./SBZ-Teleporter) -> |
| :--- | :---: | ---: |

The Invisible Solid Barrier is an object in Sonic the Hedgehog, appearing in various levels throughout the game. It is an invisible object spanning across a designated rectangular space based on its subtype, similar to the [Lava Tag](./Lava-Tag). This object is placed over portions of the foreground that require additional solidity-related properties. These objects allow Sonic to be crushed by ceilings, and pushed out of walls while standing still on moving objects. Without this object, both of these functions would be impossible without an extensive rework of the solidity detection system.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |