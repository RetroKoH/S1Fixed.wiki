| <- $11: [GHZ Bridge](./GHZ-Bridge) | [Object List](./Editing-Objects#object-pointers) | $13: [Fireball Maker](./Fireball-Maker) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_001" src="https://github.com/user-attachments/assets/66771f23-0a9d-4e94-a384-6c402d30ba2b" />

The SYZ Light is an object in Sonic the Hedgehog, appearing in Spring Yard Zone. It is purely a visual object, having no manner of interaction with Sonic whatsoever. It isn't even solid, as the solid block that it is found in is merely part of the level's terrain, and the spotlight graphic is purely for decoration.

**NOTE:** There may be plans to merge this object into the Scenery object, due to its decorative nature.

# Code
**File:** _[_incObj/12 Light.asm](../blob/S1F-StockDriver/_incObj/12%20Light.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object now uses one of the global sync animation timers to animate itself, due to having identical timing.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |