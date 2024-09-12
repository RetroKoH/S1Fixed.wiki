_(Original guide by RetroKoH and Ikey Ilex)_  
Source: See Commit  
Original Commit: [c38f62d](https://github.com/RetroKoH/S1Fixed/commit/c38f62dbee225eb06e05e3b804a29b0fddf2fc30) (Incorrect Colors)  
Updated Commit: [af5be97](https://github.com/RetroKoH/S1Fixed/commit/af5be978a66749a8fdb129cdcbfe3252d1591328) (Corrected Colors)  
This mod can be toggled in S1Fixed by setting **ProtoSonicPalette** to 0 or 1.

In Sonic 1, Sonic's standard palette looks like this:
![s1-final](https://github.com/user-attachments/assets/3a825f37-3968-40b1-b065-125897080b86)  
The "proto palette" we will apply looks like this:
![s1-proto](https://github.com/user-attachments/assets/2df11d5a-8a7f-43cf-9028-3d1e45419c50)

As you can see, our focus is on the four shades of blue. If you aren't familiar with palette editing, each palette entry consists of 2 bytes, in the form of `0B GR`. 0 is always 0, while the other three characters represent blue, green, and red color components, respectively. These three components can be any of the following values: **0, 2, 4, 6, 8, A, C, or E**. With that in mind, here are the color codes for the four shades of blue in Sonic's normal palette:
```
Blue 1,		Blue 2,		Blue 3,		Blue 4
02 28,		04 4A,		06 6C,		08 8E
```

The "proto palette" we can use for Sonic, if you so choose, comes from a palette found on some floppy disks owned by former STI member Tom Payne containing developmental assets of Sonic 1. More on this can be found [here](https://tcrf.net/Development:Sonic_the_Hedgehog_(Genesis)#Tom_Payne_Archives), courtesy of The Cutting Room Floor. The colors are more saturated than the final palette, and slightly resembles the palette seen in Sonic Mania. Outside of these recovered development files, this palette can also be seen in Sonic CD's Special Stages, as well as in Sonic Crackers. Here is the modified hex code you can use if editing directly or via SonLvl, along with the color values in case you choose to edit with Flex2:
```
Blue 1,		Blue 2,		Blue 3,		Blue 4
02 2C,		04 4E,		06 6E,		08 8E
(34,34,204)	(68,68,238)	(102,102,238)	(136,136,238)
```

I would recommend altering level palettes if you plan on using this palette, otherwise Sonic might not pop out quite as much.