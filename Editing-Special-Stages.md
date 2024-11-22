_(Guide written by RetroKoH)_

# Introduction
The Special Stages work slightly different from traditional gameplay stages. First and foremost, Sonic does not actually interact with other traditional "objects". In fact, Sonic himself is technically the only object in the Special Stages. He falls through the stage, interacting with 16x16 blocks as he goes. We know that these aren't traditional objects for two reasons:
1. They are not stored internally in object RAM, or carry any sort of data structure similar to objects.
2. We can place an actual object, a ring, into the special stage in Debug Mode (assuming you are running stock Sonic 1). Sonic will be unable to interact with it, and it will not move in accordance with the special stage like other elements do.

# Objects
The Special Stage "objects" are little more than 16x16 blocks that Sonic reacts to, not unlike how he interacts with terrain in a standard level. Some blocks are used purely for aesthetic purposes, while others provide actual function. Here is a full listing of every block. (Note: Need to document behavior of unused blocks if they are placed within the layouts as is.)
| Index | Sprite | Name | Notes |
| ------------- | ------------- | ------------- | ------------- |
| $00 | N/A | Empty Space | Any blocks ID'd as 00 in the layout are empty space. |
| $01-09 |![image](https://github.com/user-attachments/assets/2461e0a7-ad73-43c2-8e7d-06b66c83f4b0)| Blue Blocks | $01 is a static blue block. $02-09 flash green at varying intervals. |
| $0A-12 |![image](https://github.com/user-attachments/assets/6bb2ac19-d036-4d38-ab1a-50ede9ba8370)| Yellow Blocks | $0A is a static yellow block. $0B-12 flash blue at varying intervals. |
| $13-1B |![image](https://github.com/user-attachments/assets/1c139a6d-aaaf-4fe3-b615-f68735edf7b3)| Pink Blocks | $13 is a static pink block. $14-1B flash yellow at varying intervals. |
| $1C-24 |![image](https://github.com/user-attachments/assets/25bc249f-b5c1-467e-b602-09ca9d31672b)| Green Blocks | $1C is a static green block. $1D-24 flash pink at varying intervals. |
| $25 |![image](https://github.com/user-attachments/assets/df09551a-d0a0-4420-8eca-acf775ae1162)| Bumper | Works like a typical Bumper. When interacted with, the engine swaps it out with block IDs $32 and $33 to animate it. It can be interacted with once again once it returns to this block ID. |
| $26 |![image](https://github.com/user-attachments/assets/4ebbaf4d-8cdc-4e17-ad0f-1c59308e4789)| 'W' Block | This block is unused. Its intended use is unknown, but based on the Sonic 2 Nick Arcade Prototype, it's believed to have been intended to have some sort of warping effect, which would explain the 'W'. |
| $27 |![image](https://github.com/user-attachments/assets/bb059999-61be-47c0-adb3-1cf8b45d856c)| 'GOAL' Block | Collision with this block will force Sonic out of the Special Stage. Due to improper collision code, it is possible to collide with this block without that occurring. (I plan to fix this in the future. Credit: Selbi -- EraZor) |
| $28 |![image](https://github.com/user-attachments/assets/7b3478d0-e756-46f9-bf79-ec63f57da097)| Sonic token | This block is unused, though it is shown in the game's manual. It is actually fully functional, granting you an extra life. The icon disappears like a ring or emerald when collected. |
| $29-2A |![image](https://github.com/user-attachments/assets/c7d1b154-49e6-450e-97ba-dc2c52275128) 
![image](https://github.com/user-attachments/assets/594ceeef-d0d1-487c-908e-e29ad9df2ee2)
| UP/DOWN BLOCKS | These are both solid blocks that can be interacted with in order to change the rotation speed of the special stage. $29 (UP) increases the speed, while $2A (DOWN) decreases the speed. |