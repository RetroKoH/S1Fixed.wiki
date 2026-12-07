| <- $13: [Fireball Maker](./Fireball-Maker) | [Object List](./Editing-Objects#object-pointers) | $15: [Swinging Platforms](./Swinging-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_004" src="https://github.com/user-attachments/assets/cfd24ec7-4b31-47eb-9ce6-1f5ae6eb6956" />

The Wrecking Ball is an object in Sonic the Hedgehog, appearing in Green Hill Zone. It has an anchor, a chain, and an ball that hurts Sonic if collided with.

# Code
**File:** _[_incObj/14 GHZ Swinging Ball.asm](../blob/S1F-StockDriver/_incObj/14%20GHZ%20Swinging%20Ball.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>This was formerly a subtype of the [Swinging Platforms](./Swinging-Platforms) object, and has since been split off into its own object index.</li>
<li>The object has been reworked to utilize sub-sprites.</li>
<li>New ball rotation mechanic implemented.</li> 
</details>

# Subtypes
This object's subtype follows the following bit format: `%00000LLL`.
* 0LLL - Number of chain links (0-7, will be expanded to 15).

# Collision
* **Height:** 20px
* **Width:** 20px
* **Collision Type:** Harmful  
Collision with this object's hitbox will trigger Sonic's Hurt routine.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColHeight | ColWidth | ~ | DispWid | ~ | ~ | ~ | ~ | Subtype | ~ | ColType | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartX | StartX | StartY | StartY | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | Chain | Chain |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSwing_StartX` | 2 | starting X-axis position |
| `$32` | `obSwing_StartY` | 2 | starting Y-axis position |
| `$3E` | `obSwing_Chain` | 2 | object RAM address of chain |

## Subsprite group

The parent object stores an address for a separate object with this layout. This table shows the eight available subsprite entries; the object chooses how many it uses.

|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | MainFrame | ChildCount | MainHeight | MainWidth | Sub2X | Sub2X | Sub2Y | Sub2Y | Sub3X | Sub3X | Sub3Y | Sub3Y |
| **2x** | Sub4X | Sub4X | Sub4Y | Sub4Y | Sub5X | Sub5X | Sub5Y | Sub5Y | Sub6X | Sub6X | Sub6Y | Sub6Y | Sub7X | Sub7X | Sub7Y | Sub7Y |
| **3x** | Sub8X | Sub8X | Sub8Y | Sub8Y | Sub9X | Sub9X | Sub9Y | Sub9Y | Sub2Frame | Sub3Frame | Sub4Frame | Sub5Frame | Sub6Frame | Sub7Frame | Sub8Frame | Sub9Frame |

# Sprite Data
...

# Sprite Data

## Ball
* **Art Tiles (Ball):** _[artnem/GHZ Giant Ball.nem](../blob/S1F-StockDriver/artnem/GHZ%20Giant%20Ball.nem)_ (38 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_GHZ_Giant_Ball` (VRAM index `$462`, palette line `2`)
* **Sprite Mappings:** `Map_GBall` _[_maps/GHZ Ball.asm](../blob/S1F-StockDriver/_maps/GHZ%20Ball.asm)_

## Chain
* **Art Tiles (Chain):** _[artnem/GHZ Swinging Platform.nem](../blob/S1F-StockDriver/artnem/GHZ%20Swinging%20Platform.nem)_ (14 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_GHZ_MZ_Swing` (VRAM index `$39C`, palette line `1` for chains, `2` for anchor)
* **Sprite Mappings:** `Map_Swing_GHZ` _[_maps/Swinging Platforms (GHZ).asm](../blob/S1F-StockDriver/_maps/Swinging%20Platforms%20%28GHZ%29.asm)_

**Note:** This object has no animation script. The ball alternates each update between shiny frame `$00` and one of checkered frames `$01`–`$03`, selected through `GBall_Angles`.

`PLC_GHZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.