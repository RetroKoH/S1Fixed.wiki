_(Original guide by Clownacy)_  
Source: [Sonic Retro thread](https://forums.sonicretro.org/index.php?posts/869836/)  
Commit: [a407c2c](https://github.com/RetroKoH/S1Fixed/commit/a407c2c004ba8363ee2f09ed80adbf306d143422)

Ever notice that the bullet Buzz Bomber shoots is nowhere near its stinger when it fires? (RetroKoH note: I need to add screenshots to demonstrate this).

This is a simple fix. Under the label **.fire** in __incObj/22 Buzz Bomber.asm_, change the `move.w #$18,d0` to `$14` instead. This is much closer.

That's literally it. Could probably do better adding this to a Minor Bugfixes page, or something.