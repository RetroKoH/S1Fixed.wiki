_(Original guide by MarkeyJester)_  
Source: ReadySonic (Original Source unknown)  
Original Commit: [3fd1570](https://github.com/RetroKoH/S1Fixed/commit/3fd1570ec91fab21e1c5f942aa7fc90849cc6406)  
This mod can be toggled in S1Fixed by setting **HUDHasLeadingZeroes** to 0 or 1.

A fun effect you can add to your HUD display is add leading zeroes to the numerical elements of the HUD, namely the Score, Rings, and Lives. It works a lot better if you have a darkened 0 for the leading zeroes, but this should be enough to at least get you started on such an effect. It's also very easy to do.

First, open __inc/HUD (part 2).asm_ and go to **loc_1CAA2**. Go ahead and comment out the first two lines.
Now, open __inc/HUD Update.asm_ and go to **loc_1C8FE**. Again, comment out the first two lines. Yeah, that's literally all we are doing.

For reference, the two lines look something like this:
```asm
	tst.w	d4
	beq.s	<label>
```

I'll leave it up to you to expand upon this further! Happy modding!