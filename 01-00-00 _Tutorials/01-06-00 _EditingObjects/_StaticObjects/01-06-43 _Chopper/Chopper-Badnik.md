| <- $2A: [SBZ Small Door](./SBZ-Small-Door) | [Object List](./Editing-Objects#object-pointers) | $2C: [Jaws Badnik](./Jaws-Badnik) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="2B_Chopper" src="https://github.com/user-attachments/assets/7e35ea31-9015-49fe-8b08-4de308baed44" />

The Chopper Badnik is an object in Sonic the Hedgehog, appearing in Green Hill Zone.

# Overview
Chopper leaps straight up into the air, usually from beneath [bridges](./GHZ-Bridge), snapping its jaws as it rises. It keeps snapping near the top of its fall, then shuts its mouth for the rest of the descent. Once it drops past its starting Y position, it snaps back into place and begins another jump.

Like ([almost]((./Bomb-Badnik))) all other badniks in the game, Buzz Bomber can be defeated with a single hit, creating an [explosion](./Item-Explosion), a [points graphic](./Points), and releasing an [animal](./Animals). With `EnemiesDropRings` enabled, the explosion releases a ring in place of the animal.

# Code
**File:** _[_incObj/2B Chopper.asm](../blob/S1F-StockDriver/_incObj/2B%20Chopper.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Longword <code>obAddr</code> pointer to the active routine.</li>
<li>Word-length <code>obPriority</code> pointer for the Priority Manager.</li>
<li>Word-length <code>obRespawnAddr</code> for the S3K Object Manager.</li>
<li>Dynamic collision hitbox with <code>obColHeight</code> and <code>obColWidth</code>.</li>
<li><b>ELECTIVE MOD:</b> <code>ChopperAnimationTweak</code> flips Chopper vertically at the top of its jump and raises its sprite priority from <code>priority4</code> to <code>priority2</code>, rendering it in front of the bridge. The next jump restores its original orientation and priority.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.

# Collision
| OST Property | Value |
| --- | --- |
| `obColType` | `colEnemy` (`$01`) |
| `obColHeight` | `$10` (16px above and below, 32px total) |
| `obColWidth` | `$0C` (12px on either side, 24px total) |

Because of its collision type, it is usually treated as a hazard, hurting Sonic on contact. However, if Sonic collides with it while in Ball form, or in an invincible state, it will be destroyed instead. Because `obColProp` is left as `$00`, it is destroyed with only a single hit. It has no special interactions with Sonic's elemental shields, though its projectiles can be deflected.

# Object RAM
Buzz Bomber uses (or reserves) **33** of its 64 allotted OST bytes.

### OST Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | `obRender` | `obAddr` | `obAddr` | `obAddr` | `obGfx` | `obGfx` | `obMap` | `obMap` | `obMap` | `obMap` | `obX` | `obX` | `obXSub` | `obXSub` | `obY` | `obY` |
| **1x** | `obYSub` | `obYSub` | ~ | ~ | `obVelY` | `obVelY` | `obRespawnAddr` | `obRespawnAddr` | `obPriority` | `obPriority` | ~ | ~ | `obFrame` | ~ | ~ | `obTimeFrame` |
| **2x** | `obColHeight` | `obColWidth` | ~ | `obDispWid` | ~ | ~ | ~ | ~ | ~ | ~ | `obColType` | `obColProp`* | ~ | ~ | ~ | ~ |
| **3x** | `obChop_StartY` | `obChop_StartY` | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ |

* (*) `obColProp` is reserved for the shared enemy collision handler. Crabmeat leaves it at `$00`, so one hit destroys it.

### Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obChop_StartY` | 2 | starting Y-axis position |

# Sprite Data
* **Art Tiles:** _[artnem/Enemy Chopper.nem](../blob/S1F-StockDriver/artnem/Enemy%20Chopper.nem)_ (32 tiles, Nemesis compressed)
* **VRAM Location:** `ArtTile_Chopper` (VRAM index `$43D`, palette line `0`)
* **Sprite Mappings:** `Map_Chop` _[_maps/Chopper.asm](../blob/S1F-StockDriver/_maps/Chopper.asm)_
* **Animations:** No animation script. Subroutines `Chop_Jump` and `Chop_Fall` use `obTimeFrame` to alternate between its two frames.

`PLC_GHZ` loads the full art set. See _[_inc/Pattern Load Cues - Levels.asm](../blob/S1F-StockDriver/_inc/Pattern%20Load%20Cues%20-%20Levels.asm)_ for reference.