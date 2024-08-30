_(Original guides by redhotsonic)_  
Source: [SCHG Page](https://info.sonicretro.org/SCHG_How-to:Fix_Accidental_Deletion_of_Scattered_Rings)  
Original Commit: [28cd1e2](https://github.com/RetroKoH/S1Fixed/commit/28cd1e2517b2da7934e1c63196a44ae529b14301)

Lost Rings are an interesting mechanic. Get hit, and you lose all of your rings on hand, with a chance to recollect up to 32 of them. Be that as it may, there are many bugs and issues involving the lost ring object. This guide is going to attempt to fix a few of the bugs connected to this object and its mechanic.

# Part 1: Fix Accidental Deletion of Scattered Rings
In the lost rings code, there is a check to see if rings have reached the bottom of the level and if so, to delete themselves. It has this check because when rings reach to the bottom of the level, they delete themselves, so as not to spawn at the top of the level. This is a good thing, as we don't want rings looping, right? But there is an issue with levels that are y-wrapped enabled. In stock Sonic 1, there are two such levels: Labyrinth Zone Act 3, and Scrap Brain Zone Act 2, the former being more prevalent.