_(Original guide by Devon)_  
Source: See commits  
Original Commit: To be noted  

The purpose of this tutorial is to backport the sub-sprite (or 'child sprite') functionality to Sonic 1. Tutorials for converting actual objects to this new system will be covered separately.

# What are 'sub-sprites'?
In Sonic 2 and 3K, if you set a specific bit in an object's "render flags" (`obRender`), you're able to sacrifice part of the object's RAM to display multiple sprites in one object. With this system, you can save quite a lot of object slots, and reduce the amount of processing power required for certain objects.

One such example is the Green Hill Zone bridge (**Obj11**). In the original game, each log in this bridge is an individual object that registers its own collision **AND** renders its own sprite, meaning it uses an extra object slot for every log in the bridge, the number of which depending on how long the bridge is. However, in Sonic 2, it uses just 1 object for collision, and only 1 or 2 objects to draw multiple sub-sprites for the logs.  
![image](https://github.com/user-attachments/assets/0a4d2958-1a60-4f57-b52c-7c835dfaee47) 
![image](https://github.com/user-attachments/assets/95a7e1a0-6804-40f1-8818-0db18f63c94d)  

# How does it work?
In Sonic 2, if you set bit 6 of the obRender SST in an object, it'll enable sub-sprites for the object. For that object, it will render a "main sprite" and then its sub-sprites. To set it all up, you set the main sprite's size and frame ID, and then the number of sub-sprites you want to render. Then, you can set the sub-sprites' position coordinates and frame ID. These very properties WILL override some standard object OSTs. What is actually overridden depends on the amount of sub-sprites you have set to display (for example, only having 2 sub-sprites will not override anything from anim_frame_timer onward). Here are the sub-sprite variables, along with the OSTs that get overrode (in accordance with S1Fixed's OST arrangement).

```asm
; Main sub-sprite data
mainspr_mapframe:	equ $B		; last byte of obX (2nd byte of obScreenY)
mainspr_width:		equ $E
mainspr_childsprites:	equ $F		; amount of child sprites
mainspr_height:		equ $14

subspr_data:		equ $10

; Sub-sprite #2 data
sub2_x_pos:		equ $10		; obvelX
sub2_y_pos:		equ $12		; obvelY
sub2_mapframe:		equ $15

; Sub-sprite #3 data
sub3_x_pos:		equ $16		; obHeight/obWidth
sub3_y_pos:		equ $18 	; obPriority
sub3_mapframe:		equ $1B		; obAniFrame

; Sub-sprite #4 data
sub4_x_pos:		equ $1C 	; obAnim/obPrevAni
sub4_y_pos:		equ $1E 	; obTimeFrame/obDelayAni
sub4_mapframe:		equ $21 	; obColProp

; Sub-sprite #5 data
sub5_x_pos:		equ $22 	; obStatus/obActWid
sub5_y_pos:		equ $24 	; obRoutine/ob2ndRout
sub5_mapframe:		equ $27		; obShieldProp (if S3K Shields are enabled)

; Sub-sprite #6 data
sub6_x_pos:		equ $28 	; obSubtype
sub6_y_pos:		equ $2A
sub6_mapframe:		equ $2D

; Sub-sprite #7 data
sub7_x_pos:		equ $2E
sub7_y_pos:		equ $30 	; obBossX
sub7_mapframe:		equ $33

; Sub-sprite #8 data
sub8_x_pos:		equ $34
sub8_y_pos:		equ $36
sub8_mapframe:		equ $39		; last byte of obBossY

; Sub-sprite #9 data
sub9_x_pos:		equ $3A
sub9_y_pos:		equ $3C
sub9_mapframe:		equ $3F		; last byte of obParent
```
Other overrides are dependent on the object itself. The overrides noted above are OST constants shared by numerous objects throughout the game.

One thing that Sonic 2 does to avoid issues with OSTs is to load a second object whose purpose is only to hold these sub-sprites' properties and display them accordingly, while the main object handles all the actual logic. When it needs to handle sub-sprites, it sets the properties in that second object. To illustrate this, let's take a look at `Obj15` in Sonic 2 (via Sonic Retro's s2disasm). It starts with this:
```asm
Obj15:
	btst	#6,render_flags(a0)	; Is this object set to render sub-sprites?
	bne.w	+			; if yes, branch
	moveq	#0,d0
	move.b	routine(a0),d0
	move.w	Obj15_Index(pc,d0.w),d1
	jmp	Obj15_Index(pc,d1.w)
; ---------------------------------------------------------------------------
+
	move.w	#$200,d0		; set priority of sub-sprites in the display queue
	bra.w	DisplaySprite3		; display sub-sprites
```
It checks if the "sub-sprites" render flag is set, and if so, makes it so that it only runs DisplaySprite3, which is a routine that takes a pre-set offset for the object display queue instead of using the priority OST. Because the priority byte(s) can be overridden by sub-sprite data, this routine exists solely to not require use of that OST. However, if that flag is not set, it will then go to the normal Obj15 code, where upon initialization, it will load another Obj15 with that flag set. This is how the main object creates the "child" objects that use sub-sprites.

Depending on how you arrange your OSTs, and how many sub-sprites you require, you may not need to take this approach. It really depends on the needs of the object in question.

# How do I implement this?
Coming soon