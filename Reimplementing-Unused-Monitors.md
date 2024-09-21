_(Original guides, sources, and commits noted in each section)_  

There are three monitor types that go unused throughout the entirety of Sonic 1 (4 if you count the static monitor). They are the Eggman, 'S', and Goggles monitors. The exact intended use of these monitors at the time of development is unknown, but based on later entries in the series, we can come to some conclusion as to how they may have been used, as well as how to best use them if reimplemented into Sonic 1.

# Eggman Monitor
Commit: [eb67773](https://github.com/RetroKoH/S1Fixed/commit/eb6777347a513751181f203c488db785bc895ede)  
Seeing as how this monitor damages Sonic in the Taxman remakes, as well as in the original Sonic 2's 2P Mode, and throughout Sonic 3K, it makes sense to implement that functionality here too. Here is what the code for the Eggman monitor looks like in stock Sonic 1:
```asm
Pow_Checks:
	addq.b	#2,obRoutine(a0)
	move.w	#29,obTimeFrame(a0) ; display icon for half a second

Pow_ChkEggman:
	move.b	obAnim(a0),d0
	cmpi.b	#1,d0	; does monitor contain Eggman?
	bne.s	Pow_ChkSonic
	rts	; does nothing
```
As you can see, if the monitor sports an Eggman monitor, we get stopped by an `rts` instruction, which exits the code and renders the monitor icon useless. Obviously we will replace it with code that will hurt Sonic. We have two options.
## Option 1: Call HurtSonic Check
_(Nineko)_  
The first is to call the standard HurtSonic routine. To do that, we must reassign the first two address registers and call a check to see if Sonic should be hurt.
```diff
Pow_Checks:
	addq.b	#2,obRoutine(a0)
	move.w	#29,obTimeFrame(a0) ; display icon for half a second

Pow_ChkEggman:
	move.b	obAnim(a0),d0
	cmpi.b	#1,d0	; does monitor contain Eggman?
	bne.s	Pow_ChkSonic
+	move.l	a0,a1	; move a0 to a1, because Touch_ChkHurt wants the damaging object to be in a1
+	move.l	a0,-(sp) ; push a0 on the stack, and decrement stack pointer
+	lea	(v_player).w,a0		; put Sonic's ram address in a0, because Touch_ChkHurt wants the damaged object to be in a0
+	jsr	(React_ChkHurt).l	; run the Touch_ChkHurt routine
+	move.l	(sp)+,a0	; pop the previous value of a0 from the stack, and increment stack pointer
	rts
```
## Option 2: Call Spike Hurt Check
_(AlexShx)_  
This is a simpler check that accomplishes the same thing (though I want to test this at some point). All we do is change the last line, that old `rts`:
```diff
Pow_Checks:
	addq.b	#2,obRoutine(a0)
	move.w	#29,obTimeFrame(a0) ; display icon for half a second

Pow_ChkEggman:
	move.b	obAnim(a0),d0
	cmpi.b	#1,d0	; does monitor contain Eggman?
	bne.s	Pow_ChkSonic
!	bra.w	Spik_Hurt  ; Eggman monitor hurts Sonic
```