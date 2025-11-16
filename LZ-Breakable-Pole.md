The Breakable Pole is an object in Sonic the Hedgehog, appearing in Labyrinth Zone. It appears in water tunnels, where Sonic can latch onto them and hang on for a short time. Pressing one of the jump buttons releases Sonic's hold on the pole. If the player doesn't press one of the jump buttons, the pole will snap. In either case, Sonic is sent further down the current of the water tunnel.

# Subtypes
This object's subtype dictates how long Sonic can hold onto it before it snaps. The formula is `subtype*60`.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| **1x** | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| **2x** | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| **3x** | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |

# Code File
[_incObj/0B Pole That Breaks](https://github.com/RetroKoH/S1Fixed/blob/S1F-StockDriver/_incObj/0B%20Pole%20that%20Breaks.asm)

# Changes from Sonic 1
* Word-length obPriority pointer due to the new Priority Manager.
* Word-Length obRespawnAddr added due to the S3K Object Manager.
* Faster timer calculation during object initialization.
* Routine 02: _Pole_Action_ has had the logic for handling Sonic grabbing onto and hanging from it split off into their own separate routines: _Pole_Grab_ and _Pole_Hang_, respectively. This reduces the amount of processing the object does on a given frame. _Pole_Action_ now only runs _RememberState_. Sonic's object collision handling has been modified so that when he collides with the pole, the pole's routine will advance to _Pole_Grab_, which then immediately falls through to _Pole_Hang_.

# Sprite Data

# Later Game Equivalents
* _ObjC1_ - Sonic 2 (Wing Fortress Zone)
* _Obj_HCZBreakableBar_ - Sonic 3 & Knuckles (Hydrocity Zone)