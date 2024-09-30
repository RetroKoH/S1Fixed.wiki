Objects in Sonic 1 are pretty straight-forward to modify once you get the hang of ASM editing. In stock Sonic 1, Object RAM starts at $FFFFD000, and each object consists of $40 (64) bytes of RAM. This guide will introduce you to the basics of where to find objects, and how to understand the basics of how they work.

# Object Pointers
A file containing a list of pointers to every single object in the game can be found in __inc/Object Pointers.asm_. Each object is tied to a single-byte index number ranging from 00-FF (though only $8C indices are used in stock Sonic 1). If you are editing the base game, it's important to note that the following object ID values are either unused, point to objects that can be removed, or point to objects that go unused in the final game.  
| Index Number  | Notes |
| ------------- | ------------- |
| 02 | Unused (Used for Tails in later games)  |
| 03 | Unused (Used for the Collision Swapper in later games, and in One Two-Eight)  |
| 04 | Unused |
| 04 | Unused |
| 04 | Unused |
| 04 | Unused |
| 10 | Unused (Used in the prototype for animation testing. Only an `rts` in the final. |
| 19 | Unused (Used in the prototype for the GHZ Checkered Ball. Only an `rts` in the final. |
| 1D | "Magic Switch" (Unused in the final game) |
| 21 | HUD (If using the HUD Manager, you can remove this) |
| 24 | Buzz Bomber Missile Explosion (Unused in the final game) |
| 25 | Rings (If you are using a Rings Manager and plan to remove Debug Mode, this object is not needed) |
| 29 | Points (If you want to free VRAM or even remove score, you can replace this object) |
| 3F | Boss/Bomb Explosion (This could be a subtype of the standard explosion if you need an object index) |
| 45 | Sideways Stomper (Unused in the final game) |
| 4A | Special Stage Entry Effect (Unused in the final game) |
| 4F | Unused (Used in the prototype for the Splats badnik. Only an `rts` in the final. |
| 7C | Giant Ring Flash (This could be integrated into the Giant Ring object (Obj4B) if you need an object index) |

There may be others. I'll update this list as I go on.

# Object Status Table (Object RAM)
Guide coming soon

# Porting Objects to/from S1Fixed
There are a few things to make note of when porting objects to/from S1Fixed, and other engines, especially those built off of Sonic 2 or Sonic 3:
* S1Fixed uses Sonic 2 format sprites (as of the time of writing). Adjustments to certain object mechanics such as crumbling ledges, as well as object sprite mappings, will need to be adjusted accordingly.
* Aspects like Solidity only account for one player character, as opposed to two, like in Sonic 2 or Sonic 3K.
* Objects use a single byte ID instead of an address. Certain aspects like subtypes and routine handling will be different in this engine compared to Sonic 3K.