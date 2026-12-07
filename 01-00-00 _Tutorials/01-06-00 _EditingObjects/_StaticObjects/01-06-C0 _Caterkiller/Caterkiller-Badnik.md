| <- $73: [SBZ Trapdoor](./SBZ-Trapdoor) | [Object List](./Editing-Objects#object-pointers) | $79: [Lamppost](./Lamppost) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="78_Caterkiller" src="https://github.com/user-attachments/assets/85fcc06c-f23c-4bd4-bca7-ede33c04e2a8" />

The Caterkiller Badnik is an object in Sonic the Hedgehog, appearing in Marble Zone, as well as Scrap Brain Zone Acts 1 and 2. It can also appear in Spring Yard Zone, as its art is loaded into VRAM when playing this Zone.

# Overview
Caterkiller drops to the floor and creates three body segments, initially spaced 12px apart. It crawls by alternating between advancing its head and drawing its segments together. The head moves at 3/4px per frame during its advance. The head turns around when its floor check finds a rise greater than 8px or a drop of at least 12px. Each segment follows the floor adjustments and turns recorded by the piece directly ahead of it.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, it can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and spawning an [animal](./Animals) in the process (with `EnemiesDropRings` enabled, a ring is spawned instead).

# Code
**File:** _[_incObj/78 Caterkiller.asm](../blob/S1F-StockDriver/_incObj/78%20Caterkiller.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li>Body segments are allocated through an inline object-slot search.</li>
<li><b><a href="./Caterkiller-Collision-Fix">BUGFIX</a>:</b> Its hitbox collision has been fixed, allowing Sonic to roll into its head safely.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Head | Body segments |
| --- | --- | --- |
| `obColType` | `colEnemy` (`$01`) | `colCaterkiller` (`$06`) |
| `obColHeight` | `$08` (8px above and below, 16px total) | `$08` (8px above and below, 16px total) |
| `obColWidth` | `$08` (8px on either side, 16px total) | `$08` (8px on either side, 16px total) |

Because of its collision type, the Caterkiller's head is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. During a grounded roll into Caterkiller's face, the body handler skips damage and breakup, preventing unfair damage being taken.

The body parts use a special collision handler, in which contact can hurt Sonic, and causes Caterkiller to break apart into bouncing pieces. The head retains its original `colEnemy` collision type after this happens, meaning that Sonic can still defeat the Badnik after it breaks apart.

Both parts of this Badnik have no special interactions with Sonic's elemental shields.

# Object RAM
Across the head and body, Caterkiller uses (or reserves) up to **59** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | `obVelX` | `obVelX` | `obVelY` / `obCat_Inertia` | `obVelY` / `obCat_Inertia` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | `obHeight` | `obWidth` | `obFrame` | ~ | ~ | ~ |
| **2x** | `obColHeight` | `obColWidth` | `obStatus` | `obDispWid` | `obRoutine` | `ob2ndRout` | `obAngle` | ~ | ~ | `obCat_WaitTime` | `obColType` | `obColProp`* | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` |
| **3x** | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_FloorMap` | `obCat_SegmentPos` | `obCat_Mode` | `obCat_Parent` | `obCat_Parent` |

* (*) `obColProp` is reserved due to its collision type, but is left as `$00` and is never used.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$14` | `obCat_Inertia` | 2 | formerly obInertia. Needed to change after shifting SSTs for the Priority Manager. |
| `$29` | `obCat_WaitTime` | 1 | time to wait between actions |
| `$2C` | `obCat_FloorMap` | 16 | height map of floor beneath caterkiller (16 bytes) |
| `$3C` | `obCat_SegmentPos` | 1 | segment position - starts as 0/4/8/$A, increments as it moves |
| `$3D` | `obCat_Mode` | 1 | bit 4 (+$10) = mouth is open/segment moving up; bit 7 (+$80) = update animation |
| `$3E` | `obCat_Parent` | 2 | address of OST of parent object (4 bytes - high byte is obCat_segment_pos) |

**Note:** `VelY` and `Inertia` share `$14–$15` in different movement phases. `FloorMap` is the 16-byte height history used by following body segments.

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Caterkiller.nem](../blob/S1F-StockDriver/artnem/Enemy%20Caterkiller.nem)_ (16 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Caterkiller` (VRAM index `$445`, palette line `1`)
* **Sprite Mappings:** `Map_Cat` _[_maps/Caterkiller.asm](../blob/S1F-StockDriver/_maps/Caterkiller.asm)_
* **Animations:** `Ani_Cat` _[_anim/Caterkiller.asm](../blob/S1F-StockDriver/_anim/Caterkiller.asm)_ (This is a custom frame table indexed by `obAngle`. The head and middle body segment read it directly)

`PLC_MZ` and `PLC_SBZ2` load the art for Marble and Scrap Brain Zone. `PLC_SYZ2` also loads it for Caterkiller's Debug Mode entry in Spring Yard Zone. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.