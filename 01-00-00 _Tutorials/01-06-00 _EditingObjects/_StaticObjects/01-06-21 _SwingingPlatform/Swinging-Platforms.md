| <- $14: [Wrecking Ball](./Wrecking-Ball) | [Object List](./Editing-Objects#object-pointers) | $16: [LZ Harpoon](./LZ-Harpoon) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="S1Fixed_004" src="https://github.com/user-attachments/assets/cfd24ec7-4b31-47eb-9ce6-1f5ae6eb6956" />

The Swinging Platform is an object in Sonic the Hedgehog, appearing in Green Hill, Marble, Star Light, and Scrap Brain Zone. It takes different forms in each of these zones, but one thing is consistent across all iterations: It has an anchor, a chain, and an object at the end to interact with.
* **GHZ** - This version has the standard platform at the end of the chain. A hidden wrecking ball subtype of this version has been split off into [its own object](./Wrecking-Ball).
* **MZ** - This version is nearly identical to the Green Hill version, but it is purple instead of orange.
* **SLZ** - This version has a giant spiked platform at the end of the chain. The top part can be landed on safely, but the bottom part is harmful.
* **SBZ** - This version is not a platform at all. Instead, it is purely a swinging spikeball on a chain.

# Code
**File:** _[_incObj/15 Swinging Platforms.asm](../blob/S1F-StockDriver/_incObj/15%20Swinging%20Platforms.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-Length obRespawnAddr added due to the S3K Object Manager.</li>
<li>The object has been reworked to utilize sub-sprites.</li>
</details>

# Subtypes
This object's subtype follows the following bit format: `%00000LLL`.
* 0LLL - Number of chain links (0-7).

# Solidity
* **Type:** Top-Solid

The width for this object is dependent on its zone's variant.
* **GHZ/MZ:** 24px
* **SLZ:** 32px  

**Note:** The Scrap Brain variant is not a platform, and thus does not have solidity.

# Collision
### SLZ Platform
* **Height:** 8px (Doesn't cover the object's full height)
* **Width:** 32px
* **Collision Type:** Harmful  
Collision with this object's hitbox will trigger Sonic's Hurt routine.

### SBZ Swinging Spikeball
* **Height:** 16px
* **Width:** 16px
* **Collision Type:** Harmful  
Collision with this object's hitbox will trigger Sonic's Hurt routine.

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | ~ | ~ | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColHeight | ColWidth | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ColType | ~ | ~ | ~ | ~ | ~ |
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

# Later Game Equivalents
* ???