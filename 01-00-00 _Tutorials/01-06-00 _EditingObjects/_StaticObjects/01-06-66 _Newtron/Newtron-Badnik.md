| <- $41: [Springs](./Springs) | [Object List](./Editing-Objects#object-pointers) | $43: [Roller badnik](./Roller-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="42_Newtron" src="https://github.com/user-attachments/assets/223f8d02-6bbd-493b-905f-e1b2d60a864f" />

The Newtron Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone.

# Overview

Newtrons come in two colors, and their behavior depends on their color. Both variants start hidden and begin appearing when Sonic is less than 128px away horizontally. Blue Newtron drops to the floor and flies along it at 2px per frame. When it reaches a ledge or a step it cannot follow, it continues horizontally at the same height. Green Newtron stays in place, fires a single [missile](./Buzz-Bomber-Missile) horizontally, then disappears. In a quirk (or bug?), the Green Newtron never reappears after disappearing, whereas the Blue Newtron can reappear later if it hasn't been destroyed.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/42 Newtron.asm](../blob/S1F-StockDriver/_incObj/42%20Newtron.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li><b>ELECTIVE MOD:</b> <code>GreenNewtronReappears</code> allows Green Newtrons to appear again once unloaded and reloaded. Disabling the mod reverts them to their normal behavior: disappearing permanently (or until the level reloads).</li>
</ul>
</details>

# Subtypes
Any nonzero subtype results in a Green Newtron being spawned. Otherwise, the Newtron will be blue. Both variants appear in all three acts of Green Hill Zone.

# Collision
| OST Property | Blue Newtron | Green Newtron |
| --- | --- | --- |
| `obColType` | `colEnemy` (`$01`) | `colEnemy` (`$01`) |
| `obColHeight` | `$08` (8px above and below, 16px total) | `$10` (16px above and below, 32px total) |
| `obColWidth` | `$14` (20px on either side, 40px total) | `$14` (20px on either side, 40px total) |

Blue Newtron gains its hitbox when it lands. Green Newtron gains its hitbox on mapping frame `$01` and clears it when it hides.

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields.

# Object RAM
Newtron uses (or reserves) **42** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | `obRoutine` | `ob2ndRout` | ~ | ~ | `obSubtype` | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | ~ | ~ | `obNewt_FireFlag` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$32` | `obNewt_FireFlag` | 1 | set to 1 after Newtron fires a missile |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Newtron.nem](../blob/S1F-StockDriver/artnem/Enemy%20Newtron.nem)_ (85 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Newtron` (VRAM index `$488`, palette line `0` for Blue Newtron and `1` for Green Newtron)
* **Sprite Mappings:** `Map_Newt` _[_maps/Newtron.asm](../blob/S1F-StockDriver/_maps/Newtron.asm)_ (11 frames, including blank frame `$0A`)
* **Animations:** `Ani_Newt` _[_anim/Newtron.asm](../blob/S1F-StockDriver/_anim/Newtron.asm)_

`PLC_GHZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.