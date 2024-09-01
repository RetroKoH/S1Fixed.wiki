_(Original Guide by Devon)_  
Source: [Sonic Retro thread](https://forums.sonicretro.org/index.php?posts/1076488/)  
Original Commit: [7d4da8d](https://github.com/RetroKoH/S1Fixed/commit/7d4da8dd3b0cf1e110e339c1bd321dc5c291ca85)  
Updated Commit: [561325a](https://github.com/RetroKoH/S1Fixed/commit/561325a2bc7f83f86fd2309afc8f86dd532058fd)

We know about the air and ground speed caps, but there is an additional speed cap that is applied when Sonic is rolling. There is a problem with this third speed cap, however. It only applies horizontally, but not vertically. It might be debatable whether or not this is an actual bug, but in order to make this consistent with the regular ground movement speed cap, open __incObj/Sonic RollSpeed.asm_, and go to **loc_131CC**. You'll see this:
```asm
loc_131CC:
	move.b	obAngle(a0),d0
	jsr	(CalcSine).l
	muls.w	obInertia(a0),d0
	asr.l	#8,d0
	move.w	d0,obVelY(a0)
	muls.w	obInertia(a0),d1
	asr.l	#8,d1
	cmpi.w	#$1000,d1
	ble.s	loc_131F0
	move.w	#$1000,d1

loc_131F0:
	cmpi.w	#-$1000,d1
	bge.s	loc_131FA
	move.w	#-$1000,d1

loc_131FA:
	move.w	d1,obVelX(a0)
	bra.w	loc_1300C
; End of function Sonic_RollSpeed
```

```
Change it to this:
```asm
loc_131CC:
	move.b	obAngle(a0),d0
	jsr	(CalcSine).w
	move.w  obInertia(a0),d2
	muls.w  d2,d0
	asr.l   #8,d0
	cmpi.w  #$1000,d0
	ble.s   .checkNegY
	move.w  #$1000,d0

.checkNegY:
	cmpi.w  #-$1000,d0
	bge.s   .setVelocityY
	move.w  #-$1000,d0

.setVelocityY:
	move.w  d0,obVelY(a0)		
	muls.w  d2,d1
	asr.l   #8,d1
	cmpi.w  #$1000,d1
	ble.s   .checkNegX
	move.w  #$1000,d1

.checkNegX:
	cmpi.w  #-$1000,d1
	bge.s   .setVelocityX
	move.w  #-$1000,d1

.setVelocityX:
	move.w  d1,obVelX(a0)
	bra.w	loc_1300C
; End of function Sonic_RollSpeed
```
**NOTE:** To avoid adversely affecting the speed with which you launch off an upward ramp, curbing the heights you can reach, the check is applied to each individual axis.