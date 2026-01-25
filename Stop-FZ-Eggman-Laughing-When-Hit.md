_(Original guide by Joer489)_  
Source: [SSRG thread](https://sonicresearch.org/community/index.php?threads/mini-tutorials-thread.6189/page-9#post-94978)  
Commit: [000f33b](https://github.com/RetroKoH/S1Fixed/commit/000f33be0af01b7cd68a3489bb66bf6e64b4cabb)

There is a minor bug with the Final Zone boss, in which Eggman laughs at you after being hit for the final time. Due to the flickering caused by sprite limitations, it's nigh unnoticeable unless you are actively looking for it, but even then, it can be hard to see without using Frame Advance in an emulator. It looks something like this:

<img width="331" height="289" alt="image" src="https://github.com/user-attachments/assets/20efabb1-b321-4173-be4e-f4fcacbe9862" />

Fixing this is quite simple. Open __incObj/85 Boss - Final.asm_ and look for **loc_19F96** All we need to do is add a simple check, and branch past the instruction that triggers Eggman's laughing animation. We can actually branch past setting the animation, along with the **AnimateSprite** instruction below, like so:

```diff
loc_19F96:
+	; If Eggman is defeated, don't display the "laughing" animation and branch
+	tst.b	obColProp(a0)
+	beq.w	locret_1A01E

	move.b	#1,obAnim(a0)
```

Now, Eggman will no longer laugh as he retreats in defeat.