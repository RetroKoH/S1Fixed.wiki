_(Based on a Sonic 2 guide by redhotsonic)_  
_(Adapted and built upon by RetroKoH and Devon)_  
Source: [Sonic 2 SCHG Page](https://info.sonicretro.org/SCHG_How-to:Port_S3K_Priority_Manager_into_Sonic_2)  
Commits: [37f23cd](https://github.com/RetroKoH/S1Fixed/commit/2a5ca764611b844008234d63b27b49bd014bfb8b) (Initial S3K Manager Commit)  

**NOTE:** The initial commit incorrectly labels this as the Sonic 2 Priority Manager. Please disregard any such incorrect labeling on my part.

# Preface
Please back-up your disassembly before attempting to use this guide for your own projects. If you're reading this on GitHub, then this shouldn't be an issue. Also, this guide requires shifting OSTs, so every OST must be equated. If you're using an old disassembly base, you likely won't be able to follow this guide. Also, for any objects you've made yourself or have ported, make sure that it's fully equated (instead of $18(a0), it should be priority(a0)). Anything that has not been equated may start to cause problems; you have been warned!

# What is "Priority"?
In all classic Sonic games, every object has an OST value for sprite priority. The higher the priority value, the lower priority it has. Objects are displayed on-screen in accordance with their priority value. For example, if Sonic has a priority of 2, and Dr. Eggman's ship has a priority of 3, then when both sprites overlap each other, Sonic will ALWAYS be displayed in front of him. It is the equivalent of what other game development frameworks (such as Game Maker) would call "depth".

# Difference between managers
## Sonic 1/2
The priority OST is a single byte. Its value ranges from #0 (highest) to #7 (lowest). When each object jumps to the **DisplaySprite** subroutine, it first converts the priority byte into a word, then uses the resulting word value to access the correct section of the sprite queue. It then checks whether or not the sprite can be displayed (based on whether or not that section of the sprite queue full or not. It has to do this every frame for every object with a sprite (or sprites) to be displayed.
## Sonic 3 & Knuckles
Priority is a word-length value. its value ranges from #0 (highest) #$380 (lowest), incrementing by $80 for each level (#0, $80, $100, $180, etc.). Because it's already set as a word, the **DisplaySprite** subroutine doesn't have to do those calculations. It simply accesses the corresponding sprite queue level, and checks whether or not the sprite can be displayed.
## S1Fixed
S1Fixed takes this one step further. Both iterations of the priority manager noted above have to take a word length value and add it to the RAM address of the sprite queue **(v_spritequeue)**. The S1Fixed Priority Manager stores the the exact address of the desired section of the sprite queue as a word length value in the object's priority OST. This modification removes the final bit of calculation from the **DisplaySprite** subroutine, instead loading the word directly as an address.

This table shows how each manager handles priority as an OST value (For S1Fixed, v_spritequeue is assumed to be at RAM address **$FFAC00**:
![image](https://github.com/user-attachments/assets/5a921949-ec7c-4fb2-8738-4dacd7338357)

As you can see, we will be shaving off a few commands from **DisplaySprite**, due to not having to convert a byte to a word value, as well as not having to calculate to find the exact queue location, as it's already loaded into the object's OST value. Removing these calculations saves a lot of time, and when you have many sprites on-screen at once, this can make a huge difference in terms of efficiency.

Porting the S3K+ Priority Manager into your engine can help get rid of some of the lag your hack may be experiencing. If you follow this guide step-by-step carefully, everything should go fine. Please be aware, once you've started this, you cannot rebuild your ROM until you've finished. Otherwise, you'll get errors and crashes. As this is a time-consuming mod, make sure you are willing to commit the time to making all necessary changes.

# Step 1: Freeing up a universal OST byte
The biggest problem is freeing a universal OST, as they are all seemingly being used. Luckily, redhotsonic showed us how to free two universal SST's in Sonic 2 [here](http://forums.sonicretro.org/index.php?showtopic=28787). I'll walk you through what I did in Sonic 1 to achieve the same result. Go to _Constants.asm_ and look for a list of values starting with this:
```asm
; Object variables
obID:		equ 0	; object ID number
obRender:	equ 1	; bitfield for x/y flip, display mode
obGfx:		equ 2	; palette line & VRAM setting (2 bytes)
; ...
```
You'll see **obInertia** at `$14`. We are going to move this to `$20`, where **obColType** and **obColProp** are also located. **obInertia** is used almost exclusively by Sonic, while **obColType** and **obColProp** are used exclusively by enemies, so we let them overlap. This does cause one conflict, but we can address that later. Now, $14 and $15 are free, and we have two options. We can either move **obPriority** to $14, or we can move **obActWid** to $14 which frees up $19, allowing obPriority to use it for word-length values. I went with the latter. Here is the result:
```asm
; Object variables
obID:		equ 0	; object ID number
obRender:	equ 1	; bitfield for x/y flip, display mode
obGfx:		equ 2	; palette line & VRAM setting (2 bytes)
obMap:		equ 4	; mappings address (4 bytes)
obX:		equ 8	; x-axis position (2-4 bytes)
obScreenY:	equ $A	; y-axis position for screen-fixed items (2 bytes)
obY:		equ $C	; y-axis position (2-4 bytes)
obVelX:		equ $10	; x-axis velocity (2 bytes)
obVelY:		equ $12	; y-axis velocity (2 bytes)
obActWid:	equ $14	; action width (formerly obInertia)
				; $15 is now free
obHeight:	equ $16	; height/2
obWidth:	equ $17	; width/2
obPriority:	equ $18	; sprite stack priority (2 bytes)
				; $19 is now free (can be used by obPriority)
obFrame:	equ $1A	; current frame displayed
obAniFrame:	equ $1B	; current frame in animation script
obAnim:		equ $1C	; current animation
obPrevAni:	equ $1D	; previous animation
obTimeFrame:	equ $1E	; time to next frame
obDelayAni:	equ $1F	; time to delay animation
obInertia:	equ $20	; potential speed (2 bytes) -- Exclusive to Sonic
obColType:	equ $20	; collision response type
obColProp:	equ $21	; collision extra property
obStatus:	equ $22	; orientation or mode
; ...
```

# Step 2: Setting up address constants
As mentioned before, S1Fixed's Priority Manager stores word-length addresses directly into object RAM for use in DisplaySprite, ridding the subroutine of all calculation. Place this list of constants somewhere in the _Constants.asm_ file you should already have open:
```asm
; priority address variables -- RetroKoH/Devon S3K+ Priority Manager
priority0:	equ	v_spritequeue
priority1:	equ	v_spritequeue+$80
priority2:	equ	v_spritequeue+$100
priority3:	equ	v_spritequeue+$180
priority4:	equ	v_spritequeue+$200
priority5:	equ	v_spritequeue+$280
priority6:	equ	v_spritequeue+$300
priority7:	equ	v_spritequeue+$380
```
Before continuing, I want to address something. RAM addresses are 32-bit, right? Why is it that we can place this within a 16-bit OST variable in Object RAM? Devon explained it to me as such:
> Luckily, you can keep [the address] as 16-bit, because with the M68k, it can interpret 16-bit addresses by sign extending it (0x8000 -> 0xFFFF8000). Because the M68k has a 24-bit address bus, it becomes 0xFF8000 (this is why 0xFFFF8000-0xFFFFFFFF are "valid" RAM addresses, and why they have ".w" after them).

# Step 3: Modifying DisplaySprite
Sonic 1 has two separate subroutines for DisplaySprite, and both of them are nearly identical apart from the address register used, so changing both is quite simple. All we are doing is truncating the first two instructions down to one, and removing the subsequent calculations:
```diff
DisplaySprite:
-	lea	(v_spritequeue).w,a1
-	move.w	obPriority(a0),d0	; get sprite priority
-	lsr.w	#1,d0
-	andi.w	#$380,d0
-	adda.w	d0,a1			; jump to position in queue

+	movea.w	obPriority(a0),a1	; get sprite queue pointer
	cmpi.w	#$7E,(a1)		; is this part of the queue full?
	bcc.s	DSpr_Full		; if yes, branch
	addq.w	#2,(a1)			; increment sprite count
	adda.w	(a1),a1			; jump to empty position
	move.w	a0,(a1)			; insert RAM address for object

DSpr_Full:
	rts
```
We can copy these instructions for **DisplaySprite1:** as well:
```asm
DisplaySprite1:
	movea.w	obPriority(a1),a2	; get sprite queue pointer
	cmpi.w	#$7E,(a2)		; is this part of the queue full?
	bcc.s	DSpr1_Full		; if yes, branch
	addq.w	#2,(a2)			; increment sprite count
	adda.w	(a2),a2			; jump to empty position
	move.w	a1,(a2)			; insert RAM address for object

DSpr1_Full:
	rts
```
If you have applied Devon's Subsprites mod, you can simply change the first instruction of that subroutine to match the other two.

# Part 4: Replacing obPriority values with pointers
Now, you can modify every instance where a byte is loaded to obPriority with one of our pointers. Because of the names of the pointers, this is incredibly easy. To save time, you can do file-by-file search and replace (**Ctrl+Shift+F** in Notepad++). From there, use regular expressions to search.

Regex string to find:
```
move.b	#([0-7]),obPriority
```
Regex string to replace with:
```
move.w	#priority$1,obPriority
```

# Part 5: Setting obPriority pointers for objects w/ priority of 0
In the old system, some specific objects had a priority value of 0, and in many cases, their code simply didn't load a value to their obPriority variable. That won't work in this case, because having an address of 0000 means that **DisplaySprite** will treat it as a pointer to RAM address $FFFF0000. At best, they simply won't display. At worst, **DisplaySprite** could muck something else up. We need to find all of these outliers and fix them with `move.w	#priority0,obPriority(a0)`. Here is every object with a priority of #0 that needs to be fixed:
* _09 Sonic in Special Stage.asm_, **Obj09_Main:**, `move.w	#priority0,obPriority(a0)`
* _0F Press Start and TM.asm_, **PSB_Main:**, `move.w	#priority0,obPriority(a0)`
* _1B Water Surface.asm_, **Surf_Main:**, `move.w	#priority0,obPriority(a0)`
* _34 Title Cards.asm_, **Card_MakeSprite:**, `move.w	#priority0,obPriority(a1)`
* _39 Game Over.asm_, **Over_1stWord:**, `move.w	#priority0,obPriority(a0)`
* _3A Got Through Card.asm_, **loc_C5CA:**, `move.w	#priority0,obPriority(a1)`
* _4C & 4D Lava Geyser Maker.asm_, **.activate:**, `move.w	#priority0,obPriority(a1)`
* _5C Pylon.asm_, **Pyl_Main:**, `move.w	#priority0,obPriority(a0)`
* _65 Waterfalls.asm_, **.under80:**, `move.w	#priority0,obPriority(a0)`
* _71 Invisible Barriers.asm_, **Invis_Main:**, `move.w	#priority0,obPriority(a0)`
* _7C Ring Flash.asm_, **Flash_Main:**, `move.w	#priority0,obPriority(a0)`
* _7D Hidden Bonuses.asm_, **Bonus_Main:**, `move.w	#priority0,obPriority(a0)`
* _7E Special Stage Results.asm_, **SSR_Loop:**, `move.w	#priority0,obPriority(a1)`
* _7F SS Result Chaos Emeralds.asm_, **.loop:**, `move.w	#priority0,obPriority(a1)`
* _80 Continue Screen Elements.asm_, **CSI_Main:**, `move.w	#priority0,obPriority(a0)`
* _80 Continue Screen Elements.asm_, **CSI_Even:**, `move.w	#priority0,obPriority(a1)`
* _89 Ending Sequence STH.asm_, **ESth_Main:**, `move.w	#priority0,obPriority(a0)`
* _8A Credits.asm_, **Cred_Main:**, `move.w	#priority0,obPriority(a0)`  
All files noted above are located in the __incObj_ folder.

# Part 6: Modify objects that use tables to set obPriority
There are multiple objects that use tables to set multiple OSTs based on subtype. This mostly pertains to bosses, which are actually comprised of multiple related instances of the same object, each with a different subtype and operating routine. We need to take steps to modify these accordingly.

# Part 7: Make sure copiers are copying correctly
There are a few instances where you'll see a copy instruction like this:  
`move.b  priority(a0),priority(a1)`  
Simply change it to this:  
`move.w  priority(a0),priority(a1)`  

# Part 8: Caterkiller OST Conflict Fix
Remember how I said earlier that there was one OST conflict caused by overlapping obColType/obColProp with obInertia? Well, it happens with the Caterkiller object. Caterkiller is the only object in the entire game (other than Sonic) that uses obInertia. Because we overlapped these OST variables, Caterkiller will not register any collision with Sonic. Turns out fixing this is extremely easy! Simply open __incObj/78 Caterkiller.asm_ and replace every instance of `obInertia(a0)` with `obVelY(a0)`. It doesn't use **obVelY** during normal function, and only uses this SST after it's broken apart (at which point **obInertia** isn't used anyway). This will cause no issues with the object.