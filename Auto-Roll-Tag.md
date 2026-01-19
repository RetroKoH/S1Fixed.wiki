| <- $03: [Path Swapper](./Path-Swapper) | [Object List](./Editing-Objects#object-pointers) | $0C: [LZ Breakable Pole](./LZ-Breakable-Pole) |
| :--- | :---: | ---: |

The Auto Roll Tag is an object in Sonic the Hedgehog, theoretically able to appear anywhere in the game where its necessary to force Sonic into a roll state, though it only appears in Green Hill Zone. The functionality of this object is what forces Sonic to roll through the S-shaped tunnels in Green Hill Zone.

This object was backported from Sonic 2, removing the need for the dedicated subroutine found in **Sonic_Loops**.

# Code
**File:** _[_incObj/04 Auto Roll Tag.asm](../blob/S1F-StockDriver/_incObj/04%20Auto%20Roll%20Tag.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>This object replaces the original system, wherein forced roll handling was performed via a dedicated subroutine. If Sonic ran through specific chunks, he would be forced into a roll state. This object, in conjunction with Object 03, completely eliminates any need for that subroutine.</li>
</ul>
</details>

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Sonic 1 used a 256x256 chunk system that has been converted to 128x128.</li>
<li>This object replaces the original system, wherein loop handling was performed via a flag check. If Sonic ran through specific chunks, the chunk would swap with another, visually identical chunk, whose solidity would allow him to run through.</li>
</ul>
</details>

<details>
<summary><b>Changes from Sonic 2</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The object has been slightly rewritten to process more efficiently.</li>
</details>

# Subtypes
...

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |

# Later Game Equivalents
## Sonic 2
* To be noted
## Sonic 3 & Knuckles
* To be noted