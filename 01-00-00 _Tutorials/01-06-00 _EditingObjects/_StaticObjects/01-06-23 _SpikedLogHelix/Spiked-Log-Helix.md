| <- $16: [LZ Harpoon](./LZ-Harpoon) | [Object List](./Editing-Objects#object-pointers) | $18: [Platforms](./Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_006" src="https://github.com/user-attachments/assets/b3cc878e-83fe-4784-bab1-7620b8a70558" />

The Spiked Log Helix is an object in Sonic the Hedgehog, appearing in Green Hill Zone Act 3. It consists of a series of tiny spikes that rotate around in a cylindrical formation around a log. When a spike is pointed straight upward, it can hurt Sonic.

# Code
**File:** _[_incObj/17 Spiked Pole Helix.asm](../blob/S1F-StockDriver/_incObj/17%20Spiked%20Pole%20Helix.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This object now uses sub-sprites for the spinning spikes.</li>
</ul>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |