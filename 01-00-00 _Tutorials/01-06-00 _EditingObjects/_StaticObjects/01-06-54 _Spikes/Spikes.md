| <- $33: [Pushable Blocks](./Pushable-Blocks) | [Object List](./Editing-Objects#object-pointers) | $3B: [Purple Rock](./Purple-Rock) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="36_Spikes" src="https://github.com/user-attachments/assets/dd964d82-9ba3-4902-aa90-39a6093ac1f3" />

The Spikes are objects in Sonic the Hedgehog, appearing in every zone of the game, except for Final Zone (though they can be spawned in via Debug Mode). They are a solid object, with one side being painful to the touch. Due to a collision bug, Sonic can actually take damage from two side of the object: The pointed end, and the flat end on the opposite side of the pointed end.

# Code
**File:** _[_incObj/36 Spikes.asm](../blob/S1F-StockDriver/_incObj/36%20Spikes.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |