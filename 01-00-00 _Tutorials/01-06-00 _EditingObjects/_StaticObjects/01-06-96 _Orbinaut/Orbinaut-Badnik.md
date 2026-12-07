| <- $5F: [Bomb badnik](./Bomb-Badnik) | [Object List](./Editing-Objects#object-pointers) | $61: [LZ Blocks](./LZ-Blocks) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="60_Orbinaut" src="https://github.com/user-attachments/assets/60c300c1-eca1-461f-a025-e80f9e8248ff" />

The Orbinaut Badnik is an object in Sonic the Hedgehog, appearing in Labyrinth Zone, Star Light Zone, and Scrap Brain Zone Act 3.

# Overview
Orbinauts spawn up to four spikeballs, spaced a quarter-turn apart in a 16px-radius orbit. When the body moves, it drifts horizontally at 1/4px per frame. They come in two colors, and their behavior depends on their color. The blue/red variant waits until Sonic is within 160px horizontally and 80px vertically. It then fires each spikeball as it passes beneath the body. The shots travel at 2px per frame in the direction Orbinaut is facing. The body starts drifting after the last shot. The green/yellow variant keeps its spikeballs close in a defensive manner, simply moving forward.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/60 Orbinaut.asm](../blob/S1F-StockDriver/_incObj/60%20Orbinaut.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li>Spikeballs are allocated through an inline object-slot search.</li>
<li><b>ELECTIVE MOD:</b> <code>OrbinautAnimationTweak</code> reduces the horizontal detection range to 128px and shortens the delay before the angry frame with the supplied settings.</li>
<li><b>ELECTIVE MOD:</b> <code>SLZOrbinautBehaviourMod</code> makes subtype <code>$02</code> wait for Sonic. Once triggered, its spikeballs travel outward for 30 frames. Orbinaut then drifts with a 32px-radius orbit and double the rotation speed.</li>
</ul>
</details>

# Subtypes
The green/yellow variant only appears in Star Light Zone, while the blue/red variant appears in Labyrinth Zone, as well as Scrap Brain Zone Act 3. Color palettes aside, there is nothing preventing both variants from appearing in each other's zones.

| Subtype | Default behavior | Level placements |
| --- | --- | --- |
| `$00` | Waits in place, then fires its spikeballs when Sonic approaches. | Labyrinth Zone and Scrap Brain Zone Act 3 |
| `$02` | Starts drifting immediately with its spikeballs in orbit. | Star Light Zone |

# Collision
| OST Property | Orbinaut body | Spikeball |
| --- | --- | --- |
| `obColType` | `colEnemy` (`$01`) | `colHarmful` (`$03`) |
| `obColHeight` | `$08` (8px above and below, 16px total) | `$04` (4px above and below, 8px total) |
| `obColWidth` | `$08` (8px on either side, 16px total) | `$04` (4px on either side, 8px total) |

Because of its collision type, the Orbinaut's body is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. The spikeballs use hazard collision while orbiting and after launch. Both parts of this Badnik have no special interactions with Sonic's elemental shields.

# Object RAM
Across the body and spikeballs, Orbinaut uses (or reserves) **47** distinct OST offsets by default and **49** with `SLZOrbinautBehaviourMod` enabled.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub`+ | `obYSub`+ | `obVelX` | `obVelX` | `obVelY`+ | `obVelY`+ | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | ~ | ~ | `obFrame` | `obAnim` | `obAniFrame` | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | `obRoutine` | ~ | `obAngle`+ | ~ | `obSubtype` | ~ | `obColType` | `obColProp`* | ~ | ~ | `obOrb_OrbDist`@ | `obOrb_OrbTimer`@ |
| **3x** | ~ | ~ | ~ | ~ | ~ | ~ | `obOrb_Direction` | `obOrb_ObjCount` | `obOrb_ChildObjs` | `obOrb_ChildObjs` | `obOrb_ChildObjs` | `obOrb_ChildObjs` | ~ | ~ | `obOrb_Parent`+ | `obOrb_Parent`+ |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.
* (+) Used only by the spikeballs.
* (@) Used only when `SLZOrbinautBehaviourMod` is enabled.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$2A` | `obOrb_OrbDist` | 1 | distance of child orbs |
| `$2E` | `obOrb_OrbTimer` | 1 | frame timer for child orbs |
| `$36` | `obOrb_Direction` | 1 | direction orbs rotate: 1 = clockwise; -1 = anticlockwise |
| `$37` | `obOrb_ObjCount` | 1 | number of child objects |
| `$38` | `obOrb_ChildObjs` | 4 | object RAM indices of child objects (4 bytes - 1 byte per ball) |
| `$3E` | `obOrb_Parent` | 2 | address of parent object |

# Sprite Data

* **Art Tiles:** _[artnem/Enemy Orbinaut.nem](../blob/S1F-StockDriver/artnem/Enemy%20Orbinaut.nem)_ (31 tiles, Nemesis compressed)
* **Alternate SLZ Art Tiles:** _[artnem/Enemy Orbinaut (SLZ).nem](../blob/S1F-StockDriver/artnem/Enemy%20Orbinaut%20%28SLZ%29.nem)_ (31 tiles, Nemesis compressed)
* **Alternate SBZ3 Art Tiles:** _[artnem/Enemy SBZ3 Orbinaut.nem](../blob/S1F-StockDriver/artnem/Enemy%20SBZ3%20Orbinaut.nem)_ (31 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Orbinaut` (VRAM index `$40A`, base palette line `0` in Labyrinth and Scrap Brain Act 3, and `1` in Star Light)
* **Sprite Mappings:** `Map_Orb` _[_maps/Orbinaut.asm](../blob/S1F-StockDriver/_maps/Orbinaut.asm)_
* **Animations:** `Ani_Orb` _[_anim/Orbinaut.asm](../blob/S1F-StockDriver/_anim/Orbinaut.asm)_

`PLC_LZ` and `PLC_SLZ` load the standard art by default. With `SLZOrbinautBehaviourMod` enabled, `PLC_SLZ` loads the alternate Star Light art. With `NewSBZ3LevelArt` enabled, `PLC_SBZ3_2` loads the alternate Scrap Brain Act 3 art. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.