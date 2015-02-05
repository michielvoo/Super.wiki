Characters used for tiles and sprites are stored as bitplanes in VRAM. Each plane contains a bitmap, and corresponding bits set to 1 in different planes are combined to refer to a color in the character's color palette. The number of colors available for a character can vary and is determined by the tile or sprite settings. The number of bitplanes required for the character depends on the number of available colors:

-   4 colors: 2 planes
-  16 colors: 4 planes
- 256 colors: 8 planes

The number of planes is also referred to a the number of bits per pixel, or bpp (e.g. '4bpp')

Characters can have one of two sizes: small (8×8 pixels) or large (16×16 pixels). Large characters are stored in VRAM as 4 small characters representing its top-left (A), top-right (B), bottom-left (C) and bottom-right (D) parts.

Small characters (including those that make up part of a large character) are stored in VRAM according to the following pattern:

    row 0 plane 0, plane 1 [, plane 2, 3 [, plane 4, 5, 6, 7]]
    row 1 plane 0, plane 1 [, plane 2, 3 [, plane 4, 5, 6, 7]]
    ...
    row 7 plane 0, plane 1 [, plane 2, 3 [, plane 4, 5, 6, 7]]

Each row requires a word per 2 planes. The address of row n of a character in VRAM is:

    addressof(row 0) + n × planes

Large characters are stored in VRAM according to the following pattern:

    AB .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. CD

The address in VRAM of B, C and D respectively is:

    addressof(A) +  1 × 8 × planes
    addressof(A) + 16 × 8 × planes
    addressof(A) + 17 × 8 × planes
