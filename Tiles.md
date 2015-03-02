All tile data is stored in video RAM (VRAM, 64KiB).

Data in VRAM can be read from the `VMDATAREAD`, `VMDATALREAD` and `VMDATAHREAD` ports and written through the `VMDATA`, `VMDATAL` and `VMDATAH` ports, using the `VMADD`, `VMADDL` and `VMADDH` addressing registers. The `VMAIN` register can be used to control the addressing mode for the VRAM ports. The addressing registers point to individual byte-pairs in VRAM, not bytes.

Tile data consists of tilemaps and characters (pixel data). Tilemaps should be written to VRAM after characters have been written to VRAM.

## Tilemaps

Tilemaps are two-dimensional arrays of double byte records. The size of a tilemap is 32×32 tiles. Depending on its dimension setting, a background layer may require 1, 2 or 4 tilemaps, with the following layout in VRAM: 

|Dimension| Tilemap 1 | Tilemap 2 | Tilemap 3 | Tilemap 4  |
|:-------:|-----------|-----------|-----------|------------|
|  32×32  |main       |           |           |            |
|  64×32  |left       |right      |           |            |
|  32×64  |top        |(empty)    |bottom     |            |
|  64×64  |top-left   |top-right  |bottom-left|bottom-right|

Each record in a tilemap is a double byte. Each tilemap requires 32 × 32 = 1024 records (2048 bytes in VRAM). For the purpose of referring to tilemaps the VRAM can be divided into 32 segments of 2048 bytes each. Tilemap segments are numbered from 0 to 31. To obtain the corresponding VRAM address the segment number is shifted left by 10 (see `BG1/2/3/4SC` in [[]Background]]).

(Example: tilemap segment 1 corresponds to address 1024, which corresponds to byte offset 2048.)

Tile data record in tilemap:
- character number (10 bits)
- palette number (3 bits)
- priority bit
- horizontal flip bit
- vertical flip bit

## Characters

The character number is used to calculate the address of the tile's (first) character in the VRAM. This is calculated relative to the **background layer's character segment** (set in `BG12NBA` and `BG3NBA`). For the purpose of referring to characters for tiles the VRAM can be divided into 8 segments of 8192 bytes each. These character segments are numbered from 0 to 7. To obtain the corresponding VRAM address the segment number is shifted left by 12 (see [[Background]). 

(Example: background layer character segment 1 corresponds to address 4096, and byte offset 8192.)

In 16×16 pixel mode a tile consists of 4 characters representing its top-left (A), top-right (B), bottom-left (C) and bottom-right (D) parts. These are stored in VRAM according to the following pattern:

    Tile        0   0   1   1   2   2   3   3   4   4   5   5   6   6   7   7   0   0   1   1
    Part        A   B   .   .   .   .   .   .   .   .   .   .   .   .   .   .   C   D   .   .
    Character   0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19

The address in VRAM of character B, C and D respectively is:

    B: addressof(A) +  1 × 8 × (color depth / 2)
    C: addressof(A) + 16 × 8 × (color depth / 2)
    D: addressof(A) + 17 × 8 × (color depth / 2)

See also: [[Characters]], [[Colors]], [[Background]], [[Sprites]]
