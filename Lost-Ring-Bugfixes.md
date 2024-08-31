_(Original guides by redhotsonic)_  
Source: [SCHG Page](https://info.sonicretro.org/SCHG_How-to:Fix_Accidental_Deletion_of_Scattered_Rings)  
Original Commit: [28cd1e2](https://github.com/RetroKoH/S1Fixed/commit/28cd1e2517b2da7934e1c63196a44ae529b14301)

Lost Rings are an interesting mechanic. Get hit, and you lose all of your rings on hand, with a chance to recollect up to 32 of them. Be that as it may, there are many bugs and issues involving the lost ring object. This guide is going to attempt to fix a few of the bugs connected to this object and its mechanic.

# Part 1: Fix Accidental Deletion of Scattered Rings
In the lost rings code, there is a check to see if rings have reached the bottom of the level and if so, to delete themselves. It has this check because when rings reach to the bottom of the level, they delete themselves, so as not to spawn at the top of the level. This is a good thing, as we don't want rings looping, right? But there is an issue with levels that are y-wrapped enabled. In stock Sonic 1, there are two such levels: Labyrinth Zone Act 3, and Scrap Brain Zone Act 2, the former being more prevalent. If you edit these levels or add y-wrapping elsewhere, this bug becomes more prevalent, so let's fix it. Everything we need to do is going to be in __incObj/25 & 37 Rings.asm_, so let's go there and find the label **.chkdel**. It should look something like this:
```asm
	tst.b	(v_ani3_time).w
	beq.s	RLoss_Delete
	move.w	(v_limitbtm2).w,d0
	addi.w	#$E0,d0
	cmp.w	obY(a0),d0	; has object moved below level boundary?
	bcs.s	RLoss_Delete	; if yes, branch
	bra.w	DisplaySprite
```
Right after the second line: `beq.s RLoss_Delete`, we're going to make an addition:
```diff
	tst.b	(v_ani3_time).w
	beq.s	RLoss_Delete
+	cmpi.w	#$FF00,(v_limittop2).w	; is vertical wrapping enabled?
+	beq.w	DisplaySprite		; if so, branch
	move.w	(v_limitbtm2).w,d0
	addi.w	#$E0,d0
	cmp.w	obY(a0),d0		; has object moved below level boundary?
	bcs.s	RLoss_Delete		; if yes, branch
	bra.w	DisplaySprite
```
Basically, whenever rings fall to the bottom of the level, they delete themselves to prevent looping back to the top of the screen (like Sonic does on y-wrapped levels). But with levels with y-wrap enabled, the rings would still delete themselves when they reached those same co-ordinates. In levels such as Labyrinth Act 3, those rings would reach the co-ordinates and delete themselves, which we don't want, as there is no bottom to the level and you want your rings back! So, all we've done here is made it so that if y-wrap is enabled, we do not delete the rings if they've reached the bottom boundary coordinate. The rings will still delete themselves after a certain amount of time though, you do not need to worry about them being around forever if y-wrap is enabled.

**NOTE:** There is still an error with rings deleting themselves if they go over the top boundary (specifically, if that boundary is 0000, which it usually is) in non-wrapping levels. I am investigating a fix for this.

# Part 2: Fix Accidental Deletion of Scattered Rings