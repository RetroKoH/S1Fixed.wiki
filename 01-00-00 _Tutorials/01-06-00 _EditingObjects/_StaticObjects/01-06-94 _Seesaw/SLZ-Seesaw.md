| <- $5D: [SLZ Fan](./SLZ-Fan) | [Object List](./Editing-Objects#object-pointers) | $5F: [Bomb badnik](./Bomb-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="5E_Seesaw" src="https://github.com/user-attachments/assets/3681da06-a57f-4556-8e66-c3e462b60199" />

The Seesaw is an object in Sonic the Hedgehog, found in Star Light Zone. It functions as a top-solid platform with three "modes": Down-to-Up, Up-to-Down, and Flat. Its mode changes either as Sonic walks along it, or if Sonic (or an accompanying spikeball) land on one side. When Sonic jumps onto one side, he launches the spikeball on the other end into the air. It flies up in an arc, before coming down on the side that Sonic was on when it was launched up. Sonic can use this to launch himself high into the air.

# Code
**File:** _[_incObj/5E Seesaw.asm](../blob/S1F-StockDriver/_incObj/5E%20Seesaw.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
...

# Solidity
* **Type:** Top-Solid
* **Width:** 48px

**Note:** This object doesn't have a single defined height like fully solid objects do, but it does utilize a heightmap in order to correctly position Sonic along its occasionally sloped surface.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | VelX | VelX | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | ~ | ~ | StartY | StartY | ~ | ~ | HitSpeed | HitSpeed | State | ~ | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSeesaw_StartX` | 2 | starting X-axis position |
| `$34` | `obSeesaw_StartY` | 2 | starting Y-axis position |
| `$38` | `obSeesaw_HitSpeed` | 2 | speed Sonic hits the seesaw |
| `$3A` | `obSeesaw_State` | 1 | seesaw: 0 = left raised; 2 = right raised; 1 = flat |
| `$3E` | `obSeesaw_Parent` | 2 | address of parent object |