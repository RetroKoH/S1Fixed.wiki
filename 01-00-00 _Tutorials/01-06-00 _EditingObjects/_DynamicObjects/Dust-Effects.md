| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

The Dust Effects object is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode GM_Level, along with Sonic. In most situations, it is not visible, though it is always present. Depending on the situation, it appears as skid dust, wall jump dust, spindash dust, or dropdash dust.

# Code
**File:** _[_incObj/-- Drowning Countdown.asm](../blob/S1F-StockDriver/_incObj/--%20Drowning%20Countdown.asm)_

<details>
<summary><b>Changes from Sonic 2</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li><b>ELECTIVE MOD:</b> Drop Dash Dust effect added.</li>
<li><b>ELECTIVE MOD:</b> Dust effect triggers on Wall Jumps.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | RespawnAddr | RespawnAddr | ~ | ~ | ~ | ~ | Priority | Priority | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | ~ | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | RestartTime | RestartTime | ~ | ~ |
| **3x** | StartX | StartX | DisplayTime | BubbleType | ExtraBubbles | ~ | ExtraFlag | ExtraFlag | NumberTime | NumberTime | DelayTime | DelayTime | ~ | ~ | ~ | ~ |