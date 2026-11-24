| <- $70: [SBZ Girder](./SBZ-Girder) | [Object List](./Editing-Objects#object-pointers) | $72: [SBZ Teleporter](./SBZ-Teleporter) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="71_InvisiBarrier" src="https://github.com/user-attachments/assets/f81f6036-b867-4312-b235-d8e6c67e4110" />

The Invisible Solid Barrier is an object in Sonic the Hedgehog, appearing in various levels throughout the game. It is an invisible object spanning across a designated rectangular space based on its subtype, similar to the [Lava Tag](./Lava-Tag). This object is placed over portions of the foreground that require additional solidity-related properties. These objects allow Sonic to be crushed by ceilings, and pushed out of walls while standing still on moving objects. Without this object, both of these functions would be impossible without an extensive rework of the solidity detection system.

# Code
**File:** _[_incObj/71 Invisible Barriers.asm](../blob/S1F-StockDriver/_incObj/71%20Invisible%20Barriers.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
The subtype dictates the size of the block, with the low nybble determining _obHeight_, and the high nybble determining _obDispWid_.  

For both size parameters, the formula is the following:  
`SIZE = (NYB + 1) * 8`

# Solidity
Every subtype has the following **SolidObject** parameters.  
* **Type:** Full
* **Width:** _obDispWid_ + 11
* **Height (jumping):** _obHeight_
* **Height (walking):** _obHeight_ + 1

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | Status | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |