_(Based on a Sonic 2 guide by redhotsonic)_  
_(Adapted to Sonic 1 by RetroKoH)_
Source: [Sonic 2 SCHG Page](https://info.sonicretro.org/SCHG_How-to:Fix_Speed_Bugs_in_Sonic_2)  
Commit: [cda63d2](https://github.com/RetroKoH/S1Fixed/commit/cda63d2cc63de6ab00ed95031021c5142f0bfe3f)

In Sonic 1 and Sonic 2, there are multiple speed issue bugs with Sonic. It's uncommon, but not exactly rare, that Sonic's top speed, acceleration and deceleration can be set incorrectly. This can become even more apparent if you backport Super Sonic to Sonic 1. With the potential for hacks with speed shoes placed underwater and in various other places in their layouts, these bugs can happen more often. Such issues include, but are not limited to:
* If you get speed shoes, then go underwater, speed shoes' speed is lost. Even if you get back out of the water, Sonic's speed is normal.
* If underwater and you get speed shoes, Sonic's "out-of-water" speed shoes speeds apply, making you go way too fast underwater. Getting out of water and then going back in results in the speed shoes speeds being lost, even with speed shoes still applied.
* If underwater and you get speed shoes, bug above applies; but if you never leave the water, once speed shoes wear off, Sonic's normal speed applies, even though you're still underwater, making you still too fast.
* If underwater and then you transform into Super Sonic, Super Sonic's "out-of-water" speed applies, making you way too fast.
* If you have speed shoes and then you transform into Super Sonic, Super Sonic's speed applies, making you lose speed shoes speed, making you that bit slower than you should be.
* If underwater when you have speed shoes and then you transform into Super Sonic, Super Sonic's "out-of-water" speed applies, and you lose your speed shoes speed.
* If underwater when you have speed shoes and you're Super Sonic and you transform back to normal Sonic, normal Sonic's "underwater" speed applies, making you lose your speed shoes.

A lot, eh? There are even more issues if you port Super Sonic into Sonic 1 as well! The main issue with Sonic 1 is that the game never checks to see if you have the speed shoes applied or not. Or when obtaining the speed shoes, it's not checking if underwater, etc, etc. The game would have to do a few checks to get it right and Sonic Team may not have had time to implement those checks as it wasn't particularly important. But we're going to fix these ourselves, and it's much easier than you think.

# Part 1: Create a new speeds table
First, we need to make some new speed settings. Here is a table of speed settings we can use. The speeds are those used in Sonic 1 and Sonic 2.
```asm
; ===========================================================================
; ----------------------------------------------------------------------------
; Speed Settings Array

; This array defines what speeds the character should be set to
; ----------------------------------------------------------------------------
;		top_speed	acceleration	deceleration	; #	; Comment
Speedsettings:
	dc.w	$600,		$C,		$80		; $00	; Normal
	dc.w	$C00,		$18,		$80		; $08	; Normal Speedshoes
	dc.w	$300,		$6,		$40		; $16	; Normal Underwater
	dc.w	$600,		$C,		$40		; $24	; Normal Underwater Speedshoes

	dc.w	$A00,		$30,		$100		; $32	; Super
	dc.w	$C00,		$30,		$100		; $40	; Super Speedshoes
	dc.w	$500,		$18,		$80		; $48	; Super Underwater
	dc.w	$A00,		$30,		$80		; $56	; Super Underwater Speedshoes
; ===========================================================================
```
The bottom four rows don't need to be included unless you want to add Super Sonic to your hack. You CAN include them even if you haven't gotten around to adding Super Sonic just yet. It won't hurt anything by doing so. Also, S1Fixed has an additional byte at the start of its Speed Table, though this isn't required. I had a plan to do something with this, and might end up just removing it outright.

# Part 2: Creating a new subroutine to apply the speeds
S1Fixed has this table located at __incObj/sub ApplySpeedSettings.asm_. We can include our new subroutine in this same file. Here's the subroutine we will use:
```asm
; ===========================================================================
; ---------------------------------------------------------------------------
; Subroutine to collect the right speed setting for a character
; a0 must be character
; a1 will be the result and have the correct speed settings
; a2 is characters' speed
; ---------------------------------------------------------------------------

; ||||||||||||||| S U B R O U T I N E |||||||||||||||||||||||||||||||||||||||

ApplySpeedSettings:
	moveq	#0,d0				; Quickly clear d0
	tst.w	obShoes(a0)			; Does character have speedshoes?
	beq.s	.noshoes			; If not, branch
	addq.b	#6,d0				; Quickly add 6 to d0

.noshoes:
	btst	#staWater,obStatus(a0)		; Is the character underwater?
	beq.s	.nowater			; If not, branch
	addi.b	#12,d0				; Add 12 to d0

.nowater:
	btst	#sta2ndSuper,obStatus2nd(a0)	; Is the character Super?
	beq.s	.nosuper			; If not, branch
	addi.b	#24,d0				; Add 24 to d0

.nosuper:
	lea	Speedsettings(pc,d0.w),a1	; Load correct speed settings into a1
	move.l	(a1)+,(a2)+			; Set character's new top speed and acceleration
	move.w	(a1),(a2)			; Set character's deceleration
	rts					; Finish subroutine
; ===========================================================================
```
**NOTE:** The three lines under `.nowater:` can be omitted if you are not using Super Sonic.

# Part 3: Replacing Code
Now we have our new code, we need to make some jumps to it. This part of the guide coming soon...