| <- $13: [Fireball Maker](./Fireball-Maker) | [Object List](./Editing-Objects#object-pointers) | $15: [Swinging Platforms](./Swinging-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_004" src="https://github.com/user-attachments/assets/cfd24ec7-4b31-47eb-9ce6-1f5ae6eb6956" />

The Wrecking Ball is an object in Sonic the Hedgehog, appearing in Green Hill Zone. It has an anchor, a chain, and an ball that hurts Sonic if collided with.

# Code
**File:** _[_incObj/14 GHZ Wrecking Ball.asm](../blob/S1F-StockDriver/_incObj/14%20GHZ%20Wrecking%20Ball.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>New ball rotation mechanic implemented.</li>
<li>The object has been reworked to utilize sub-sprites.</li>
</details>

# Subtypes
This object's subtype follows the following bit format: `%00000LLL`.
* 0LLL - Number of chain links (0-7, will be expanded to 15).

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | ID | Render | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos | YPos | YPos |
| **1x** | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ | ~ | ~ |
| **2x** | ColType | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

# Sprite Data
...

# Later Game Equivalents
* ???