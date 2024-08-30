_(Original guide by RetroKoH)_  
Source: See commits  
Original Commit: [9faa731](https://github.com/RetroKoH/S1Fixed/commit/9faa731bcf25595d343835443c56f61afda45630)  

All 3 classic Sonic games make use of a Heads-Up Display (HUD) in order to inform the player of their Score, Time Elapsed, Ring Count, and Lives Count, all in real time, but did you know that Sonic 1 does this in a different manner than Sonic 2 or Sonic 3K? Sonic 1 uses a dedicated object to set up and manage the HUD, which occupies a slot in object RAM that could be used for something else, if we wanted/needed. It also takes up an object ID, which you probably don't want if you plan on adding many new objects to the game. First, we are going to remove the HUD object, then we will set up a new HUD builder function that will run in the game's sprite builder.

# Part 1: Removing the HUD Object
The file for the HUD object is located at __incObj/21 HUD.asm_. We can simply delete this file, then we need to remove the include directive that tells the assembler to include the file. Open _sonic.asm_, search for, and remove this line:
```asm
	include	"_incObj/21 HUD.asm"
```

Deleting the file also deletes the pointer to object $21, which means we now need to edit the object pointer table. Go to __inc/Object Pointers.asm_. You should see this array of pointers:
```asm
; ---------------------------------------------------------------------------
; Object pointers
; ---------------------------------------------------------------------------
ptr_SonicPlayer:		dc.l SonicPlayer	; $01
ptr_Obj02:			dc.l NullObject
ptr_PathSwapper:		dc.l PathSwapper
ptr_Obj04:			dc.l NullObject
ptr_Obj05:			dc.l NullObject
ptr_Obj06:			dc.l NullObject
ptr_Obj07:			dc.l NullObject
ptr_Splash:			dc.l Splash		; $08
; ...
```
You'll see that every pointer on the left points to the address of object code on the right. We need to find **ptr_HUD**. Ah, here it is... Let's replace it like so:
```diff
-ptr_HUD:			dc.l HUD
+ptr_Obj21:			dc.l NullObject
```
Now we need to change the ID constant, because we renamed the pointer. Scroll to the bottom of the file and find this line. We are going to alter it slightly:
```diff
-id_HUD:			equ ((ptr_HUD-Obj_Index)/4)+1
+id_Obj21:			equ ((id_Obj21-Obj_Index)/4)+1
```

Finally, we need to remove the instructions that loaded the old HUD object into object RAM. In _sonic.asm_, go to **Level_SkipTtlCard**, and find `move.b	#id_SonicPlayer,(v_player).w`. This loads Sonic into the game. After that instruction, you'll see three more lines. We can remove these:
```diff
	tst.w	(f_demo).w
	bmi.s	Level_ChkDebug
	move.b	#id_HUD,(v_hud).w ; load HUD object
```

# Part 2: Adding a HUD Builder
Now that the object is gone, we don't have a HUD. Let's fix that. Here is the HUD Builder. Take this and save it in __inc/BuildHUD.asm_:
```asm
; ---------------------------------------------------------------------------
; Subroutine to draw the HUD
; ---------------------------------------------------------------------------

; ||||||||||||||| S U B R O U T I N E |||||||||||||||||||||||||||||||||||||||

; loc_17178:
BuildHUD:
		moveq	#0,d1
		tst.w	(v_rings).w
		beq.s	.norings				; blink ring counter if 0
		cmpi.b	#id_Special,(v_gamemode).w		; is this the Special Stage?
		beq.s	.goahead				; if yes, branch ahead
		btst	#3,(v_framebyte).w
		bne.s	.skip					; only blink on certain frames
		cmpi.b	#9,(v_timemin).w			; have 9 minutes elapsed?
		bne.s	.skip					; if not, branch
		addq.w	#2,d1					; set mapping frame time counter blink
.skip:
		bra.s	.goahead
.norings:
		moveq	#0,d1
		btst	#3,(v_framebyte).w
		bne.s	.skip					; only blink on certain frames
		addq.w	#1,d1					; set mapping frame for ring count blink

		cmpi.b	#9,(v_timemin).w			; have 9 minutes elapsed?
		bne.s	.skip					; if not, branch
		addq.w	#2,d1					; set mapping frame for double blink
.goahead:
		move.w	#128+16,d3				; set X pos
		move.w	#128+136,d2				; set Y pos
		lea	(Map_HUD).l,a1
		movea.w	#make_art_tile(ArtTile_HUD,0,0),a3	; set art tile and flags

		add.w	d1,d1
		adda.w	(a1,d1.w),a1				; load frame
		move.b	(a1)+,d1				; load # of pieces in frame
		subq.w	#1,d1
		bmi.s	.end
		bsr.w	BuildSpr_Normal				; draw frame
.end:
		rts
; End of function BuildHUD
```
It's fairly similar to what the old HUD object did. You'll notice that all this does is draw the HUD itself. None of the actual updating is handled here, nor was it handled by the object itself. That makes our work a lot easier! Now, we need to do a few more things to get this up and running. First and foremost is including the file into the project. I decided the best place to put this was underneath the BuildSprites function. So, search for this line:
```diff
+	include	"_inc/BuildHUD.asm"
	include	"_incObj/sub ChkObjectVisible.asm"
```
As you can see, we are going to place **BuildHUD** right above it. Now, to actually call the HUD builder. We're going to call it in the beginning of **BuildSprites**. You can find **BuildSprites** in _sonic.asm_ in the standard Sonic 1 disassembly. We're gonna modify it at the start to call the HUD builder:
```diff
BuildSprites:
	lea	(v_spritetablebuffer).w,a2	; set address for sprite table
	moveq	#0,d5
+	tst.b	(f_levelstarted).w		; new engine flag
+	beq.s	.noHUD
+	bsr.w	BuildHUD					

+.noHUD:
	lea	(v_spritequeue).w,a4
	moveq	#7,d7
```
Notice the first line we added, this is a new engine flag. What's the purpose of this? This flag is set when the level starts (hence the name) and, when set, allows the HUD to be rendered on-screen. If you are also running the S2/3K Rings Manager, this flag will also allow the rings to be drawn as well. This is important, because without this flag, rings and the HUD can be drawn at times when we don't want it to be. Now we need to have the flag set and cleared where necessary, and we're all done!

# Part 3: Setting the Level Start flag
