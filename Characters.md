Characters used for tiles and sprites are 8×8 pixels in size and are stored as bitplanes in VRAM. Each plane contains a bitmap, and corresponding bits set to 1 in different planes are combined to refer to a color in the character's color palette. The number of colors available for a character can vary and is determined by the tile or sprite settings. The number of bitplanes required for the character depends on the number of available colors:

-   4 colors: 2 planes
-  16 colors: 4 planes
- 256 colors: 8 planes

The number of planes is also referred to as the number of bits per pixel (abbreviated to bpp, e.g. '4bpp') or as the color depth.

Characters are stored in VRAM according to the following pattern:

    row 0 plane 0, plane 1 [, plane 2, 3 [, plane 4, 5, 6, 7]]
    row 1 plane 0, plane 1 [, plane 2, 3 [, plane 4, 5, 6, 7]]
    ...
    row 7 plane 0, plane 1 [, plane 2, 3 [, plane 4, 5, 6, 7]]

Each row requires a word per 2 planes. The address of row n of a character in VRAM is:

    addressof(row 0) + n × planes

In 16×16 pixel mode a tile consists of 4 characters representing its top-left (A), top-right (B), bottom-left (C) and bottom-right (D) parts. These are stored in VRAM according to the following pattern:

    Tile     :  0  0  1  1  2  2  3  3  4  4  5  5  6  6  7  7  0  0  1  1 ...
    Tile part:  A  B  .  .  .  .  .  .  .  .  .  .  .  .  .  .  C  D  .  . ...
    Character:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 ...

Since incrementing a VRAM address by 8 will skip past 2 planes of a character, the address in VRAM of character B, C and D respectively is:

    B: addressof(A) +  1 × 8 × (color depth / 2)
    C: addressof(A) + 16 × 8 × (color depth / 2)
    D: addressof(A) + 17 × 8 × (color depth / 2)
