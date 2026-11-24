| <- $30: [MZ Green Glass Blocks](./MZ-Green-Glass-Blocks) | [Object List](./Editing-Objects#object-pointers) | $32: [Button](./Button) -> |
| :--- | :---: | ---: |

<img width="320" height="240" alt="31_ChainStomp" src="https://github.com/user-attachments/assets/cb135f3c-3b7e-4e1a-809e-8adda00ef184" />

The Chained Stomper is an object in Sonic the Hedgehog, appearing in the lower areas of Marble Zone. They come in two varieties: one sporting a long metal base, with spikes underneath, and the other being small and dense. Both serve as platforms, but both can also crush you from above or below, if you aren't careful. The spikes on the longer variant are not, in fact, solid, but the base can still crush you if it is low enough.

Almost all chained stompers slowly rise to the ceiling before dropping suddently, but there is one special type of chained stomper that only appears in Marble Act 1. This one stays completely still until a connected [button switch](./Button) is hit, which causes it to rise up. Depressing the switch causes it to immediately drop back down, so navigating the obstacle requires use of an accompanying pushable block.

# Code
**File:** _[_incObj/31 Chained Stompers.asm](../blob/S1F-StockDriver/_incObj/31%20Chained%20Stompers.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
</ul>
</details>

# Subtypes
This object has subtypes.

# Solidity
* **Type:** Full  

The solidity for this object is dependent on its subtype.

### Wide Spiked Stomper
* **Width:** 67px
* **Height (jumping):** 12px
* **Height (walking):** 13px

### Smaller Stomper
* **Width:** 27px
* **Height (jumping):** 12px
* **Height (walking):** 13px

# Object Status Table
|    | x0 | x1 | x2 | x3 | x4 | x5 | x6 | x7 | x8 | x9 | xA | xB | xC | xD | xE | xF |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **0x** | Render | Addr | Addr | Addr | Gfx | Gfx | Map | Map | Map | Map | XPos | XPos | XPos | XPos | YPos | YPos |
| **1x** | YPos | YPos | ~ | ~ | VelY | VelY | RespawnAddr | RespawnAddr | Priority | Priority | Height | ~ | Frame | ~ | ~ | ~ |
| **2x** | ColType | ~ | Status | DispWid | Routine | ~ | ~ | ~ | Subtype | ~ | ~ | ~ | ~ | ~ | ~ | ~ |
| **3x** | StartY | StartY | ChainLength | ChainLength | ChainMax | ChainMax | RiseFlag | RiseFlag | DelayTime | DelayTime | SwitchID | ~ | ~ | ~ | Parent | Parent |

## Exclusive OSTs
| Offset | Symbol | Bytes | Purpose |
| -- | -- | --: | -- |
| `$30` | `obCStom_StartY` | 2 | starting Y-axis position |
| `$32` | `obCStom_ChainLength` | 2 | current chain length |
| `$34` | `obCStom_ChainMax` | 2 | maximum chain length |
| `$36` | `obCStom_RiseFlag` | 2 | 0 = falling; 1 = rising |
| `$38` | `obCStom_DelayTime` | 2 | time delay between fully extended and rising again |
| `$3A` | `obCStom_SwitchID` | 1 | switch number for the current stomper |
| `$3E` | `obCStom_Parent` | 2 | RAM address of parent object |