| <- $8D: [Super Sonic Stars](./Super-Sonic-Stars) | [Object List](./Editing-Objects#object-pointers) | $8F: [Goggles](./Goggles) -> |
| :--- | :---: | ---: |

The After Image Effect is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode GM_Level, along with Sonic. It only appears if Sonic has Super Shoes, or becomes Super Sonic. If the relevant mod is disabled, this object will not be present in the game.

# Code
**File:** _[_incObj/-- AfterImages.asm](../blob/S1F-StockDriver/_incObj/--%20AfterImages.asm)_

# Subtypes
If any value (should be $02) is loaded into obSubtype, the after-images will follow the object loaded into _v_followobject_. Otherwise, it will follow the object loaded into _v_player_ (usually Sonic).

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |