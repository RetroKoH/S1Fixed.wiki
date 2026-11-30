| <- $04: [Auto Roll Tag](./Auto-Roll-Tag) | [Object List](./Editing-Objects#object-pointers) | $0C: [LZ Flapping Door](./LZ-Flapping-Door) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_002" src="https://github.com/user-attachments/assets/01d81f78-624f-4ea6-acff-2d0042d9ec2d" />

The Breakable Pole is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It appears in water tunnels, where Sonic can latch onto them and hang on for a short time. Pressing one of the jump buttons releases Sonic's hold on the pole. If the player doesn't press one of the jump buttons, the pole will snap. In either case, Sonic is sent further down the current of the water tunnel.

# Code
**File:** _[_incObj/0B Pole That Breaks.asm](../blob/S1F-StockDriver/_incObj/0B%20Pole%20that%20Breaks.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Faster timer calculation during object initialization.</li>
<li>Routine 02: <b>Pole_Action</b> has had the logic for handling Sonic grabbing onto and hanging from it split off into their own separate routines: <b>Pole_Grab</b> and <b>Pole_Hang</b>, respectively. This reduces the amount of processing the object does on a given frame. <b>Pole_Action</b> now only runs <b>RememberState</b>. Sonic's object collision handling has been modified so that when he collides with the pole, the pole's routine will advance to <b>Pole_Grab</b>, which then immediately falls through to <b>Pole_Hang</b>.</li>
</ul>
</details>

# Subtypes
This object's subtype dictates how long Sonic can hold onto it before it snaps.  

The formula is `subtype*60`.

# Collision
* **Height:** 64px
* **Width:** 8px
* **Collision Type:** Routine Increment  
Collision with this object's hitbox will advance the object's routine counter.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | ~ | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColHeight | ColWidth | ~ | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ColType | ~ | ~ | ~ | ~ | ~ |
| **3x** | GrabTime | GrabTime | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obPole_GrabTime` | 2 | time between grabbing the pole & breaking |

# Sprite Data
* **Art Tiles:** [_artnem/LZ Breakable Pole.nem_](../blob/S1F-StockDriver/artnem/LZ%20Breakable%20Pole.nem) (8 tiles; Nemesis-compressed)
* **Sprite Mappings:** [__maps/Pole that Breaks.asm_](../blob/S1F-StockDriver/_maps/Pole%20that%20Breaks.asm)
* **VRAM Location:** _ArtTile_LZ_Pole_ ($445)

# Later Game Equivalents
* _ObjC1_ - Sonic 2 (Wing Fortress Zone)
* _Obj_HCZBreakableBar_ - Sonic 3 & Knuckles (Hydrocity Zone)