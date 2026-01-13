| [Object List](./Editing-Objects#object-pointers) | $04: [Auto Roll Tag](./Auto-Roll-Tag) -> |
| :---: | ---: |

The Path Swapper is an object in Sonic the Hedgehog, theoretically able to appear anywhere in the game where its necessary to change Sonic's collision path, though it only appears in Green Hill and Star Light Zones, positioned in and around the levels' loops. The functionality of this object is how Sonic is able to run through complex terrain, such as loop-de-loops.

This object was backported from Sonic 2, removing the need for the dedicated subroutine found in **Sonic_Loops**.

# Code
**File:** _[_incObj/03 Collision Switcher.asm](../blob/S1F-StockDriver/_incObj/03%20Collision%20Switcher.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Sonic 1 used a 256x256 chunk system that has been converted to 128x128.</li>
<li>This object replaces the original system, wherein loop handling was performed via a flag check. If Sonic ran through specific chunks, the chunk would swap with another, visually identical chunk, whose solidity would allow him to run through.</li>
</ul>
</details>

# Subtypes
This object has various subtypes that dictate how Sonic's collision handling works, based on the direction of collision, and whether or not he is grounded.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |

# Later Game Equivalents
## Sonic 2
* To be noted
## Sonic 3 & Knuckles
* To be noted