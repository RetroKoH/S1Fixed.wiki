| <- $4A: [LZ Cork](./LZ-Cork) | [Object List](./Editing-Objects#object-pointers) | $4C: [MZ Lavafall/Geyser Spawner](./MZ-Lava-Spawner) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="4B_GiantRing" src="https://github.com/user-attachments/assets/fd04aacb-d814-4938-84cc-0a1b9674b3c9" />

The Giant Ring is an object in Sonic the Hedgehog, appearing at the end of every first and second Act, just above the [Signpost](./Signpost). It only appears if Sonic has at least 50 rings, and if entered, it takes Sonic into the Special Stage after the [Got Through Card](./Got-Through-Card) tallies score bonuses.

# Code
**File:** _[_incObj/4B Giant Ring.asm](../blob/S1F-StockDriver/_incObj/4B%20Giant%20Ring.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Its art is dynamically loaded with DPLCs via <b>UltraDMAQueue</b>.</li>
<li>The flash effect, once its own object, has been incorporated into this object as a routine.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | FrameTime |
| **2x** | ColType | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |