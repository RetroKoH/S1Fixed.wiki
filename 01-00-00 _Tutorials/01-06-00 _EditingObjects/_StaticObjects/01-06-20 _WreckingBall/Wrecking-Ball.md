| <- $13: [Fireball Maker](./Fireball-Maker) | [Object List](./Editing-Objects#object-pointers) | $15: [Swinging Platforms](./Swinging-Platforms) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_004" src="https://github.com/user-attachments/assets/cfd24ec7-4b31-47eb-9ce6-1f5ae6eb6956" />

The Wrecking Ball is an object in Sonic the Hedgehog, appearing in Green Hill Zone.

# Overview
The placement coordinates set the anchor position. The chain swings around that point using an oscillator. Links are spaced 16px apart, and the ball's center sits 8px beyond the last link.

# Code
**File:** _[_incObj/14 GHZ Swinging Ball.asm](../blob/S1F-StockDriver/_incObj/14%20GHZ%20Swinging%20Ball.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>The wrecking ball variant of <a href="./Swinging-Platforms">Swinging Platforms</a> has its own object ID, <code>$14</code>.</li>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>The object has been reworked to utilize sub-sprites for drawing the chain and anchor.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li>The ball's checkered frames follow the swing angle for a rotation effect.</li> 
</details>

# Subtypes
The low nibble of `obSubtype` selects the number of chain links.

**Note:** SonLVL's `Chainlinks` field accepts up to 13. Only use one to eight links for level placements. See _[GHZ/WreckingBall.cs](../blob/S1F-StockDriver/SonLVL%20INI%20Files/GHZ/WreckingBall.cs)_.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colHarmful` (`$03`) |
| `obColHeight` | `$14` (20px above and below, 40px total) |
| `obColWidth` | `$14` (20px on either side, 40px total) |

Because of its collision type, the Wrecking Ball can always hurt Sonic, even in ball form. The anchor and chain are visual parts with no collision whatsoever.

# Object RAM
The Wrecking Ball uses (or reserves) **32** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | ~ | ~ | `obY` | `obY` |
| **1x** | ~ | ~ | ~ | ~ | ~ | ~ | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | ~ | `obFrame` | ~ | ~ | ~ |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | ~ | ~ | ~ | ~ | `obSubtype` | ~ | `obColType` | ~ | ~ | ~ | ~ | ~ |
| **3x** | `obSwing_StartX` | `obSwing_StartX` | `obSwing_StartY` | `obSwing_StartY` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | `obSwing_Chain` | `obSwing_Chain` |

### Exclusive OSTs
These fields are shared with the Swinging Platforms object.

| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obSwing_StartX` | 2 | starting X-axis position |
| `$32` | `obSwing_StartY` | 2 | starting Y-axis position |
| `$3E` | `obSwing_Chain` | 2 | object RAM address of chain |

## Subsprite group
The chain uses up to **58** bytes in a separate 64-byte OST, set up and stored by the parent object.

For one to four links, the anchor is the group's main sprite. For five to eight links, the fifth link becomes the main sprite and the first child entry draws the anchor at the pivot. The renderer uses the main sprite's position for its screen bounds checks.

|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | ~ | ~ | `obY` | `obY` |
| **1x** | ~ | ~ | ~ | ~ | `mainspr_mapframe` | `mainspr_childsprites` | `mainspr_height` | `mainspr_width` | `sub2_x_pos` | `sub2_x_pos` | `sub2_y_pos` | `sub2_y_pos` | `sub3_x_pos` | `sub3_x_pos` | `sub3_y_pos` | `sub3_y_pos` |
| **2x** | `sub4_x_pos` | `sub4_x_pos` | `sub4_y_pos` | `sub4_y_pos` | `sub5_x_pos` | `sub5_x_pos` | `sub5_y_pos` | `sub5_y_pos` | `sub6_x_pos` | `sub6_x_pos` | `sub6_y_pos` | `sub6_y_pos` | `sub7_x_pos` | `sub7_x_pos` | `sub7_y_pos` | `sub7_y_pos` |
| **3x** | `sub8_x_pos` | `sub8_x_pos` | `sub8_y_pos` | `sub8_y_pos` | `sub9_x_pos` | `sub9_x_pos` | `sub9_y_pos` | `sub9_y_pos` | `sub2_mapframe` | `sub3_mapframe` | `sub4_mapframe` | `sub5_mapframe` | `sub6_mapframe` | `sub7_mapframe` | `sub8_mapframe` | `sub9_mapframe` |

# Sprite Data
This object's visual representation is an amalgamation of two different sprites: the Giant Ball, and the Swinging Platform (chain and anchor).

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