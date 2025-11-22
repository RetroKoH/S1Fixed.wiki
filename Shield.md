| <- $37: [Lost Rings](./Lost-Rings) | [Object List](./Editing-Objects#object-pointers) | $39: [GAME OVER](./GAME-OVER) -> |
| :--- | :---: | ---: |

The Shield object is an object in Sonic the Hedgehog, appearing in all playable stages in the standard game mode **GM_Level**, along with Sonic. It is spawned when Sonic breaks open a [monitor](./Monitor) containing the shield [icon](./Monitor-Contents). The Shield makes use of dynamic art loading via UltraDMAQueue, to load Shield art without taking up too much memory in VRAM. This is particularly useful if you have the S3K Shields elective mod enabled. It should be noted that, with said mod, this object holds code for all included variations of the shield, along with their sub-objects:
* Blue Shield
* Insta-Shield
* Flame Shield
* Bubble Shield
* Lightning Shield
* Flame Shield Dissipation
* Lightning Shield Spark
* Lightning Shield Destroy (Causes the water flash)