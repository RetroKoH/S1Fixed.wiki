| <- $2F: [MZ Large Grassy Platforms](./MZ-Large-Grassy-Platforms) | [Object List](./Editing-Objects#object-pointers) | $31: [Chained Stompers](./Chained-Stompers) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="30_GlassBlock" src="https://github.com/user-attachments/assets/adfeb8b9-1e48-40c0-9bd5-953ef82b3160" />

The Green Glass Block is an object in Sonic the Hedgehog, appearing in the lower areas of Marble Zone. Each glass block object consists of the glass pillar itself, along with a sheen that runs up and down the pillar. Some move up and down slowly, posing as a crushing hazard, while others stay completely still until you hit a connected [button switch](./Button).

This object is planned to utilize subsprites for the white shine.

# Code
**File:** _[_incObj/30 MZ Large Green Glass Blocks.asm](../blob/S1F-StockDriver/_incObj/30%20MZ%20Large%20Green%20Glass%20Blocks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes.

# Solidity
* **Type:** Full
* **Width:** 43px
* **Height (jumping):** 72px
* **Height (walking):** 73px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |