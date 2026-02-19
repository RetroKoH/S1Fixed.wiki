| [Dynamic Objects](./Editing-Objects#dynamic-objects) |
| :---: |

<img width="320" height="240" alt="S1Fixed_001" src="https://github.com/user-attachments/assets/c176ddc3-cd32-49e5-95ab-a98f7e8aca31" />

Title Screen Sonic is an object in Sonic the Hedgehog, appearing only on the Title Screen. It displays at the start of the game, popping out from within the emblem and wagging his finger. He serves no functional purpose other than to animate.

# Code
**File:** _[_incObj/-- Title Screen Objects.asm](../blob/S1F-StockDriver/_incObj/--%20Title%20Screen%20Objects.asm)_

<details>
<summary><b>Changes from Sonic 1</b></summary>
<ul>
<li>Word-length obPriority pointer due to the new Priority Manager.</li>
<li>Word-length obRespawnAddr added due to the S3K Object Manager.</li>
<li>Its art is dynamically loaded with DPLCs via <b>UltraDMAQueue</b>.</li>
</ul>
</details>

# Subtypes
This object has no subtypes.