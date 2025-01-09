_(Compiled and Written by RetroKoH and DeltaW; Original guides by authors of the SCHG Guide)_  
Source: [SCHG Guide](https://info.sonicretro.org/SCHG_How-to:Add_Spin_Dash_to_Sonic_1/Part_1)  
Commits: [0bfcd68](../commit/0bfcd688c43bf4e0b30e6f607e9072b457a93686)  
This mod can be toggled in S1Fixed by setting **SpinDashEnabled** to 0 or 1.

# Introduction
Adding the Spindash to Sonic 1 is no trivial feat, provided you want all of the included features involved. This guide is based on the multi-part guide found on Sonic Retro, that one made possible thanks to the references, guides, and information found across all corners of the Sonic hacking community. I've done my best to compile all of the necessary steps into this guide. It's more intensive that you might imagine at first glance, and it's highly recommended that you backup everything before starting, or work on this through a repository (GitHub). Mercury also deserves a massive thank you for putting it all together in ReadySonic, making this a far easier feat than it otherwise would've been. The guide assumes that you are using a clean version of the Sonic 1 disassembly using the AS assembler, though it is definitely possible to do this with an asm68k assembler as well. With that, let's get started.

# New Equates
First things first, we need some new RAM equates for the spindash. Open **Constants.asm** and find Sonic's OST equates. You can simply search for `stick_to_convex` and add these right underneath it:
```diff
; Object variables used by Sonic
flashtime:		equ $30	; time between flashes after getting hit
invtime:		equ $32	; time left for invincibility
shoetime:		equ $34	; time left for speed shoes
stick_to_convex:	equ $38
+spindash_flag:		equ $39	; spin dash flag
+spindash_counter:	equ $3A	; spin dash counter (2 bytes)
standonobject:		equ $3D	; object Sonic stands on
```
The spindash counter will actually overlap with the two bytes used in **Sonic_ResetLevel** found in __incObj/Sonic (Part 2).asm_. This is perfectly fine. Now, let's move over to _Variables.asm_ and find a free object slot in the reserved object space. If we search for **v_shieldobj**, we can find 2 free slots. Let's use one of them like so:
```diff
v_gameovertext1	= v_objspace+object_size*2	; object variable space for the "GAME"/"TIME" in "GAME OVER"/"TIME OVER" text ($40 bytes)
v_gameovertext2	= v_objspace+object_size*3	; object variable space for the "OVER" in "GAME OVER"/"TIME OVER" text ($40 bytes)
+v_spindust	= v_objspace+object_size*4	; object variable space for the spin dash dust ($40 bytes)

v_shieldobj	= v_objspace+object_size*6	; object variable space for the shield ($40 bytes)
v_starsobj1	= v_objspace+object_size*8	; object variable space for the invincibility stars #1 ($40 bytes)
```
With that, let's add the code!

# Adding the Spin Dash Code
We'll be importing the code directly from Sonic 2.