# Super Nintendo スーパーファミコン tiles

All tile data is stored in video RAM (VRAM, 64KiB).

Data in VRAM can be read from the `VMDATAREAD`, `VMDATALREAD` and `VMDATAHREAD` ports and written through the `VMDATA`, `VMDATAL` and `VMDATAH` ports, using the `VMADD`, `VMADDL` and `VMADDH` addressing registers. The `VMAIN` register can be used to control the addressing mode for the VRAM ports. The addressing registers point to individual words in VRAM, not bytes.

Tile data consists of tilemaps and characters (pixel data). 

## Tilemaps

Tilemaps are two-dimensional arrays of word-sized records. The size of a tilemap is 32×32 tiles. Depending on its dimension setting, a background layer may require 1, 2 or 4 tilemaps, with the following layout in VRAM: 

|Dimension| Tilemap 1 | Tilemap 2 | Tilemap 3 | Tilemap 4  |
|:-------:|-----------|-----------|-----------|------------|
|  32×32  |main       |           |           |            |
|  64×32  |left       |right      |           |            |
|  32×64  |top        |(empty)    |bottom     |            |
|  64×64  |top-left   |top-right  |bottom-left|bottom-right|

Each record in a tilemap is a word. Each tilemap requires 32 × 32 = 1024 records (2048 bytes in VRAM). For the purpose of referring to tilemaps the VRAM can be divided into 32 segments of 2048 bytes each. Tilemap segments are numbered from 0 to 31. To obtain the corresponding VRAM address the segment number is shifted left by 10 (see `BG1/2/3/4SC` in [Background.md]).

(Example: segment 1 corresponds to address 1024, which corresponds to byte offset 2048.)

Tile data record in tilemap:
* tile number (10 bits)
* palette number (3 bits)
* priority bit
* horizontal flip bit
* vertical flip bit

## Characters

The tile number is used to calculate the address of the tile's character in the VRAM. This is calculated relative to the character segment. For the purpose of referring to characters the VRAM can be divided into 8 segments of 8192 bytes each. Tile graphics segments are numbered from 0 to 7. To obtain the corresponding VRAM address the segment number is shifted left by 12 (see `BG12NBA` and `BG34NBA` in [Background.md]). 

(Example: segment 1 corresponds to address 4096, which corresponds to byte offset 8192.)

## Bitplanes

Characters are stored in bitplanes. Each plane contains a bitmap, and corresponding bits set to 1 in different planes are combined to refer to a color in the character's color palette (set in the tilemap). The number of colors available for a tile depends on the the tile's background layer and the background mode. The number of bitplanes required for a tile depends on the number of available colors:

-   4 colors: 2 planes
-  16 colors: 4 planes
- 256 colors: 8 planes

Tiles are divided into rows of pixels. Each row of a tile is stored for 2 planes consecutively. For 8×8 pixels a single row requires 1 word, for 16×16 a single row requires two words.

See also: [Colors.md], [Background.md], [Sprites.md]
