| <- $7A: [SBZ Sliding Metal Bar](./SBZ-Sliding-Metal-Bar) | [Object List](./Editing-Objects#object-pointers) | $7F: [SBZ3 Large Sliding Platform](./SBZ3-Large-Sliding-Platform) -> |
| :--- | :---: | ---: |

The Hidden Bonus Flag is an object in Sonic the Hedgehog, appearing at the end of every first and second Act, just above the [Signpost](./Signpost). It is invisible at first, but if Sonic finds it, it appears, granting Sonic points equal to the amount displayed on the flag.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |