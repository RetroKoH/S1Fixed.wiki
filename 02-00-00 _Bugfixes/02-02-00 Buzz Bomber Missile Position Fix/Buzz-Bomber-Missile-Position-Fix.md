_(Original guide by Clownacy)_  
Source: [Sonic Retro thread](https://forums.sonicretro.org/index.php?posts/869836/)  
Commit: [a407c2c](https://github.com/RetroKoH/S1Fixed/commit/a407c2c004ba8363ee2f09ed80adbf306d143422)

Ever notice that the bullet Buzz Bomber shoots is nowhere near its stinger when it fires? (RetroKoH note: I need to add screenshots to demonstrate this).

This is a simple fix. In _[_incObj/22 Buzz Bomber.asm](../blob/S1F-StockDriver/_incObj/22%20Buzz%20Bomber.asm)_, go to the label **.fire**, and change the `move.w #$18,d0` to `move.w #$14,d0` instead. This is much closer.