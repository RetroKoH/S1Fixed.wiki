There are numerous tools you can use to edit art in Sonic 1-3K, and S1Fixed. [Flex2](https://info.sonicretro.org/Flex_2) is ideal for editing palettes and art tiles used for object sprites, while [SonLvl](https://info.sonicretro.org/SonLVL) is ideal for editing level art. Both offer support for importing art, and using art of various compression formats.

By default, Sonic 1 makes use of two compression formats with regards to art tiles: Nemesis and Kosinski format. Some art is also uncompressed within the ROM. You can find these files in the **artnem**, **artkos**, **artunc** folders, respectively, with files having the extensions `.nem`, `.kos`, and `.bin` (or `.unc`), respectively.

# Editing Color Palettes
It's not ideal to edit palettes by hex, but it's not too difficult, and if you are planning to write a tool that needs to read and/or edit color palettes, it doesn't hurt to know how to do it. If we open _palettes/Sonic.bin_, we can see the following hex data:
```hex
0000 0000 0822 0A44 0C66 0E88 0EEE 0AAA 0888 0444 08AE 046A 000E 0008 0004 00EE
```
Each cluster of 4 digits is 2 bytes (Remember that 1 byte consists of 2 digits, or nybbles). Each cluster starts with 0, and follows the format of **0BGR**. B = Blue, G = Green, and R = Red. Each nybble is a color component with a value ranging from 2 to $E (14). Odd values are never used, so only the following values are accepted:
```hex
0 2 4 6 8 A C E
```
The color black is represented with **0000**, while the color white is represented with **0EEE**.

You'll notice that there are 16 clusters. This means there are 16 colors in Sonic's palette, though the first color is never seen by the player. Sonic's palette is usually loaded into the first of 4 palette lines. These 4 palette lines mean that there are up to 64 palettes that can be displayed at one time (without the use of various techniques.) If you are simply editing palettes for characters or levels, you need not create a palette with more than 64 clusters/colors.

## Color Palette Files
... A list will be added

# Editing Art
You're unlikely to ever need to edit art by hex, but once again, it's good to know how these things work, so let's get to it. Every art tile in a Sega Mega Drive/Genesis game is made up of 64 pixels (8x8 pixels). The actual art data does NOT contain any color data, however. Instead, it is composed of a series of indices ranging from 0 to $F (15). Each digit/nybble represents one pixel in an art tile, and the value points to the index in a color palette line that should be used to color in that pixel. Therefore, art tiles and color palettes are used in conjunction with one another to make the art we see on screen.

If you are using Flex2 to edit art, you can draw out tiles by clicking the mappings tab at the top, scrolling down, and selecting DRAWING MODE to begin drawing directly onto the art. Palette color menus can be found at the top right of the drawing field.

**NOTE**: Be careful not to right-click and left-click together while in DRAWING MODE. This triggers a bug in which changes made to art tiles will not be reflected on screen. To fix this issue, immediately save the art (Files Tab) and then immediately reload the art.

## Art Tile Files

A majority of art tile files are compressed. Much of this art that is used for level objects is Nemesis-compressed. These are all located in the <i>artnem</i> folder.
<details>
<summary><b>List of Nemesis Art Files (Alphabetical Order)<b></summary>
<ul>
<li><i>Animal Chicken.nem</i> <b>[14 ($E) tiles]<b/></li>
<li><i>Animal Flicky.nem</i> <b>[14 ($E) tiles]</b></li>
<li><i>Animal Penguin.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>Animal Pig.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>Animal Rabbit.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>Animal Seal.nem</i> <b>[14 ($E) tiles]</b></li>
<li><i>Animal Squirrel.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>Boss - Eggman after FZ Fight.nem</i> <b>[76 ($4C) tiles]</b></li>
<li><i>Boss - Eggman in SBZ2 & FZ.nem</i> <b>[144 ($90) tiles]</b></li>
<li><i>Boss - Exhaust Flame.nem</i>* <b>[17 ($11) tiles]</b> (To be Uncompressed)</li>
<li><i>Boss - Final Zone.nem</i> <b>[156 ($9C) tiles]</b></li>
<li><i>Boss - Main.nem</i> <b>[108 ($6C) tiles]</b></li>
<li><i>Boss - Weapons - GHZ.nem</i> <b>[6 tiles]</b></li>
<li><i>Boss - Weapons - MZ.nem</i> <b>[4 tiles]</b></li>
<li><i>Boss - Weapons - SLZ.nem</i> <b>[6 tiles]</b></li>
<li><i>Boss - Weapons - SYZ.nem</i> <b>[5 tiles]</b></li>
<li><i>Continue Screen Sonic.nem</i> <b>[37 ($25) tiles]</b></li>
<li><i>Continue Screen Stuff.nem</i> <b>[30 ($1E) tiles]</b></li>
<li><i>Ending - Credits.nem</i> <b>[96 ($60) tiles]</b></li>
<li><i>Ending - Emeralds.nem</i> <b>[28 ($1C) tiles]</b></li>
<li><i>Ending - Flowers.nem</i> <b>[37 ($25) tiles]</b></li>
<li><i>Ending - Sonic.nem</i> <b>[323 ($143) tiles]</b></li>
<li><i>Ending - StH Logo.nem</i> <b>[48 ($30) tiles]</b></li>
<li><i>Ending - Try Again.nem</i> <b>[139 ($8B) tiles]</b></li>
<li><i>Enemy Ball Hog.nem</i> <b>[47 ($2F) tiles]</b></li>
<li><i>Enemy Basaran.nem</i> <b>[41 ($29) tiles]</b></li>
<li><i>Enemy Bomb.nem</i> <b>[41 ($29) tiles]</b></li>
<li><i>Enemy Burrobot.nem</i> <b>[75 ($4B) tiles]</b></li>
<li><i>Enemy Buzz Bomber.nem</i> <b>[55 ($37) tiles]</b></li>
<li><i>Enemy Caterkiller.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>Enemy Chopper.nem</i> <b>[32 ($20) tiles]</b></li>
<li><i>Enemy Crabmeat.nem</i> <b>[68 ($44) tiles]</b></li>
<li><i>Enemy Jaws.nem</i> <b>[32 ($20) tiles]</b></li>
<li><i>Enemy Motobug.nem</i> <b>[29 ($1D) tiles]</b></li>
<li><i>Enemy Newtron.nem</i> <b>[85 ($55) tiles]</b></li>
<li><i>Enemy Orbinaut (SLZ).nem</i> <b>[31 ($1F) tiles]</b></li>
<li><i>Enemy Orbinaut.nem</i> <b>[31 ($1F) tiles]</b></li>
<li><i>Enemy Roller.nem</i> <b>[80 ($50) tiles]</b></li>
<li><i>Enemy SBZ3 Burrobot.nem</i> <b>[75 ($4B) tiles]</b></li>
<li><i>Enemy SBZ3 Jaws.nem</i> <b>[32 ($20) tiles]</b></li>
<li><i>Enemy SBZ3 Orbinaut.nem</i> <b>[31 ($1F) tiles]</b></li>
<li><i>Enemy Splats.nem</i> <b>[29 ($1D) tiles]</b></li>
<li><i>Enemy Yadrin.nem</i> <b>[61 ($3D) tiles]</b></li>
<li><i>Explosion.nem</i> <b>[96 ($60) tiles]</b></li>
<li><i>Fireballs.nem</i> <b>[44 ($2C) tiles]</b></li>
<li><i>Game Over.nem</i> <b>[28 ($1C) tiles]</b></li>
<li><i>GHZ Breakable Wall.nem</i> <b>[12 ($C) tiles]</b></li>
<li><i>GHZ Bridge.nem</i> <b>[10 ($A) tiles]</b></li>
<li><i>GHZ Edge Wall.nem</i> <b>[12 ($C) tiles]</b></li>
<li><i>GHZ Flower Stalk.nem</i> <b>[4 tiles]</b></li>
<li><i>GHZ Giant Ball.nem</i> <b>[38 ($26) tiles]</b></li>
<li><i>GHZ Purple Rock.nem</i> <b>[24 ($18) tiles]</b></li>
<li><i>GHZ Spiked Log.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>GHZ Swinging Platform.nem</i> <b>[14 ($E) tiles]</b></li>
<li><i>Hidden Bonuses.nem</i> <b>[36 ($24) tiles]</b></li>
<li><i>Hidden Japanese Credits.nem</i> <b>[166 ($A6) tiles]</b></li>
<li><i>HUD - Life Counter Icon.nem</i> <b>[12 ($C) tiles]</b></li>
<li><i>HUD.nem</i> <b>[22 ($16) tiles]</b></li>
<li><i>Lamppost.nem</i> <b>[10 ($A) tiles]</b></li>
<li><i>LZ 32x16 Block.nem</i> <b>[8 tiles]</b></li>
<li><i>LZ 32x32 Block.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>LZ Blocks.nem</i> <b>[104 ($68) tiles]</b></li>
<li><i>LZ Breakable Pole.nem</i> <b>[8 tiles]</b></li>
<li><i>LZ Bubbles & Countdown.nem</i> <b>[116 ($74) tiles]</b></li>
<li><i>LZ Conveyor Platform.nem</i> <b>[8 tiles]</b></li>
<li><i>LZ Cork.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>LZ Flapping Door.nem</i> <b>[32 ($20) tiles]</b></li>
<li><i>LZ Gargoyle & Fireball.nem</i> <b>[17 ($11) tiles]</b></li>
<li><i>LZ Harpoon.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>LZ Horizontal Door.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>LZ Rising Platform.nem</i> <b>[24 ($18) tiles]</b></li>
<li><i>LZ Spiked Ball & Chain.nem</i> <b>[24 ($18) tiles]</b></li>
<li><i>LZ Vertical Door.nem</i> <b>[8 tiles]</b></li>
<li><i>LZ Water Surface.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>LZ Waterfall.nem</i> <b>[109 ($6D) tiles]</b></li>
<li><i>Monitors - S3K.nem</i> <b>[72 ($48) tiles]</b></li>
<li><i>Monitors.nem</i> <b>[60 ($3C) tiles]</b></li>
<li><i>MZ Green Glass Block.nem</i> <b>[26 ($1A) tiles]</b></li>
<li><i>MZ Green Pushable Block.nem</i> <b>[24 ($18) tiles]</b></li>
<li><i>MZ Lava.nem</i> <b>[156 ($9C) tiles]</b></li>
<li><i>MZ Metal Blocks.nem</i> <b>[69 ($45) tiles]</b></li>
<li><i>MZ Switch.nem</i> <b>[8 tiles]</b></li>
<li><i>Points.nem</i> <b>[9 tiles]</b></li>
<li><i>Prison Capsule.nem</i> <b>[117 ($75) tiles]</b></li>
<li><i>Ring Sparkles.nem</i> <b>[4 tiles]</b></li>
<li><i>S2 Level Select Font.nem</i> <b>[85 ($55) tiles]</b></li>
<li><i>S2 Level Select Icons.nem</i> <b>[120 ($78) tiles]</b></li>
<li><i>SBZ Collapsing Floor.nem</i> <b>[4 tiles]</b></li>
<li><i>SBZ Crushing Girder.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>SBZ Electrocuter.nem</i> <b>[20 ($14) tiles]</b></li>
<li><i>SBZ Flaming Pipe.nem</i> <b>[28 ($1C) tiles]</b></li>
<li><i>SBZ Junction Wheel.nem</i> <b>[73 ($49) tiles]</b></li>
<li><i>SBZ Large Horizontal Door.nem</i> <b>[15 ($F) tiles]</b></li>
<li><i>SBZ Pizza Cutter.nem</i> <b>[36 ($24) tiles]</b></li>
<li><i>SBZ Running Disc.nem</i> <b>[4 tiles]</b></li>
<li><i>SBZ Sliding Floor Trap.nem</i> <b>[15 ($F) tiles]</b></li>
<li><i>SBZ Small Vertical Door.nem</i> <b>[8 tiles]</b></li>
<li><i>SBZ Spinning Platform.nem</i> <b>[48 ($30) tiles]</b></li>
<li><i>SBZ Stomper.nem</i> <b>[40 ($28) tiles]</b></li>
<li><i>SBZ Trapdoor.nem</i> <b>[49 ($31) tiles]</b></li>
<li><i>SBZ Vanishing Block.nem</i> <b>[28 ($1C) tiles]</b></li>
<li><i>SBZ3 Flapping Door.nem</i> <b>[48 ($30) tiles]</b></li>
<li><i>SBZ3 Vertical Door.nem</i> <b>[8 tiles]</b></li>
<li><i>Sega Logo.nem</i> <b>[125 ($7D) tiles]</b></li>
<li><i>SLZ 32x32 Block.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>SLZ Breakable Wall.nem</i> <b>[8 tiles]</b></li>
<li><i>SLZ Cannon.nem</i> <b>[8 tiles]</b></li>
<li><i>SLZ Fan.nem</i> <b>[44 ($2C) tiles]</b></li>
<li><i>SLZ Little Spikeball.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>SLZ Pylon.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>SLZ Seesaw.nem</i> <b>[44 ($2C) tiles]</b></li>
<li><i>SLZ Swinging Platform.nem</i> <b>[32 ($20) tiles]</b></li>
<li><i>Special 1UP.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Birds & Fish.nem</i> <b>[241 ($F1) tiles]</b></li>
<li><i>Special Clouds.nem</i> <b>[81 ($51) tiles]</b></li>
<li><i>Special Cursor.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Delete.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Emerald Twinkle.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Emeralds.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>Special Ghost.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Glass.nem</i> <b>[9 tiles]</b></li>
<li><i>Special GOAL.nem</i> <b>[18 ($12) tiles]</b></li>
<li><i>Special R.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Red-White.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Result Emeralds.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>Special UP-DOWN.nem</i> <b>[27 ($1B) tiles]</b></li>
<li><i>Special W.nem</i> <b>[9 tiles]</b></li>
<li><i>Special Walls.nem</i> <b>[249 ($F9) tiles]</b></li>
<li><i>Special ZONE1.nem</i> <b>[9 tiles]</b></li>
<li><i>Special ZONE2.nem</i> <b>[9 tiles]</b></li>
<li><i>Special ZONE3.nem</i> <b>[9 tiles]</b></li>
<li><i>Special ZONE4.nem</i> <b>[9 tiles]</b></li>
<li><i>Special ZONE5.nem</i> <b>[9 tiles]</b></li>
<li><i>Special ZONE6.nem</i> <b>[9 tiles]</b></li>
<li><i>Special ZONE7.nem</i> <b>[9 tiles]</b></li>
<li><i>Spikes.nem</i> <b>[8 tiles]</b></li>
<li><i>Springs Horizontal.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>Springs Vertical.nem</i> <b>[14 ($E) tiles]</b></li>
<li><i>Switch.nem</i> <b>[8 tiles]</b></li>
<li><i>SYZ Bumper.nem</i> <b>[22 ($16) tiles]</b></li>
<li><i>SYZ Large Spikeball.nem</i> <b>[36 ($24) tiles]</b></li>
<li><i>SYZ Small Spikeball.nem</i> <b>[4 tiles]</b></li>
<li><i>Title Screen Foreground (Menu).nem</i> <b>[270 ($10E) tiles]</b></li>
<li><i>Title Screen Foreground.nem</i> <b>[253 ($FD) tiles]</b></li>
<li><i>Title Screen TM.nem</i> <b>[2 tiles]</b></li>
<li><i>Unused - Eggman Ending.nem</i> <b>[47 ($2F) tiles]</b></li>
<li><i>Unused - Explosion.nem</i> <b>[36 ($24) tiles]</b></li>
<li><i>Unused - Fireball.nem</i> <b>[3 tiles]</b></li>
<li><i>Unused - GHZ Block.nem</i> <b>[4 tiles]</b></li>
<li><i>Unused - GHZ Log.nem</i> <b>[44 ($2C) tiles]</b></li>
<li><i>Unused - GHZ Switch.nem</i> <b>[6 tiles]</b></li>
<li><i>Unused - LZ Sonic.nem</i> <b>[15 ($F) tiles]</b></li>
<li><i>Unused - MZ Background.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>Unused - SBZ3 Spiked Ball & Chain.nem</i> <b>[24 ($18) tiles]</b></li>
<li><i>Unused - Smoke.nem</i> <b>[16 ($10) tiles]</b></li>
<li><i>Unused - SStage Flash.nem</i> <b>[59 ($3B) tiles]</b></li>
<li><i>Unused - SYZ Sparkles.nem</i> <b>[3 tiles]</b></li>
<li><i>Water Splash.nem</i> <b>[35 ($23) tiles]</b></li>
</ul>
</details>

**Imagery will be added to this guide later.**