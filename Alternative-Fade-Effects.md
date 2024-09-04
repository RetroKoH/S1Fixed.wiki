_(Original guides by RetroKoH and MarkeyJester)_  
Source: [Original Work](https://forums.sonicretro.org/index.php?posts/758459/)  
Original Commit: [aa946bc](https://github.com/RetroKoH/S1Fixed/commit/aa946bc27ddf74ebbd902750496fe4b0b1d637ca)  
This mod can be toggled in S1Fixed by setting **PaletteFadeSetting** to any value from 0-6.

So, there's a backstory for this one. Who remembers Sonic 2: Pink Edition? So, back in 2013, I made a modified version of the trademark colored fade that faded with a pink tint instead of blue. While working on S1Fixed, I tried recreating this, only to realize that I could make it far easier to use and edit. Given the nature of this project, that's exactly what I'm doing now. Also, I never made any tweaks to the Special Stage fades. That's been done here too! So here we are!

If you are working with the original s1disasm, everything we'll be editing is located in _sonic.asm_, and you'll be modifying code at the following labels:
* **PaletteFadeIn: (FadeIn_FromBlack and FadeIn_AddColour)**
* **PaletteFadeOut: (FadeOut_ToBlack and FadeOut_DecColour)**
* **PaletteWhiteIn: (WhiteIn_FromWhite and WhiteIn_DecColour)**
* **PaletteWhiteOut: (WhiteOut_ToWhite and WhiteOut_AddColour)**

So when we are finished, we will have 6 functional fade modes, and we'll add a 7th one for good measure, courtesy of myself and MarkeyJester.

# Mode sequences
First, here are the fading sequences for each mode (You can alternate the order of colors for slightly different effects):
```
00 Blue

Fade In from Black:	Blue Add > Green Add > Red Add
Fade Out to Black:	Red Dec > Green Dec > Blue Dec
Fade In from White:	Blue Dec > Green Dec > Red Dec
Fade Out to White:	Red Add > Green Add > Blue Add

01 Green

Fade In from Black:	Green Add > Red Add > Blue Add
Fade Out to Black:	Blue Dec > Red Dec > Green Dec
Fade In from White:	Green Dec > Red Dec > Blue Dec
Fade Out to White:	Blue Add > Red Add > Green Add

02 Red

Fade In from Black:	Red Add > Blue Add > Green Add
Fade Out to Black:	Green Dec > Blue Dec > Red Dec
Fade In from White:	Red Dec > Blue Dec > Green Dec
Fade Out to White:	Green Add > Blue Add > Red Add

03 Blue+Green (Cyan)

Fade In from Black:	Blue/Green Add > Red Add
Fade Out to Black:	Red Dec > Blue/Green Dec
Fade In from White:	Blue/Green Dec > Red Dec
Fade Out to White:	Red Add > Blue/Green Add

04 Blue+Red (Magenta)

Fade In from Black:	Blue/Red Add > Green Add
Fade Out to Black:	Green Dec > Blue/Red Dec
Fade In from White:	Blue/Red Dec > Green Dec
Fade Out to White:	Green Add > Blue/Red Add

05 Green+Red

Fade In from Black:	Green/Red Add > Blue Add
Fade Out to Black:	Blue Dec > Green/Red Dec
Fade In from White:	Green/Red Dec > Blue Dec
Fade Out to White:	Blue Add > Green/Red Add
```
One thing you'll notice is that the in/out white fades display complementary colors for each mode. Feel free to mix and match them around to make things even more consistent, if you feel like it (FUTURE ME: Please make a note of which ones to match together for proper effect.)