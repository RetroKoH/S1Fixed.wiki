_(Credit: redhotsonic, DeltaW)_  
Source: [SCHG Page](https://info.sonicretro.org/SCHG_How-to:Improve_ObjectMove_subroutines)  
Commits: [00c3e73](https://github.com/RetroKoH/S1Fixed/commit/00c3e731ba2de3f2afa4980a0230e5ac468c83dc), [1db4101](https://github.com/RetroKoH/S1Fixed/commit/1db41010fd070f4ddfa178f48b73de2b6a215e69)

There are three different functions that are responsible for object movement in Sonic 1. The first allows an object to move about by applying speed to the position variables. The second does the same thing, except it also applies gravity to the object by adding an additional amount to its Y speed. The third is a special function used by boss objects that applies speed to two completely different variables, which are then applied to the object's positioning, allowing for special movement. S3K has the same exact three functions, albeit slightly different. The small changes provide a small optimization to each of these functions (which add up over time, considering they are called once per frame, for EVERY moving and/or falling object).

# SpeedToPos
Open **_incObj/SpeedToPos.asm**, and make the following changes:
```diff
SpeedToPos:
-	move.l	obX(a0),d2	; --REMOVE--
-	move.l	obY(a0),d3	; --REMOVE--
	move.w	obVelX(a0),d0	; load horizontal speed
	ext.l	d0
	asl.l	#8,d0		; multiply speed by $100
!	add.l	d0,obX(a0)	; add to x-axis	position (Add directly instead of to d2)
	move.w	obVelY(a0),d0	; load vertical	speed
	ext.l	d0
	asl.l	#8,d0		; multiply by $100
!	add.l	d0,obY(a0)	; add to y-axis	position (Add directly instead of to d3)
-	move.l	d2,obX(a0)	; --REMOVE--
-	move.l	d3,obY(a0)	; --REMOVE--
	rts
```
# ObjectFall
Open **_incObj/ObjectFall.asm**, and make the following changes:
```diff
ObjectFall:
-	move.l	obX(a0),d2	; --REMOVE--
-	move.l	obY(a0),d3	; --REMOVE--
	move.w	obVelX(a0),d0	; load horizontal speed
	ext.l	d0
	asl.l	#8,d0		; multiply by $100
!	add.l	d0,obX(a0)	; add to x-axis	position (Add directly instead of to d2)
	move.w	obVelY(a0),d0	; load vertical speed
	addi.w	#$38,obVelY(a0)	; increase vertical speed (gravity)
	ext.l	d0
	asl.l	#8,d0		; multiply by $100
!	add.l	d0,obY(a0)	; add to y-axis	position (Add directly instead of to d3)
-	move.l	d2,obX(a0)	; --REMOVE--
-	move.l	d3,obY(a0)	; --REMOVE--
	rts
```
# BossMove
Open **sonic.asm** and find `BossMove:` and make the following changes:
```diff
BossMove:
-	move.l	objoff_30(a0),d2	; --REMOVE--
-	move.l	objoff_38(a0),d3	; --REMOVE--
	move.w	obVelX(a0),d0		; load horizontal speed
	ext.l	d0
	asl.l	#8,d0			; multiply by $100
!	add.l	d0,objoff_30(a0)	; add to x-axis	position (Add directly instead of to d2)
	move.w	obVelY(a0),d0		; load vertical speed
	ext.l	d0
	asl.l	#8,d0			; multiply by $100
!	add.l	d0,objoff_38(a0)	; add to y-axis	position (Add directly instead of to d3)
-	move.l	d2,objoff_30(a0)	; --REMOVE--
-	move.l	d3,objoff_38(a0)	; --REMOVE--
	rts
```
For all three functions, speed is applied directly to the positioning variable, instead of to an unnecessary data register buffer.