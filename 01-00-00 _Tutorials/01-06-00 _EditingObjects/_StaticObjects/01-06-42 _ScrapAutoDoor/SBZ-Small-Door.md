| <- $29: [Unused Tunnel Door](./Unused-Tunnel-Door) | [Object List](./Editing-Objects#object-pointers) | $2B: [Chopper Badnik](./Chopper-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2A_SBZDoor" src="https://github.com/user-attachments/assets/7d472766-3a0e-45a2-8615-1184b2ff0973" />

The SBZ Small Door is an object in Sonic the Hedgehog, appearing in Scrap Brain Zone Acts 1 and 2. It is a one-way door that opens from the middle, with both sides moving up and down, allowing Sonic to pass through. Once he does, however, there is no way to return, as the door remains shut.

This object takes the ID slot of Green Hill grey barrier door from the prototype, which used the ["Magic Switch"](./Unused-Magic-Switch) to open. It is unknown whether or not this object was any kind of successor to that object or not (though it's possible, due to the nature of opening as Sonic approaches, albeit without the need for a switch object).

# Code
**File:** _[_incObj/2A SBZ Small Door.asm](../blob/S1F-StockDriver/_incObj/2A%20SBZ%20Small%20Door.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Solidity
* **Type:** Full
* **Width:** 17px
* **Height (jumping):** 32px
* **Height (walking):** 33px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | Anim | AniFrame | FrameTime |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |