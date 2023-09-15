# Diamond Monster 3D 3Dfx Voodoo 1 VRAM Expansion Mod
<img width="400" src="https://github.com/jeffqchen/Diamond-Monster-3D-VRAM-Expansion/assets/25773768/b9e3a63d-7545-4824-a635-5ae9f32bf702">
<img width="400" src="https://github.com/jeffqchen/Diamond-Monster-3D-VRAM-Expansion/assets/25773768/50cbfa79-5bbe-4bea-9335-59f1620a4164">

## Introduction

The Diamond Monster 3D card is a 3Dfx Voodoo 1.

The Voodoo 1 normally comes with 4MB of RAM in total - 2MB for each of the main chip on the card - FBI (frame buffer interface) and TMU (texture mapping unit).

However, according to 3Dfx documentation, these chips support more than just 2MB of RAM. Expecially for the FBI, 2MB and 4MB means differences in capabilities, including higher resolution (800x600x16bit) with hardware-accelerated depth-buffering. Therefore, it makes sense to mod the card for the better.

<img src="https://github.com/jeffqchen/Diamond-Monster-3D-VRAM-Expansion/assets/25773768/79b56bfa-d721-4157-8559-4019badfd301" width=600>

<img width="600" src="https://github.com/jeffqchen/Diamond-Monster-3D-VRAM-Expansion/assets/25773768/93f330f9-7383-4b24-9a43-68d8e4455c12">

Thanks to BitsUndBolts, Voodoo 1 cards with socket-spacing RAM chips can be modded with his [3Dfx Voodoo Memory Mod](https://github.com/BitsUndBolts/3Dfx-Voodoo-Memory-Mod).

<img width="600" src="https://github.com/jeffqchen/Diamond-Monster-3D-VRAM-Expansion/assets/25773768/b01b0e8b-c419-4c95-bd59-a764ce6469fb">

However, on the Diamond card, the FBI RAM chips were spaced too close to each others. The TMU chips also appear to be spaced slightly closer than the socketable one. Luckily, pin definition on the 3Dfx chips were the same. So I only had to design a solution to lead the signals off of the main board and interface with expansion RAM modules.

-----------

# Special Thanks

BitsUndBolts
- [Twitter](https://twitter.com/BitsUndBolts)
- [YouTube](https://www.youtube.com/@bitsundbolts/)

-----------

Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg