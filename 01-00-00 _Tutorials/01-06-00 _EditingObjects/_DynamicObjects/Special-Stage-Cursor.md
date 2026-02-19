| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_000" src="https://github.com/user-attachments/assets/420b0005-049d-4915-a822-fb81a1898067" />

The Special Stage Cursor is an object in Sonic the Hedgehog, appearing only in the Special Stage when using Debug Mode. It is part of an all-new Debug Mode framework coded from scratch, based on the Debug Mode framework seen in the 2013 and Origins versions of Sonic the Hedgehog. This object is purely visual, meant to show the player where their selected item will be placed within the Special Stage.

# Code
**File:** _[_incObj/-- SS Debug Cursor.asm](../blob/S1F-StockDriver/_incObj--%20SS%20Debug%20Cursor.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Sonic 1 used the standard Debug Mode in the Special Stage, allowing the player to only place Ring objects (Obj25). These objects are unable to move properly within the stage, and Sonic is unable to collect them, due to not being programmed to interact with other objects.</li>
<li>This object displays the location at which Special Stage blocks are placed by the new system.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ~ | ~ | ~ | DispWid | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

# Later Game Equivalents
N/A