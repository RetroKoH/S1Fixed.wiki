_(Original guide by Joer489)_  
Source: [SSRG thread](https://sonicresearch.org/community/index.php?threads/mini-tutorials-thread.6189/page-9#post-94978)  
Commit: [000f33b](https://github.com/RetroKoH/S1Fixed/commit/000f33be0af01b7cd68a3489bb66bf6e64b4cabb)

There is a minor bug with the Final Zone boss, in which Eggman laughs at you after being hit for the final time. Due to the flickering caused by sprite limitations, it's nigh unnoticeable unless you are actively looking for it, but even then, it can be hard to see without using Frame Advance in an emulator. It looks something like this:

<img width="331" height="289" alt="image" src="https://github.com/user-attachments/assets/20efabb1-b321-4173-be4e-f4fcacbe9862" />

Fixing this is quite simple. All we need to do is add a simple check, and branch past the instruction that triggers Eggman's laughing animation. We can do this in one of two different ways:

### Flashing
```diff
loc_19F96:
+	; If eggman is defeated, don't display the "laughing" animation and branch
+	tst.b	obColProp(a0)
+	beq.s	loc_19F9C

	move.b	#1,obAnim(a0)
```
Using this short branch will jump to animating, resulting in Eggman flashing white as his pillar retracts. This is fine, but Eggman doesn't usually flash white on the last hit, so we might not want that here.

### No Flashing
```diff
loc_19F96:
+	; If eggman is defeated, don't display the "laughing" animation and branch
+	tst.b	obColProp(a0)
+	beq.w	locret_1A01E

	move.b	#1,obAnim(a0)
```
Using this branch will keep Eggman looking the same, without the white flash effect. This is more in-line with other bosses.

Either way, Eggman will no longer laugh as he retreats in defeat.